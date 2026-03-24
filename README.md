AI Context Manager — Full Codebase

A provider-agnostic persistent context system with auto-population, directory scoping, and multi-provider support. Equivalent to Claude Code's /memory system but works with any LLM.

Table of Contents

Overview & Architecture

Project Structure

Core Types

Context Manager

Provider Abstraction

Providers

Auto-Population Engine

CLI Interface

Configuration

Tests

Usage Guide

1. Overview & Architecture

User │ ▼ CLI (ai-ctx) │ ├── ContextManager ← loads + merges context files │ ├── ScopeResolver ← walks directory tree (.gitignore style) │ └── ContextMerger ← merges global + project + local layers │ ├── ProviderRegistry ← manages provider instances │ ├── AnthropicProvider │ ├── OpenAIProvider │ ├── GeminiProvider │ └── OllamaProvider ← local / self-hosted │ └── AutoPopulator ← extracts & appends learned facts └── ExtractionPrompt ← asks the LLM what it learned 

Context Layering (lowest → highest priority)

~/.ai-context/global.md (user preferences, always loaded) └── <ancestor>/AICONTEXT.md (inherited from parent dirs) └── <project>/AICONTEXT.md (project-level, wins over ancestors) └── .ai-context/local.md (local overrides, never committed) 

2. Project Structure

ai-context-manager/ ├── package.json ├── tsconfig.json ├── src/ │ ├── index.ts ← public API │ ├── types.ts ← shared interfaces │ ├── config.ts ← load/save ~/.ai-context/config.json │ ├── context/ │ │ ├── manager.ts ← ContextManager │ │ ├── resolver.ts ← ScopeResolver (dir-tree walker) │ │ └── merger.ts ← ContextMerger │ ├── providers/ │ │ ├── registry.ts ← ProviderRegistry │ │ ├── base.ts ← AIProvider interface │ │ ├── anthropic.ts │ │ ├── openai.ts │ │ ├── gemini.ts │ │ └── ollama.ts │ ├── auto-populate/ │ │ ├── populator.ts ← AutoPopulator │ │ └── extractor.ts ← extraction prompt builder │ └── cli/ │ ├── index.ts ← CLI entry point │ └── commands/ │ ├── chat.ts │ ├── context.ts │ └── config.ts └── tests/ ├── context.test.ts ├── resolver.test.ts └── providers.test.ts 

3. Core Types

src/types.ts

// ─── Context ──────────────────────────────────────────────────────────────── export interface ContextLayer { /** Absolute path to the .md file */ path: string; /** 'global' | 'ancestor' | 'project' | 'local' */ scope: ContextScope; content: string; /** Lower number = lower priority */ priority: number; } export type ContextScope = "global" | "ancestor" | "project" | "local"; export interface MergedContext { layers: ContextLayer[]; /** Final merged content passed to the LLM */ resolved: string; } // ─── Messages ─────────────────────────────────────────────────────────────── export interface Message { role: "user" | "assistant" | "system"; content: string; } // ─── Provider ─────────────────────────────────────────────────────────────── export interface CompletionRequest { system?: string; messages: Message[]; /** max tokens to generate */ maxTokens?: number; temperature?: number; stream?: boolean; } export interface CompletionResponse { content: string; /** raw provider response, for debugging */ raw?: unknown; } export interface StreamChunk { delta: string; done: boolean; } export interface AIProvider { readonly name: string; complete(req: CompletionRequest): Promise<CompletionResponse>; stream?(req: CompletionRequest): AsyncIterable<StreamChunk>; } // ─── Config ───────────────────────────────────────────────────────────────── export interface ProviderConfig { type: "anthropic" | "openai" | "gemini" | "ollama"; apiKey?: string; model?: string; baseUrl?: string; } export interface AppConfig { defaultProvider: string; providers: Record<string, ProviderConfig>; autoPopulate: boolean; /** How often (in turns) to run auto-population. 0 = every turn. */ autoPopulateInterval: number; /** Filename to look for when scanning dir tree */ contextFilename: string; /** Global context file path */ globalContextPath: string; } 

4. Context Manager

Scope Resolver

src/context/resolver.ts

import * as fs from "fs"; import * as path from "path"; import { ContextLayer } from "../types"; export class ScopeResolver { private contextFilename: string; private globalPath: string; constructor(contextFilename = "AICONTEXT.md", globalPath?: string) { this.contextFilename = contextFilename; this.globalPath = globalPath ?? path.join( process.env.HOME ?? process.env.USERPROFILE ?? "~", ".ai-context", "global.md" ); } /** * Walk from `cwd` up to the filesystem root, collecting every * AICONTEXT.md found. Also loads global and local context. */ resolve(cwd: string = process.cwd()): ContextLayer[] { const layers: ContextLayer[] = []; // 1. Global layer (lowest priority) const globalLayer = this.loadFile(this.globalPath, "global", 0); if (globalLayer) layers.push(globalLayer); // 2. Walk up the tree, collecting ancestor + project layers const ancestors = this.walkUp(cwd); layers.push(...ancestors); // 3. Local override (highest priority among file-based) const localPath = path.join(cwd, ".ai-context", "local.md"); const localLayer = this.loadFile(localPath, "local", 1000); if (localLayer) layers.push(localLayer); return layers.sort((a, b) => a.priority - b.priority); } private walkUp(cwd: string): ContextLayer[] { const found: ContextLayer[] = []; let dir = cwd; let depth = 0; const root = path.parse(dir).root; while (dir !== root) { const candidate = path.join(dir, this.contextFilename); if (fs.existsSync(candidate)) { const scope = dir === cwd ? "project" : "ancestor"; // Project = priority 100; ancestors decrease as we go further up const priority = scope === "project" ? 100 : 50 - depth; const layer = this.loadFile(candidate, scope, priority); if (layer) found.unshift(layer); // nearest ancestor last (higher prio) } const parent = path.dirname(dir); if (parent === dir) break; dir = parent; depth++; } return found; } private loadFile( filePath: string, scope: ContextLayer["scope"], priority: number ): ContextLayer | null { try { const content = fs.readFileSync(filePath, "utf-8").trim(); if (!content) return null; return { path: filePath, scope, content, priority }; } catch { return null; } } } 

Context Merger

src/context/merger.ts

import { ContextLayer, MergedContext } from "../types"; export class ContextMerger { /** * Merges layers in priority order. Higher priority layers * are appended last so they "win" in recency-biased models. * * Each layer is separated by a clear section header so the * LLM can distinguish scope. */ merge(layers: ContextLayer[]): MergedContext { if (layers.length === 0) { return { layers: [], resolved: "" }; } const parts = layers.map((layer) => { const label = this.scopeLabel(layer); return `<!-- context:${layer.scope} path:${layer.path} -->\n${label}\n\n${layer.content}`; }); const resolved = parts.join("\n\n---\n\n"); return { layers, resolved }; } private scopeLabel(layer: ContextLayer): string { const labels: Record<ContextLayer["scope"], string> = { global: "## 🌐 Global Preferences", ancestor: "## 📁 Inherited Project Context", project: "## 📌 Project Context", local: "## 🔒 Local Overrides", }; return labels[layer.scope]; } } 

Context Manager

src/context/manager.ts

import * as fs from "fs"; import * as path from "path"; import { ContextLayer, MergedContext } from "../types"; import { ScopeResolver } from "./resolver"; import { ContextMerger } from "./merger"; export class ContextManager { private resolver: ScopeResolver; private merger: ContextMerger; constructor(resolver?: ScopeResolver, merger?: ContextMerger) { this.resolver = resolver ?? new ScopeResolver(); this.merger = merger ?? new ContextMerger(); } /** Load and merge all applicable context for a given working directory */ load(cwd?: string): MergedContext { const layers = this.resolver.resolve(cwd); return this.merger.merge(layers); } /** * Append new content to a context file. * Creates the file and any parent directories if they don't exist. */ append(filePath: string, content: string): void { fs.mkdirSync(path.dirname(filePath), { recursive: true }); const existing = fs.existsSync(filePath) ? fs.readFileSync(filePath, "utf-8") : ""; const separator = existing.trim() ? "\n\n" : ""; fs.writeFileSync(filePath, existing + separator + content.trim() + "\n"); } /** * Write content to a specific context layer, creating if needed. */ write(filePath: string, content: string): void { fs.mkdirSync(path.dirname(filePath), { recursive: true }); fs.writeFileSync(filePath, content.trim() + "\n"); } /** * List all active context files for the current directory. */ list(cwd?: string): ContextLayer[] { return this.resolver.resolve(cwd); } /** * Remove a fact/section from a context file by matching heading text. */ remove(filePath: string, heading: string): boolean { if (!fs.existsSync(filePath)) return false; const content = fs.readFileSync(filePath, "utf-8"); // Remove the section starting at `heading` until the next `##` or EOF const escaped = heading.replace(/[.*+?^${}()|[\]\\]/g, "\\$&"); const regex = new RegExp( `##\\s+${escaped}[\\s\\S]*?(?=\\n##\\s|$)`, "i" ); const updated = content.replace(regex, "").replace(/\n{3,}/g, "\n\n"); fs.writeFileSync(filePath, updated); return true; } } 

5. Provider Abstraction

src/providers/base.ts

import { AIProvider, CompletionRequest, CompletionResponse, StreamChunk } from "../types"; export abstract class BaseProvider implements AIProvider { abstract readonly name: string; abstract complete(req: CompletionRequest): Promise<CompletionResponse>; async *stream(req: CompletionRequest): AsyncIterable<StreamChunk> { // Default: non-streaming fallback const response = await this.complete(req); yield { delta: response.content, done: true }; } protected buildMessages(req: CompletionRequest) { return req.messages; } } 

src/providers/registry.ts

import { AIProvider, AppConfig, ProviderConfig } from "../types"; import { AnthropicProvider } from "./anthropic"; import { OpenAIProvider } from "./openai"; import { GeminiProvider } from "./gemini"; import { OllamaProvider } from "./ollama"; export class ProviderRegistry { private providers: Map<string, AIProvider> = new Map(); constructor(config: AppConfig) { for (const [name, providerConfig] of Object.entries(config.providers)) { this.providers.set(name, this.create(name, providerConfig)); } } get(name: string): AIProvider { const provider = this.providers.get(name); if (!provider) { throw new Error( `Provider "${name}" not found. Available: ${[...this.providers.keys()].join(", ")}` ); } return provider; } list(): string[] { return [...this.providers.keys()]; } register(name: string, provider: AIProvider): void { this.providers.set(name, provider); } private create(name: string, config: ProviderConfig): AIProvider { switch (config.type) { case "anthropic": return new AnthropicProvider(config); case "openai": return new OpenAIProvider(config); case "gemini": return new GeminiProvider(config); case "ollama": return new OllamaProvider(config); default: throw new Error(`Unknown provider type: ${(config as any).type}`); } } } 

6. Providers

Anthropic

src/providers/anthropic.ts

import { BaseProvider } from "./base"; import { CompletionRequest, CompletionResponse, ProviderConfig, StreamChunk, } from "../types"; export class AnthropicProvider extends BaseProvider { readonly name = "anthropic"; private apiKey: string; private model: string; private baseUrl: string; constructor(config: ProviderConfig) { super(); this.apiKey = config.apiKey ?? process.env.ANTHROPIC_API_KEY ?? ""; this.model = config.model ?? "claude-opus-4-5"; this.baseUrl = config.baseUrl ?? "https://api.anthropic.com"; } async complete(req: CompletionRequest): Promise<CompletionResponse> { const body: Record<string, unknown> = { model: this.model, max_tokens: req.maxTokens ?? 4096, messages: req.messages.filter((m) => m.role !== "system"), }; if (req.system) { body.system = req.system; } else { // Extract system message if provided inline const systemMsg = req.messages.find((m) => m.role === "system"); if (systemMsg) body.system = systemMsg.content; } if (req.temperature !== undefined) body.temperature = req.temperature; const res = await fetch(`${this.baseUrl}/v1/messages`, { method: "POST", headers: { "Content-Type": "application/json", "x-api-key": this.apiKey, "anthropic-version": "2023-06-01", }, body: JSON.stringify(body), }); if (!res.ok) { const err = await res.text(); throw new Error(`Anthropic API error ${res.status}: ${err}`); } const data = (await res.json()) as { content: Array<{ type: string; text: string }>; }; const content = data.content .filter((b) => b.type === "text") .map((b) => b.text) .join(""); return { content, raw: data }; } async *stream(req: CompletionRequest): AsyncIterable<StreamChunk> { const body: Record<string, unknown> = { model: this.model, max_tokens: req.maxTokens ?? 4096, stream: true, messages: req.messages.filter((m) => m.role !== "system"), }; if (req.system) body.system = req.system; const res = await fetch(`${this.baseUrl}/v1/messages`, { method: "POST", headers: { "Content-Type": "application/json", "x-api-key": this.apiKey, "anthropic-version": "2023-06-01", }, body: JSON.stringify(body), }); if (!res.ok || !res.body) { throw new Error(`Anthropic stream error ${res.status}`); } const reader = res.body.getReader(); const decoder = new TextDecoder(); while (true) { const { done, value } = await reader.read(); if (done) break; const lines = decoder.decode(value).split("\n"); for (const line of lines) { if (!line.startsWith("data: ")) continue; const json = line.slice(6).trim(); if (json === "[DONE]") { yield { delta: "", done: true }; return; } try { const event = JSON.parse(json) as { type: string; delta?: { type: string; text: string }; }; if (event.type === "content_block_delta" && event.delta?.text) { yield { delta: event.delta.text, done: false }; } } catch { // skip malformed lines } } } } } 

OpenAI

src/providers/openai.ts

import { BaseProvider } from "./base"; import { CompletionRequest, CompletionResponse, ProviderConfig, StreamChunk, } from "../types"; export class OpenAIProvider extends BaseProvider { readonly name = "openai"; private apiKey: string; private model: string; private baseUrl: string; constructor(config: ProviderConfig) { super(); this.apiKey = config.apiKey ?? process.env.OPENAI_API_KEY ?? ""; this.model = config.model ?? "gpt-4o"; this.baseUrl = config.baseUrl ?? "https://api.openai.com"; } async complete(req: CompletionRequest): Promise<CompletionResponse> { const messages = this.buildOpenAIMessages(req); const res = await fetch(`${this.baseUrl}/v1/chat/completions`, { method: "POST", headers: { "Content-Type": "application/json", Authorization: `Bearer ${this.apiKey}`, }, body: JSON.stringify({ model: this.model, messages, max_tokens: req.maxTokens ?? 4096, temperature: req.temperature ?? 0.7, }), }); if (!res.ok) { const err = await res.text(); throw new Error(`OpenAI API error ${res.status}: ${err}`); } const data = (await res.json()) as { choices: Array<{ message: { content: string } }>; }; return { content: data.choices[0].message.content, raw: data }; } async *stream(req: CompletionRequest): AsyncIterable<StreamChunk> { const messages = this.buildOpenAIMessages(req); const res = await fetch(`${this.baseUrl}/v1/chat/completions`, { method: "POST", headers: { "Content-Type": "application/json", Authorization: `Bearer ${this.apiKey}`, }, body: JSON.stringify({ model: this.model, messages, max_tokens: req.maxTokens ?? 4096, stream: true, }), }); if (!res.ok || !res.body) { throw new Error(`OpenAI stream error ${res.status}`); } const reader = res.body.getReader(); const decoder = new TextDecoder(); while (true) { const { done, value } = await reader.read(); if (done) break; const lines = decoder.decode(value).split("\n"); for (const line of lines) { if (!line.startsWith("data: ")) continue; const json = line.slice(6).trim(); if (json === "[DONE]") { yield { delta: "", done: true }; return; } try { const event = JSON.parse(json) as { choices: Array<{ delta?: { content?: string }; finish_reason?: string }>; }; const delta = event.choices[0]?.delta?.content ?? ""; const finished = event.choices[0]?.finish_reason === "stop"; yield { delta, done: finished }; } catch { // skip } } } } private buildOpenAIMessages(req: CompletionRequest) { const messages = []; if (req.system) { messages.push({ role: "system", content: req.system }); } messages.push( ...req.messages.map((m) => ({ role: m.role, content: m.content })) ); return messages; } } 

Gemini

src/providers/gemini.ts

import { BaseProvider } from "./base"; import { CompletionRequest, CompletionResponse, ProviderConfig, } from "../types"; export class GeminiProvider extends BaseProvider { readonly name = "gemini"; private apiKey: string; private model: string; private baseUrl: string; constructor(config: ProviderConfig) { super(); this.apiKey = config.apiKey ?? process.env.GEMINI_API_KEY ?? ""; this.model = config.model ?? "gemini-1.5-pro"; this.baseUrl = config.baseUrl ?? "https://generativelanguage.googleapis.com"; } async complete(req: CompletionRequest): Promise<CompletionResponse> { const contents = req.messages .filter((m) => m.role !== "system") .map((m) => ({ role: m.role === "assistant" ? "model" : "user", parts: [{ text: m.content }], })); // Gemini uses systemInstruction for system context const body: Record<string, unknown> = { contents }; if (req.system) { body.systemInstruction = { parts: [{ text: req.system }] }; } const url = `${this.baseUrl}/v1beta/models/${this.model}:generateContent?key=${this.apiKey}`; const res = await fetch(url, { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify(body), }); if (!res.ok) { const err = await res.text(); throw new Error(`Gemini API error ${res.status}: ${err}`); } const data = (await res.json()) as { candidates: Array<{ content: { parts: Array<{ text: string }> }; }>; }; const content = data.candidates[0].content.parts .map((p) => p.text) .join(""); return { content, raw: data }; } } 

Ollama (Local)

src/providers/ollama.ts

import { BaseProvider } from "./base"; import { CompletionRequest, CompletionResponse, ProviderConfig, StreamChunk, } from "../types"; export class OllamaProvider extends BaseProvider { readonly name = "ollama"; private model: string; private baseUrl: string; constructor(config: ProviderConfig) { super(); this.model = config.model ?? "llama3"; this.baseUrl = config.baseUrl ?? "http://localhost:11434"; } async complete(req: CompletionRequest): Promise<CompletionResponse> { const messages = []; if (req.system) { messages.push({ role: "system", content: req.system }); } messages.push(...req.messages); const res = await fetch(`${this.baseUrl}/api/chat`, { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify({ model: this.model, messages, stream: false, options: { temperature: req.temperature ?? 0.7, num_predict: req.maxTokens ?? 4096, }, }), }); if (!res.ok) { const err = await res.text(); throw new Error(`Ollama error ${res.status}: ${err}`); } const data = (await res.json()) as { message: { content: string }; }; return { content: data.message.content, raw: data }; } async *stream(req: CompletionRequest): AsyncIterable<StreamChunk> { const messages = []; if (req.system) messages.push({ role: "system", content: req.system }); messages.push(...req.messages); const res = await fetch(`${this.baseUrl}/api/chat`, { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify({ model: this.model, messages, stream: true }), }); if (!res.ok || !res.body) { throw new Error(`Ollama stream error ${res.status}`); } const reader = res.body.getReader(); const decoder = new TextDecoder(); while (true) { const { done, value } = await reader.read(); if (done) break; const lines = decoder.decode(value).split("\n").filter(Boolean); for (const line of lines) { try { const event = JSON.parse(line) as { message?: { content: string }; done: boolean; }; yield { delta: event.message?.content ?? "", done: event.done, }; if (event.done) return; } catch { // skip } } } } } 

7. Auto-Population Engine

Extraction Prompt Builder

src/auto-populate/extractor.ts

import { Message } from "../types"; export interface ExtractedFact { fact: string; /** Which scope to save to: 'global' (user pref) or 'project' */ scope: "global" | "project"; /** Markdown heading to file it under */ category: string; } export interface ExtractionResult { facts: ExtractedFact[]; shouldSave: boolean; } /** * Builds the extraction prompt that asks the LLM to identify * facts worth persisting from a conversation turn. */ export function buildExtractionPrompt( conversation: Message[], existingContext: string ): string { const convoText = conversation .map((m) => `[${m.role.toUpperCase()}]: ${m.content}`) .join("\n\n"); return `You are a memory extraction assistant. Analyze the conversation below and identify any facts that should be persisted for future sessions. EXISTING CONTEXT (already saved — do NOT re-extract these): ${existingContext || "(none)"} CONVERSATION: ${convoText} Extract only NEW facts not already in the existing context. Focus on: - User preferences (coding style, language preferences, tool choices) - Project-specific facts (architecture decisions, key commands, file structure) - Constraints or conventions the user has mentioned - Recurring patterns worth remembering Respond ONLY with valid JSON in this exact format (no prose, no markdown): { "shouldSave": true, "facts": [ { "fact": "User prefers TypeScript with strict mode enabled", "scope": "global", "category": "Coding Preferences" }, { "fact": "Run tests with: make test && make lint", "scope": "project", "category": "Commands" } ] } If there is nothing new worth saving, respond with: { "shouldSave": false, "facts": [] }`; } export function parseExtractionResponse(raw: string): ExtractionResult { const cleaned = raw.replace(/```json|```/g, "").trim(); try { const parsed = JSON.parse(cleaned) as ExtractionResult; return parsed; } catch { return { shouldSave: false, facts: [] }; } } 

Auto Populator

src/auto-populate/populator.ts

import * as path from "path"; import { Message, AIProvider, AppConfig } from "../types"; import { ContextManager } from "../context/manager"; import { buildExtractionPrompt, parseExtractionResponse, ExtractedFact, } from "./extractor"; export class AutoPopulator { private contextManager: ContextManager; private provider: AIProvider; private config: AppConfig; private turnsSinceLastRun = 0; constructor( contextManager: ContextManager, provider: AIProvider, config: AppConfig ) { this.contextManager = contextManager; this.provider = provider; this.config = config; } /** * Run after every N turns (configurable). Returns true if facts were saved. */ async maybeRun( conversation: Message[], cwd: string = process.cwd() ): Promise<boolean> { if (!this.config.autoPopulate) return false; this.turnsSinceLastRun++; const interval = this.config.autoPopulateInterval ?? 5; if (this.turnsSinceLastRun < interval) return false; this.turnsSinceLastRun = 0; return this.run(conversation, cwd); } /** * Force-run extraction regardless of interval. */ async run( conversation: Message[], cwd: string = process.cwd() ): Promise<boolean> { const merged = this.contextManager.load(cwd); const prompt = buildExtractionPrompt(conversation, merged.resolved); let raw: string; try { const res = await this.provider.complete({ messages: [{ role: "user", content: prompt }], maxTokens: 1024, temperature: 0, }); raw = res.content; } catch (err) { console.error("[auto-populate] extraction failed:", err); return false; } const result = parseExtractionResponse(raw); if (!result.shouldSave || result.facts.length === 0) return false; this.saveFacts(result.facts, cwd); return true; } private saveFacts(facts: ExtractedFact[], cwd: string): void { const globalPath = this.config.globalContextPath; const projectPath = path.join(cwd, this.config.contextFilename); for (const fact of facts) { const targetPath = fact.scope === "global" ? globalPath : projectPath; const section = `## ${fact.category}\n\n- ${fact.fact}`; this.contextManager.append(targetPath, section); console.log( `[auto-populate] saved to ${fact.scope}: ${fact.fact.slice(0, 60)}...` ); } } } 

8. CLI Interface

Entry Point

src/cli/index.ts

#!/usr/bin/env node import { program } from "commander"; import { loadConfig } from "../config"; import { chatCommand } from "./commands/chat"; import { contextCommand } from "./commands/context"; import { configCommand } from "./commands/config"; const config = loadConfig(); program .name("ai-ctx") .description("Provider-agnostic AI with persistent context") .version("1.0.0"); program .command("chat [message]") .description("Chat with context pre-loaded") .option("-p, --provider <name>", "Provider to use", config.defaultProvider) .option("-s, --stream", "Stream output", true) .option("--no-context", "Disable context injection") .option("--dry-run", "Print resolved context without sending") .action(chatCommand(config)); program .command("context") .description("Manage context files") .addCommand( program .createCommand("show") .description("Show merged context for current directory") .action(() => contextCommand(config).show()) ) .addCommand( program .createCommand("list") .description("List all active context files") .action(() => contextCommand(config).list()) ) .addCommand( program .createCommand("edit") .description("Open context file in $EDITOR") .option("-s, --scope <scope>", "global|project|local", "project") .action((opts) => contextCommand(config).edit(opts.scope)) ) .addCommand( program .createCommand("add") .description("Add a fact to context") .argument("<fact>", "Fact to add") .option("-s, --scope <scope>", "global|project|local", "project") .option("-c, --category <category>", "Category heading", "Notes") .action((fact, opts) => contextCommand(config).add(fact, opts)) ); program .command("config") .description("Manage configuration") .addCommand( program .createCommand("show") .action(() => configCommand(config).show()) ) .addCommand( program .createCommand("set-provider") .argument("<name>") .action((name) => configCommand(config).setProvider(name)) ); program.parse(); 

Chat Command

src/cli/commands/chat.ts

import * as readline from "readline"; import { AppConfig, Message } from "../../types"; import { ContextManager } from "../../context/manager"; import { ProviderRegistry } from "../../providers/registry"; import { AutoPopulator } from "../../auto-populate/populator"; export function chatCommand(config: AppConfig) { return async ( initialMessage: string | undefined, opts: { provider: string; stream: boolean; context: boolean; dryRun: boolean } ) => { const registry = new ProviderRegistry(config); const provider = registry.get(opts.provider ?? config.defaultProvider); const contextManager = new ContextManager(); const populator = new AutoPopulator(contextManager, provider, config); // Load context const merged = opts.context ? contextManager.load() : { resolved: "", layers: [] }; if (opts.dryRun) { console.log("=== Resolved Context ===\n"); console.log(merged.resolved || "(no context found)"); return; } const history: Message[] = []; const chat = async (userMessage: string) => { history.push({ role: "user", content: userMessage }); const req = { system: merged.resolved || undefined, messages: history, stream: opts.stream, }; process.stdout.write("\nAssistant: "); let fullResponse = ""; if (opts.stream && provider.stream) { for await (const chunk of provider.stream(req)) { process.stdout.write(chunk.delta); fullResponse += chunk.delta; } } else { const res = await provider.complete(req); fullResponse = res.content; process.stdout.write(fullResponse); } console.log("\n"); history.push({ role: "assistant", content: fullResponse }); // Run auto-population in background populator.maybeRun(history).catch(() => {}); }; // Single-turn mode if (initialMessage) { await chat(initialMessage); return; } // Interactive REPL mode const rl = readline.createInterface({ input: process.stdin, output: process.stdout, }); console.log(`\nUsing provider: ${provider.name}`); if (merged.layers.length > 0) { console.log(`Context loaded from ${merged.layers.length} file(s)\n`); } console.log('Type your message (Ctrl+C to exit)\n'); const prompt = () => { rl.question("You: ", async (input) => { const trimmed = input.trim(); if (!trimmed) { prompt(); return; } if (trimmed === "/exit" || trimmed === "/quit") { rl.close(); return; } if (trimmed === "/context") { console.log("\n" + (merged.resolved || "(no context)") + "\n"); prompt(); return; } if (trimmed.startsWith("/save ")) { const fact = trimmed.slice(6).trim(); contextManager.append( `${process.cwd()}/AICONTEXT.md`, `## Notes\n\n- ${fact}` ); console.log("Saved to project context.\n"); prompt(); return; } await chat(trimmed); prompt(); }); }; prompt(); }; } 

Context Command

src/cli/commands/context.ts

import * as path from "path"; import { execSync } from "child_process"; import { AppConfig } from "../../types"; import { ContextManager } from "../../context/manager"; export function contextCommand(config: AppConfig) { const manager = new ContextManager(); return { show() { const merged = manager.load(); if (!merged.resolved) { console.log("No context files found for this directory."); return; } console.log(merged.resolved); }, list() { const layers = manager.list(); if (layers.length === 0) { console.log("No context files found."); return; } console.log("\nActive context files (lowest → highest priority):\n"); for (const layer of layers) { const lines = layer.content.split("\n").length; console.log(` [${layer.scope.padEnd(8)}] ${layer.path} (${lines} lines)`); } console.log(); }, edit(scope: string) { const filePath = resolveScope(scope, config); const editor = process.env.EDITOR ?? "nano"; execSync(`${editor} "${filePath}"`, { stdio: "inherit" }); }, add(fact: string, opts: { scope: string; category: string }) { const filePath = resolveScope(opts.scope, config); const section = `## ${opts.category}\n\n- ${fact}`; manager.append(filePath, section); console.log(`Added to ${opts.scope} context (${filePath})`); }, }; } function resolveScope(scope: string, config: AppConfig): string { switch (scope) { case "global": return config.globalContextPath; case "local": return path.join(process.cwd(), ".ai-context", "local.md"); case "project": default: return path.join(process.cwd(), config.contextFilename); } } 

9. Configuration

src/config.ts

import * as fs from "fs"; import * as path from "path"; import { AppConfig } from "./types"; const CONFIG_DIR = path.join( process.env.HOME ?? process.env.USERPROFILE ?? "~", ".ai-context" ); const CONFIG_PATH = path.join(CONFIG_DIR, "config.json"); export const DEFAULT_CONFIG: AppConfig = { defaultProvider: "anthropic", providers: { anthropic: { type: "anthropic", model: "claude-opus-4-5", }, openai: { type: "openai", model: "gpt-4o", }, gemini: { type: "gemini", model: "gemini-1.5-pro", }, ollama: { type: "ollama", model: "llama3", baseUrl: "http://localhost:11434", }, }, autoPopulate: true, autoPopulateInterval: 5, contextFilename: "AICONTEXT.md", globalContextPath: path.join(CONFIG_DIR, "global.md"), }; export function loadConfig(): AppConfig { if (!fs.existsSync(CONFIG_PATH)) { return DEFAULT_CONFIG; } try { const raw = fs.readFileSync(CONFIG_PATH, "utf-8"); return { ...DEFAULT_CONFIG, ...JSON.parse(raw) }; } catch { console.warn("[config] Failed to parse config, using defaults."); return DEFAULT_CONFIG; } } export function saveConfig(config: AppConfig): void { fs.mkdirSync(CONFIG_DIR, { recursive: true }); fs.writeFileSync(CONFIG_PATH, JSON.stringify(config, null, 2)); } export function getOrCreateGlobalContext(): string { const config = loadConfig(); if (!fs.existsSync(config.globalContextPath)) { fs.mkdirSync(path.dirname(config.globalContextPath), { recursive: true }); fs.writeFileSync( config.globalContextPath, `# Global AI Context\n\nThis file is automatically prepended to every AI conversation.\nAdd your preferences, coding style, and other persistent context here.\n` ); } return config.globalContextPath; } 

10. Tests

tests/context.test.ts

import * as fs from "fs"; import * as os from "os"; import * as path from "path"; import { ScopeResolver } from "../src/context/resolver"; import { ContextMerger } from "../src/context/merger"; import { ContextManager } from "../src/context/manager"; describe("ScopeResolver", () => { let tmpDir: string; beforeEach(() => { tmpDir = fs.mkdtempSync(path.join(os.tmpdir(), "ai-ctx-test-")); }); afterEach(() => { fs.rmSync(tmpDir, { recursive: true, force: true }); }); it("finds project context in cwd", () => { fs.writeFileSync(path.join(tmpDir, "AICONTEXT.md"), "project context"); const resolver = new ScopeResolver("AICONTEXT.md"); const layers = resolver.resolve(tmpDir); expect(layers.some((l) => l.scope === "project")).toBe(true); expect(layers.find((l) => l.scope === "project")?.content).toBe( "project context" ); }); it("finds ancestor context when walking up", () => { const parent = tmpDir; const child = path.join(tmpDir, "nested", "project"); fs.mkdirSync(child, { recursive: true }); fs.writeFileSync(path.join(parent, "AICONTEXT.md"), "ancestor context"); fs.writeFileSync(path.join(child, "AICONTEXT.md"), "project context"); const resolver = new ScopeResolver("AICONTEXT.md"); const layers = resolver.resolve(child); expect(layers.some((l) => l.scope === "ancestor")).toBe(true); expect(layers.some((l) => l.scope === "project")).toBe(true); }); it("prioritizes project over ancestor", () => { const parent = tmpDir; const child = path.join(tmpDir, "sub"); fs.mkdirSync(child); fs.writeFileSync(path.join(parent, "AICONTEXT.md"), "ancestor"); fs.writeFileSync(path.join(child, "AICONTEXT.md"), "project"); const resolver = new ScopeResolver("AICONTEXT.md"); const layers = resolver.resolve(child).sort((a, b) => b.priority - a.priority); expect(layers[0].scope).toBe("project"); }); }); describe("ContextMerger", () => { it("merges layers in priority order", () => { const merger = new ContextMerger(); const layers = [ { path: "/global.md", scope: "global" as const, content: "global pref", priority: 0 }, { path: "/AICONTEXT.md", scope: "project" as const, content: "project pref", priority: 100 }, ]; const merged = merger.merge(layers); expect(merged.resolved).toContain("global pref"); expect(merged.resolved).toContain("project pref"); // project should appear after global (higher priority = later = wins) expect(merged.resolved.indexOf("project pref")).toBeGreaterThan( merged.resolved.indexOf("global pref") ); }); }); describe("ContextManager", () => { let tmpDir: string; beforeEach(() => { tmpDir = fs.mkdtempSync(path.join(os.tmpdir(), "ai-ctx-mgr-")); }); afterEach(() => { fs.rmSync(tmpDir, { recursive: true, force: true }); }); it("appends to context file", () => { const mgr = new ContextManager(); const file = path.join(tmpDir, "test.md"); mgr.append(file, "## Notes\n\n- fact one"); mgr.append(file, "## Notes\n\n- fact two"); const content = fs.readFileSync(file, "utf-8"); expect(content).toContain("fact one"); expect(content).toContain("fact two"); }); }); 

tests/resolver.test.ts

import { buildExtractionPrompt, parseExtractionResponse } from "../src/auto-populate/extractor"; describe("Extractor", () => { it("builds a well-formed extraction prompt", () => { const convo = [ { role: "user" as const, content: "I always use pnpm, never npm" }, { role: "assistant" as const, content: "Got it, I'll use pnpm." }, ]; const prompt = buildExtractionPrompt(convo, ""); expect(prompt).toContain("pnpm"); expect(prompt).toContain("JSON"); }); it("parses valid extraction response", () => { const raw = JSON.stringify({ shouldSave: true, facts: [ { fact: "Use pnpm", scope: "global", category: "Tooling" }, ], }); const result = parseExtractionResponse(raw); expect(result.shouldSave).toBe(true); expect(result.facts[0].fact).toBe("Use pnpm"); }); it("handles malformed JSON gracefully", () => { const result = parseExtractionResponse("not json at all"); expect(result.shouldSave).toBe(false); expect(result.facts).toHaveLength(0); }); }); 

11. Usage Guide

Installation

# Clone and install git clone https://github.com/you/ai-context-manager cd ai-context-manager npm install npm run build npm link # makes `ai-ctx` available globally 

package.json

{ "name": "ai-context-manager", "version": "1.0.0", "bin": { "ai-ctx": "./dist/cli/index.js" }, "scripts": { "build": "tsc", "dev": "ts-node src/cli/index.ts", "test": "jest" }, "dependencies": { "commander": "^12.0.0" }, "devDependencies": { "@types/node": "^20.0.0", "jest": "^29.0.0", "ts-jest": "^29.0.0", "typescript": "^5.0.0" } } 

tsconfig.json

{ "compilerOptions": { "target": "ES2022", "module": "commonjs", "lib": ["ES2022"], "outDir": "./dist", "rootDir": "./src", "strict": true, "esModuleInterop": true, "skipLibCheck": true }, "include": ["src"], "exclude": ["node_modules", "dist"] } 

Set up your API keys

export ANTHROPIC_API_KEY=sk-ant-... export OPENAI_API_KEY=sk-... export GEMINI_API_KEY=AI... 

Create your global context

# Opens in $EDITOR ai-ctx context edit --scope global 

Example ~/.ai-context/global.md:

## Coding Preferences - Always use TypeScript with strict mode - Prefer functional patterns; avoid classes where unnecessary - Use pnpm, never npm or yarn ## Communication Style - Be concise. No filler phrases. - Show code first, explain after. 

Create project context

# In your project root ai-ctx context edit --scope project 

Or add facts directly:

ai-ctx context add "Run tests with: make test && make lint" --category Commands ai-ctx context add "Uses hexagonal architecture — adapters in /infra" --category Architecture 

Chat

# Interactive REPL with context ai-ctx chat # Single message ai-ctx chat "Refactor this function to use async/await" # Use a specific provider ai-ctx chat --provider ollama # Preview what context will be injected ai-ctx chat --dry-run # Disable context injection ai-ctx chat --no-context 

In-REPL commands

CommandAction/contextPrint the loaded context/save <fact>Manually save a fact to project context/exitQuit 

View active context

ai-ctx context show # merged resolved context ai-ctx context list # list all active files with paths 

Context resolution order (visual)

~/.ai-context/global.md priority 0 (always loaded) /home/user/work/AICONTEXT.md priority 40 (ancestor) /home/user/work/myapp/AICONTEXT.md priority 100 (project — wins) /home/user/work/myapp/.ai-context/local.md priority 1000 (local — highest) 

Higher priority files are appended later in the merged system prompt, so their content has recency advantage in the model's attention window.

Auto-population

Every 5 conversation turns (configurable), the system asks the LLM to extract new facts from the conversation and writes them back to the appropriate context file automatically. You can tune this in ~/.ai-context/config.json:

{ "autoPopulate": true, "autoPopulateInterval": 3} 

Set "autoPopulate": false to disable entirely.

Built with TypeScript. Zero runtime dependencies beyond commander for CLI parsing. Providers use native fetch — no SDKs required.

