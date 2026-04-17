# CoEdit Desktop — Product Design

## 0. TL;DR for the Reviewer

CoEdit Desktop is a desktop AI-assisted collaborative rough-cut editor. It is built as a **production-shaped MVP**, not a toy: Electron + React + Node with a decoupled analysis sidecar, Canvas-rendered multi-track timeline, Command-Pattern undo/redo, SQLite + JSON persistence, zod-validated IPC, pluggable LLM providers with an agent-loop interface, and signed-capable electron-builder packaging. Three delivery tiers: a 2-day M1 vertical slice plus 3–4 days total project polish, shipped with demo video, ADRs, and live dev metrics.

Every design choice in this document is traceable to either (a) a line in the target JD, or (b) a concrete interview talking point. Things that don't earn their keep are cut.

---

## 1. Product Definition

**CoEdit Desktop** is a desktop AI-assisted collaborative rough-cut editor built with **Electron + React + Node**. It demonstrates senior-level desktop app architecture, multi-track timeline design, real-time preview pipelines, process-boundary engineering, and Human-AI co-creation workflow — shaped to map directly onto the target JD.

It is **not** a one-click auto-video generator. It is a **Human-AI Co-creation** workflow: AI proposes editable rough-cut suggestions; the user reviews, accepts, rejects, and refines them inside a timeline editor. **Final control always stays with the human.**

---

## 2. JD Mapping (Explicit Coverage Table)

Every JD line maps to a deliverable. If something isn't here, it's not worth building.

### Responsibilities (primary)
| JD Line | Where It Shows Up |
|---|---|
| Electron + React + Python/Node 专业级视频后期全链路应用 | §7 Architecture · §11 IPC · §19 Backend Service (Node sidecar, FastAPI-compatible pattern) |
| 覆盖从前端渲染到本地数据存储的完整流程 | §13 Timeline+Preview (Canvas) · §18 Storage (SQLite + JSON) · §26 M1 E2E flow |
| 高性能渲染架构,复杂时间线、多轨剪辑及实时预览 | §13.4 Canvas rendering · §14 Preview three-layer split · §16 Performance (Dev Metrics) |
| 工程规范,优化 IPC 进程通信 | §11 IPC (zod + timeout + cancel) · §21 Engineering Standards |
| 独立负责 Python/Node 后端服务(如 FastAPI)的开发 | §19 Node Analysis Service sidecar with OpenAPI, interface-compatible with FastAPI |
| 业务逻辑处理及数据同步 | §11 IPC events · §12 Task System · main ↔ renderer state sync |

### Qualifications (must-have)
| JD Line | Where It Shows Up |
|---|---|
| 精通 React / TypeScript | §7 Tech Stack · §8 Module Breakdown · TS strict throughout |
| 构建复杂交互界面与高可维护性组件架构 | §9 Data Model · §13 Timeline-engine / resolver / adapter split |
| Electron 专家: 主/渲染进程通信、Node 原生能力、系统调用及打包更新全流程 | §11 IPC · §17 Security · §23 Packaging (dmg + exe + electron-updater) |
| Python/Node 及常用基建 (SQL/NoSQL, MQ, Redis) | §18 SQLite · §19 Node sidecar · MQ/Redis explicitly addressed in ADR-006 |
| 扎实的 API 设计、安全及性能调优能力 | §11 IPC + §19 OpenAPI + §17 Security + §16 Performance |

### Bonus Points
| JD Line | Where It Shows Up |
|---|---|
| WebAssembly/WebCodecs/ffmpeg/H.264+ | §14.3 WebCodecs player-adapter · §19 ffmpeg-static in sidecar |
| AI Agent/LLM/RAG 研发或端侧推理优化 | §15 AI Layer (Agent Loop + SegmentRetriever = RAG) · OllamaProvider interface |
| 开源项目/技术博客 | §27 Deliverables · §29 Interview Arsenal · §30 Methodology as blog post |

---

## 3. Design Principles

1. **AI proposes, human decides.** AI never overwrites committed tracks. Suggestions land in a draft layer.
2. **Architecture over feature flashiness.** Clean layering is the deliverable.
3. **Desktop-native first.** This must look and behave like a desktop tool, not a browser tab.
4. **Editor abstractions before visual polish.** Timeline engine, Command Pattern, preview resolver.
5. **Process boundaries are explicit.** Renderer ≠ main ≠ sidecar. No crossing without typed contracts.
6. **Heavy payloads don't travel over IPC repeatedly.** Write to disk, pass paths + summaries.
7. **Performance is evidenced, not claimed.** Dev Metrics panel in-product, numbers in README.
8. **Language-agnostic backend pattern.** Node sidecar is interface-equivalent to a FastAPI service.
9. **Reversibility is a first-class property.** Every edit is a reversible Command.
10. **Demos must be deterministic.** MockProvider exists because live LLM calls fail at the worst moment.

---

## 3.5 Positioning — What CoEdit Is Not

CoEdit is **not**:
- A replacement for CapCut, Descript, or Runway — those are consumer products with years of UX investment
- A better video generator than Sora or Veo — those are generation, not editing
- A business — there is no pricing page, no retention strategy

CoEdit **is**:
- A **reference architecture** for how an AI-native desktop editor should be structured
- A **diagnostic** that reveals which architectural choices a candidate takes seriously
- A **portfolio piece** where every line maps to an interview conversation

This framing preempts the "how is this different from X?" question: CoEdit is not competing with X. It's a 2-day M1 vertical slice and a 3–4 day polished architecture study, shipped complete.

---

## 4. MVP Goals and Non-goals

### 4.1 Goals
Deliver a demoable desktop prototype that:
- Imports local video and persists project state (JSON bundle + SQLite)
- Runs local analysis in an out-of-process Node sidecar → `analysis.json`
- Calls an LLM through a pluggable provider → `edit-plan.json`
- Shows suggestions in a Canvas-rendered draft/suggestion layer
- Supports accept/reject/commit with Command-Pattern undo/redo
- Ships signed-capable electron-builder config producing `dmg`/`exe`
- Has unit tests, ADRs, architecture diagrams, demo video
- Shows real performance numbers via an in-product Dev Metrics overlay

### 4.2 Non-goals
- Professional export pipeline (render, transcode, master)
- Advanced audio mixing, keyframe animation, effects graph
- Full auto-update rollout (strategy documented only)
- Distributed backend (Redis/MQ) — local task queue is sufficient
- Real-time multi-user collaboration
- Full ASR pipeline (optional adapter + subtitle import only)

---

## 5. Core User Scenario

**Short-form rough-cut co-editing.**

1. User creates a project and imports a local video.
2. Analysis Service runs in the sidecar, writes `analysis.json`.
3. User types a goal: *"Give me a 20-second rough cut, prefer stronger pacing."*
4. Agent Loop + SegmentRetriever + LLM Provider produce `edit-plan.json`.
5. Suggestions appear as clips on the draft/suggestion track.
6. User accepts, rejects, or edits — each action is a reversible Command.
7. Accepted clips commit to the committed tracks. Project saves.
8. User closes and reopens the project; state is fully restored.

---

## 6. Analysis Paths

Two entry paths, unified downstream model.

### 6.1 Visual-led (primary, M1)
`video → shot-change detection → per-shot motion/feature extraction → analysis.json → agent + LLM → edit-plan.json`

**M1 pipeline (in `apps/analysis-service`)**:
1. `ffprobe` for metadata (duration, fps, resolution, streams)
2. `ffmpeg -vf select='gt(scene,0.3)'` extracts scene-change timestamps (histogram-diff threshold)
3. For each shot: sample 3 frames, compute motion score (mean absolute pixel delta), extract one keyframe as thumbnail
4. Optional: OCR via a pluggable adapter (M3)
5. Write normalized `SegmentFeature[]` to `analysis.json`

This is real shot detection, not naive fixed-window slicing. The ffmpeg `scene` filter is a one-line invocation — low implementation cost, high credibility gain. README shows the command and the rationale.

Best for: B-roll, product showcases, silent content, pacing-driven edits.

### 6.2 Audio-led (optional, M2/M3)
`video → transcript/subtitle → semantic enrichment → analysis.json → LLM → edit-plan.json`

Signals: transcript, keywords, optional sentence summaries.

Best for: talking-head, interviews, tutorials.

### 6.3 Unified `SegmentFeature` model
Both paths normalize to one structure. See §9.

### 6.4 Priority
M1 implements visual-led only. Audio-led is M2+ enhancement.

---

## 7. Tech Stack

| Area | Choice | Rationale |
|---|---|---|
| Shell | Electron (latest stable) | JD requirement; desktop-native |
| UI | React 18 + TS 5 | JD requirement; industry standard |
| Build | Vite + vite-plugin-electron | Fast dev loop; standard setup |
| State | Zustand | Small, typed, no boilerplate |
| Sidecar | Fastify + zod + OpenAPI | FastAPI-equivalent interface in Node |
| SQL | SQLite via `better-sqlite3` | JD SQL requirement; zero-config |
| Media | `ffmpeg-static` + `fluent-ffmpeg` | JD bonus (ffmpeg); native perf |
| LLM | Pluggable `LLMProvider` | Testability; no vendor lock-in |
| Packaging | electron-builder + electron-updater | JD requires packaging + updates |
| Monorepo | pnpm workspaces | Right-sized; turbo/nx overkill |
| Test | Vitest + fast-check + Playwright-Electron | Property tests for engine logic; real E2E |
| Lint | ESLint flat + `eslint-plugin-boundaries` | Enforces architecture at lint time |

### Why Node, not FastAPI
JD lists Python **or** Node. Node is chosen for the MVP because:
1. 2-day M1 delivery demands familiar toolchain
2. ffmpeg ecosystem is more mature in Node
3. The sidecar is a **separate OS process with OpenAPI** — interface-equivalent to FastAPI, so the architectural story is identical

Proactive interview response (ADR-001): *"If we needed CV/ML locally, we'd migrate this service to FastAPI + Pydantic with zero changes to the rest of the system, because the service boundary is defined by an OpenAPI contract the main process consumes via a typed client."*

---

## 8. Architecture

```text
┌──────────────────────────────────────────────────────────┐
│ Renderer (React UI)                                      │
│  Timeline (Canvas) · Preview · AI Panel · Task Panel     │
│  · Project Panel · Dev Metrics                           │
└──────────────────────────────────────────────────────────┘
                         ▲
                         │  Preload (allowlisted API bridge)
                         ▼
┌──────────────────────────────────────────────────────────┐
│ Main Process                                             │
│  IPC Router · Command Bus · Project Manager              │
│  Task Manager · Storage Manager (SQLite + FS)            │
│  Service Supervisor (sidecar lifecycle)                  │
└──────────────────────────────────────────────────────────┘
      ▲                                         ▲
      │ spawn + HTTP/WS                         │ worker_threads
      ▼                                         ▼
┌──────────────────────────┐      ┌─────────────────────────┐
│ Analysis Service (Node)  │      │ In-process Workers      │
│ Fastify + OpenAPI + WS   │      │ (only if needed)        │
│ ffmpeg + segmenter       │      └─────────────────────────┘
│ result writer            │
└──────────────────────────┘
      ▲
      │ LLMProvider
      ▼
┌──────────────────────────┐
│ LLM (Claude / OpenAI /   │
│ Mock / Ollama)           │
└──────────────────────────┘

packages/shared — zod schemas, types, IPC contracts
packages/llm-provider — provider interface + implementations + agent loop
```

### Layer responsibilities

| Layer | Owns | Forbidden |
|---|---|---|
| **Renderer** | UI, timeline canvas, preview, AI/Task/Project panels, Zustand store, `engine/` | `fs`, `child_process`, `path`, `require`, `fetch` to external hosts |
| **Preload** | Allowlisted `contextBridge` surface only | Business logic, file I/O, process spawn |
| **Main** | IPC router, Command Bus, Task Manager, Storage Manager, Service Supervisor, window lifecycle | Heavy/long work (delegated to sidecar) |
| **Sidecar** | ffmpeg/ffprobe work, segmentation, motion scoring, optional ASR/OCR adapters, `analysis.json` writes | Any direct coupling to main internals |

Boundaries enforced at lint time via `eslint-plugin-boundaries`.


### 8.1 M1 UI text mockup (to remove guessing)

The MVP only needs **credible tool UX**, not polished visual design. Commit the first-pass labels below early so Codex does not invent product copy or panel structure.

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│ CoEdit                                      Project: Demo / Status: Ready   │
├──────────────────────┬───────────────────────────────────────┬──────────────┤
│ Project Panel        │ Preview                               │ AI Panel     │
│ - New Project        │ [ video frame / poster ]              │ Goal         │
│ - Open Project       │                                       │ [__________] │
│ - Import Video       │ Playhead: 00:08.400                   │ Duration     │
│ - Save Project       │ Zoom: 1.0x                            │ [ 20 sec ]   │
│                      │                                       │ [Generate Rough Cut] │
├──────────────────────┴───────────────────────────────────────┴──────────────┤
│ Timeline (Canvas)                                                           │
│ Ruler                                                                        │
│ Video Track      [ committed clips ]                                         │
│ Suggestion Track [ AI draft suggestions ]                                    │
│ Subtitle Track   [ optional / future ]                                       │
├──────────────────────┬───────────────────────────────────────┬──────────────┤
│ Task Panel           │ Dev Metrics (⌘⇧D)                    │ Inspector    │
│ analyze: running 65% │ FPS 58 | IPC P50 8ms | P95 21ms      │ reason text  │
│ plan: queued         │ sidecar ok | agent steps 4           │ clip timing  │
└──────────────────────┴───────────────────────────────────────┴──────────────┘
```

**M1 copy rules**
- Primary CTA: `Generate Rough Cut`
- Suggestion actions: `Accept`, `Reject`, `Commit All`
- Task states: `queued`, `running`, `done`, `failed`, `interrupted`, `cancelled`
- Empty-state text:
  - Preview: `Import a local video to begin`
  - AI Panel: `Describe the pacing or story goal for the rough cut`
  - Timeline: `Suggestions appear on the draft layer first`

These labels are intentionally plain. Polished marketing copy is noise for M1; explicit text prevents agent drift and makes the demo deterministic.

---

## 9. Data Model

All types below have matching zod schemas in `packages/shared/schemas/`. **Zod schemas are the source of truth; TS types are derived via `z.infer<typeof Schema>`.** Never duplicate.

### Project
```ts
type Project = {
  id: string;
  schemaVersion: string;
  name: string;
  rootPath: string;
  createdAt: string;
  updatedAt: string;
  mediaAssets: MediaAsset[];
  timeline: Timeline;
  taskIds: string[];
  analysisResults: Record<string, string>; // assetId -> analysis.json path
  editPlans: Record<string, string>;        // planId  -> edit-plan.json path
  settings: ProjectSettings;
};
```

### Timeline
```ts
type Timeline = {
  id: string;
  durationMs: number;
  playheadMs: number;
  committedTracks: TimelineTrack[];
  draftTracks: TimelineTrack[];
  history: CommandSnapshot[];
  future: CommandSnapshot[];
};

type TimelineTrack = {
  id: string;
  type: 'video' | 'subtitle' | 'suggestion';
  name: string;
  visible: boolean;
  locked: boolean;
  clips: TimelineClip[];
};

type TimelineClip = {
  id: string;
  assetId: string;
  startMs: number;
  endMs: number;
  sourceStartMs: number;
  sourceEndMs: number;
  selected?: boolean;
  suggestedByAI?: boolean;
  reason?: string;
};
```

### Command (undo/redo backbone)
```ts
type TimelineCommand =
  | { type: 'applySuggestion'; suggestionId: string }
  | { type: 'rejectSuggestion'; suggestionId: string }
  | { type: 'commitAllSuggestions' }
  | { type: 'moveClip'; clipId: string; deltaMs: number }
  | { type: 'trimClip'; clipId: string; side: 'start' | 'end'; deltaMs: number }
  | { type: 'splitClip'; clipId: string; atMs: number }
  | { type: 'deleteClip'; clipId: string };

interface CommandHandler<C extends TimelineCommand> {
  apply(state: Timeline, cmd: C): Timeline;
  invert(state: Timeline, cmd: C): TimelineCommand;
}

type CommandSnapshot = { cmd: TimelineCommand; inverse: TimelineCommand; at: string };
```

### TaskRecord
```ts
type TaskRecord = {
  id: string;
  type: 'import' | 'analyze' | 'generatePlan' | 'applyPlan';
  status: 'queued' | 'running' | 'done' | 'failed' | 'interrupted' | 'cancelled';
  progress: number;
  input?: Record<string, unknown>;
  outputPath?: string;
  error?: string;
  createdAt: string;
  updatedAt: string;
};
```

### AnalysisResult / SegmentFeature
```ts
type AnalysisResult = {
  schemaVersion: string;
  projectId: string;
  assetId: string;
  durationMs: number;
  segments: SegmentFeature[];
};

type SegmentFeature = {
  segmentId: string;
  startMs: number;
  endMs: number;
  transcript?: string | null;
  visualSummary?: string | null;
  ocr?: string[];
  motionScore: number;
  keywords?: string[];
  candidateScore?: number;
};
```

### EditPlan / EditSuggestion
```ts
type EditPlan = {
  schemaVersion: string;
  projectId: string;
  assetId: string;
  userGoal: string;
  targetDurationMs?: number;
  suggestions: EditSuggestion[];
  notes?: string[];
  promptVersion?: string;
  agentTrace?: AgentStep[];  // for debug and demo transparency
};

type EditSuggestion = {
  id: string;
  segmentId: string;
  useStartMs: number;
  useEndMs: number;
  targetTrack: 'suggestion';
  reason: string;
};
```

---

## 10. Local File Layout

```text
project-root/
  project.json
  assets/
    raw-video.mp4
  analysis/
    analysis.json
  plans/
    edit-plan.json
  cache/
    keyframes/
    thumbnails/
    waveforms/
  logs/
    task.log
  .coedit-lock
```

Global (user-data dir):
```text
coedit-userdata/
  coedit.db             # SQLite — recent projects, task history
  logs/
```

---

## 11. IPC Design

### Principles
1. Request/response for low-frequency commands
2. Pushed events for async state
3. Large outputs written to disk; only `{ path, summary }` over IPC
4. **All IPC payloads zod-validated** on both ends
5. **Every invoke has a timeout**; tasks support AbortSignal (M2)
6. Contracts centralized in `packages/shared/ipc/`

### Command channels
```ts
'project:create' | 'project:open' | 'project:save' | 'project:recent'
'media:import'
'analysis:start' | 'analysis:cancel'
'plan:generate' | 'plan:cancel'
'timeline:dispatch'          // single channel for all TimelineCommand
'timeline:undo' | 'timeline:redo'
'settings:get' | 'settings:update'
```

### Event channels
```ts
'task:created' | 'task:progress' | 'task:completed' | 'task:failed' | 'task:cancelled'
'project:updated'
'preview:stateChanged'
'service:statusChanged'
```

### Payload strategy
Small → direct return. Large → metadata + path:
```ts
{ taskId: 'task_001', outputPath: '/.../analysis.json', summary: { segmentCount: 12 } }
```

### Preload API
```ts
window.coedit.project.create(input): Promise<ProjectSummary>
window.coedit.media.import(input): Promise<MediaAsset>
window.coedit.analysis.start(input, { signal }): Promise<TaskHandle>
window.coedit.timeline.dispatch(cmd): Promise<void>
window.coedit.tasks.subscribe(handler): Unsubscribe
```

Preload is the bridge, not the engine.

---

## 12. Task System

### State machine
`queued → running → done | failed | interrupted | cancelled`

### Task types
`import | analyze | generatePlan | applyPlan`

### Responsibilities
- Task Manager lives in main
- SQLite persistence; tasks survive app restart
- On restart, `running` → `interrupted`, surfaced in UI
- Progress pushed via events, never polled
- Cancellation (M2): AbortSignal propagates to sidecar WebSocket
- Retry (M2): exponential backoff, configurable per task type

The Task Panel makes orchestration visible in the product — proof of desktop productivity-tool UX and async workflow maturity.

---

## 13. Timeline Architecture

### 13.1 Two-layer model
- `committedTracks` — accepted content
- `draftTracks` — AI suggestions not yet accepted

AI never mutates committed tracks. "Accept" is a Command that moves a clip from draft to committed.

### 13.2 Minimum tracks
video, subtitle, suggestion.

### 13.3 Command Pattern — the undo/redo backbone
Every edit is a `TimelineCommand`. Each has a matching `invert()`. `history` / `future` are `CommandSnapshot` stacks. Premiere / FCP / DaVinci all use this pattern — it's what makes professional editors feel predictable and reversible.

Benefits:
- Undo/redo is free once Commands exist
- Commands are serializable → replayable, testable, mockable
- AI suggestions and user edits share the same dispatch path

### 13.4 Canvas rendering (not DOM)
Timeline is drawn on Canvas because:
- Thousands of clips × many tracks will kill FPS in DOM
- Canvas gives deterministic paint budget per frame
- Hit-testing, snap, selection are cleaner

Render structure:
- `timeline-engine.ts` — pure state + Command dispatch, rendering-agnostic
- `timeline-canvas.tsx` — requestAnimationFrame loop, layered (ruler / tracks / clips / overlays / playhead)
- **M1**: single full-frame redraw per rAF tick on state change — simple, correct
- **M2**: dirty-layer tracking + viewport-aware rendering — optimized

This two-stage delivery is explicit: M1 proves the architecture, M2 proves the performance optimization chops.

---

## 14. Preview Architecture

Three modules, kept explicit:

### 14.1 `timeline-engine.ts`
Authoritative timeline state. Emits change events. Rendering-agnostic.

### 14.2 `preview-resolver.ts`
Pure function: `(timeline, playheadMs) → ResolvedFrame`. Answers *"at this instant, which asset, which source frame, on which track, with what transform."*

### 14.3 `player-adapter.ts`
Takes the `ResolvedFrame` and paints pixels. Two implementations:

**`HTMLVideoElementAdapter`** (default, M1)
- Single `<video>` element; works for single-track preview
- Broadest compatibility, smallest surface area
- Good enough for MVP demo

**`WebCodecsAdapter`** (M3 stretch)
- `VideoDecoder` → `VideoFrame` → `OffscreenCanvas`
- Required for frame-accurate seek, multi-track compositing, pre-decoded scrubbing cache, future WebGL/WebGPU effect chains
- **M1 ships only the interface; the class file exists with a `throw new Error('WebCodecsAdapter: M3 feature')` body.** This proves architectural foresight without over-committing.

### 14.4 Proxy media (M2)
On import, generate a 480p proxy. Preview uses proxy; export (future) uses original. Standard NLE pattern.

### 14.5 Snap / selection / shortcuts (M2)
Snap to clip edges, playhead, markers. Single/range/multi selection. J/K/L playback, I/O in/out, `[` `]` trim, `⌘Z` / `⌘⇧Z`.

---

## 15. AI Layer

This section is deliberately deeper than "call LLM, parse JSON" — because the JD's bonus line is AI Agent / LLM / RAG, and the interview will probe it.

### 15.1 LLMProvider interface
```ts
interface LLMProvider {
  name: string;
  generateJSON<T>(params: {
    systemPrompt: string;
    userPrompt: string;
    schema: ZodType<T>;
    signal?: AbortSignal;
  }): Promise<T>;
}
```

Implementations: `ClaudeProvider`, `OpenAIProvider`, `MockProvider`, (future) `OllamaProvider`.

**`MockProvider` is required** — demo reliability demands it. §15.5 details its deterministic strategy.

### 15.2 Agent Loop (real, not single-shot)
The M1 agent runs one iteration by default, but the **interface and step types are the full agent shape**. This is critical for the JD's "AI Agent" line to hold up under questioning.

```ts
type AgentStep =
  | { type: 'plan'; thought: string }
  | { type: 'tool_call'; tool: string; args: unknown }
  | { type: 'tool_result'; tool: string; result: unknown }
  | { type: 'respond'; output: EditPlan }
  | { type: 'error'; error: string };

type AgentTools = {
  'retriever.query': (args: { q: string; k: number }) => Promise<SegmentFeature[]>;
  // future: 'preview.peek', 'timeline.inspect', etc.
};

interface AgentLoop {
  run(input: {
    goal: string;
    analysis: AnalysisResult;
    tools: AgentTools;
    provider: LLMProvider;
    maxSteps?: number;
    onStep?: (step: AgentStep) => void;
  }): Promise<EditPlan>;
}
```

**M1**: `maxSteps=2`, but the visible trace is the full mini-agent chain: `plan → tool_call(retriever.query) → tool_result → respond`. Step 1 decides what to retrieve from the analysis; step 2 synthesizes the edit plan from retrieved segments. JSON self-correction retries once on bad output.
**M2**: `maxSteps=3+`, agent may re-query the retriever with a refined query derived from the user goal, or call additional tools.
**M3**: multi-step reasoning with live-streamed steps to UI.

Why this matters: one-shot `LLM → JSON` is not meaningfully different from a glorified API wrapper. A trace containing **planning + tool use + tool result + response** makes the "I built an AI agent" claim concrete and 5-seconds-defensible in a demo.

The `agentTrace` field in `EditPlan` records the ordered steps and is rendered in Dev Metrics. **Demo-critical**: showing the trace live makes the agent behavior observable instead of rhetorical.

### 15.3 SegmentRetriever (RAG scaffold)
```ts
interface SegmentRetriever {
  query(q: string, k: number): Promise<SegmentFeature[]>;
}
```
- **M1**: `KeywordRetriever` — BM25-lite scoring over keywords / transcript / OCR; **the agent loop invokes it as a tool in M1**
- **M2**: agent re-queries retriever with a refined query derived from the goal
- **M3**: `EmbeddingRetriever` — local embedding model, full RAG

"RAG" is a loaded word. Our use is honest: retrieve relevant segments → stuff into prompt context → generate plan. The interface supports swapping keyword → embedding without touching the agent.

### 15.4 Prompt templates
Versioned and committed:
```
packages/llm-provider/prompts/
  edit-plan@v1.md
  segment-query@v1.md
```

Example `edit-plan@v1.md`:
```markdown
# System
You are a professional video editor's assistant. You generate rough-cut plans
as JSON conforming to the EditPlan schema. Never invent segments that don't
exist in the provided analysis. Prefer high-motion segments for pacing-driven
goals and high-transcript-density segments for speech-driven goals.

# User
Goal: {{goal}}
Target duration: {{targetDurationMs}} ms (null = flexible)

Available segments (top-k relevant):
{{#each retrievedSegments}}
- segmentId={{segmentId}}, {{startMs}}-{{endMs}}ms, motion={{motionScore}},
  transcript="{{transcript}}", keywords={{keywords}}
{{/each}}

Produce an EditPlan JSON with 3-7 suggestions. Each suggestion must include
a human-readable `reason` (one sentence).
```

Plans record `promptVersion` for traceability.

### 15.5 MockProvider strategy
The M1 MockProvider must produce **valid, sensible, deterministic** output — otherwise the demo looks broken even with real LLMs.

Strategy:
```
Given AnalysisResult with segments[], produce EditPlan:
1. Sort segments by candidateScore (or motionScore fallback) desc
2. Take top N such that sum(duration) ≈ targetDurationMs (default 20s)
3. For each chosen segment:
     useStartMs = segment.startMs
     useEndMs   = min(startMs + 3000, segment.endMs)
4. Reason template:
     "High motion (score=X.XX); good pacing for '<goal keyword>'"
```

This gives believable output offline for demos and tests, with zero LLM calls.

### 15.6 Robustness
- **JSON self-correction**: on zod parse failure, send error back to LLM once
- **Token budget**: if `segments × avgTokens` exceeds budget, summarize first
- **Result caching**: `hash(analysisVersion + goal + providerName + promptVersion)` → cached plan
- **Streaming (M3)**: plan streams suggestion-by-suggestion as generated
- **Demo fallback**: `COEDIT_LLM_PROVIDER=mock` env var — live demo can switch if a real API fails at the worst moment

---

## 16. Performance Design

### 16.1 Guarantees
- Heavy analysis never in renderer — sidecar only
- Large payloads on disk; only paths over IPC
- Timeline scroll/zoom/drag uses rAF, no layout thrash
- Playhead updates batched per frame
- Viewport-aware rendering (M2)
- Frame cache ±N around playhead (M2)

### 16.2 Dev Metrics panel (M1 — non-negotiable)
An in-product overlay. **M1 ships a basic version** because numbers in the demo > prose claims.

M1 metrics:
- FPS (timeline + preview), with the counter turning red when FPS < 30
- IPC call count + P50/P95 latency
- Current task list + elapsed time
- Sidecar health + last round-trip
- Last agent run timeline (`plan → tool_call → tool_result → respond`)

M2 additions:
- Long tasks (> 50 ms) count
- Main-process CPU / RSS
- Agent step timeline

Toggle via View menu or `⌘⇧D`. **This panel is the single highest-leverage demo asset** — it converts "I care about performance" into "I measured it."

---

## 17. Security and Electron Standards

Required (all M1):
- `contextIsolation: true`
- `nodeIntegration: false`
- `sandbox: true` for renderer
- `webSecurity: true`
- Strict CSP in `index.html`
- Allowlisted preload surface
- zod validation at every IPC boundary
- Path normalization + project-root containment check
- `will-navigate` / `new-window` interception
- ASAR integrity enabled
- Electron fuses: disable `runAsNode`, `enableNodeCliInspectArguments`, etc.
- Native modules (better-sqlite3) rebuilt via `@electron/rebuild`

---

## 18. Storage Strategy

### 18.1 Two-tier storage
- **SQLite** (`better-sqlite3`, WAL mode) — project index, task records, recent projects. User-data dir.
- **Project bundle** (folder on disk) — self-contained, shareable. JSON files + assets + cache.

### 18.2 Why SQLite (ADR-003)
- JD requires SQL capability demonstration
- Cross-project queries ("recent", "task history") are awkward in JSON
- Task records need atomic updates — JSON writes aren't transactional
- Zero setup, embedded, no server
- SQLite's `JSON` support lets us store complex records cleanly

### 18.3 M1 vs M2 scope
**M1**: minimal SQL — two tables (`projects`, `tasks`), plain CRUD, single schemaVersion (no migration runner yet).
**M2**: migration runner with `migrations[vN→vN+1](data)`, applied on open, failure → read-only mode.
**M3**: asset dedup by SHA-256, project lock file, external-modification detection, checkpoint snapshots.

This split keeps M1 achievable while preserving the story.

### 18.4 Schema versioning
Every persisted file includes `schemaVersion`. Migration framework lands in M2.

---

## 19. Backend Service Strategy

### 19.1 Node Analysis Service (M1)
Runs as a **separate OS process**, spawned by main via `child_process.spawn`.

- **Framework**: Fastify (perf + plugin ecosystem)
- **Validation**: zod via `fastify-type-provider-zod`
- **Docs**: `@fastify/swagger` auto-generates OpenAPI at `/docs`
- **Protocols**: HTTP for commands, WebSocket for progress
- **Health**: `/healthz` polled by Supervisor
- **Port**: ephemeral, written to a lockfile main reads

### 19.2 Service Supervisor (main)
**M1**:
- Spawn sidecar on app start
- Poll `/healthz`
- SIGTERM on app quit; SIGKILL after timeout
- Crash → log + notify UI

**M2**:
- Auto-restart (max N within window)
- Port conflict fallback
- Typed service client generated from OpenAPI

### 19.3 Why this pattern matches FastAPI
The boundary is identical to a FastAPI sidecar. Replacing Node with FastAPI would change only the sidecar — the rest of the system (main's typed client, contracts, lifecycle) is identical. This is how we answer the JD's Python backend line without pretending to be a Python dev.

### 19.4 SQL / NoSQL / MQ / Redis (ADR-006)
- **SQL**: SQLite (§18)
- **NoSQL**: not needed for single-machine
- **MQ/Redis**: not needed; in-memory Task Manager is correct for single-machine. Interface is designed so a future BullMQ/Redis backend is drop-in — explicit in ADR

---

## 20. Testing Strategy

### 20.1 Unit (Vitest + fast-check) — M1
- All zod schemas — round-trip, invalid input rejection
- `timeline-engine` — property-based tests with `fast-check`; generated timelines verify `apply(invert(apply(x))) === apply(x)` for every supported Command
- IPC contracts — type + runtime validation
- MockProvider — deterministic, schema-compliant

### 20.2 Integration — M2
- Task Manager state transitions + fake sidecar
- SQLite migrations forward + rollback
- Analysis Service endpoints + fixture video

### 20.3 E2E (Playwright-Electron) — M2
Smoke path: launch → import fixture → analyze → generate plan → accept → save → reopen → verify.

### 20.4 Fixtures
`fixtures/videos/` — 3 short standard videos (B-roll, interview, product demo). Fetched by a setup script.

### 20.5 CI
- `pnpm typecheck && pnpm lint && pnpm test && pnpm build`
- Performance budget (M2): preview FPS ≥ 30 on fixture, IPC P95 ≤ 50 ms

---

## 21. Engineering Standards

### Monorepo
pnpm workspaces. Turbo/nx overkill at this scale (ADR-005).

### Toolchain
- ESLint flat config + Prettier
- `eslint-plugin-boundaries` — enforces renderer ⊄ main, main ⊄ renderer, no `fs` in renderer
- Husky + lint-staged + commitlint (Conventional Commits)
- TypeScript strict, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`

### Conventions
- Soft cap 300 LOC per file; hard cap 500 LOC
- Public interfaces have JSDoc
- Commits follow Conventional Commits
- `*.test.ts` co-located with implementation

### CI (GitHub Actions)
- PR: typecheck + lint + test + build
- main: electron-builder dry-run
- Tag: release workflow with signed artifacts (signing keys via secrets)

---

## 22. Observability

- **Structured logging** (pino) — JSON, rotated daily, size-capped
- **Performance marks** — `performance.mark/measure` on key paths (analyze, plan, applySuggestion, preview.seek)
- **Crash reporting** — electron-crashreporter; Sentry stub (opt-in)
- **Debug menu** — "Export Diagnostics" → zip with logs + redacted project state + metrics snapshot
- **Telemetry** — opt-in only, anonymized, off by default

---

## 23. Packaging and Update

### 23.1 electron-builder — M1
- Targets: `dmg` (macOS), `nsis exe` (Windows)
- `asar: true` + integrity
- Electron fuses configured
- Code signing hooks wired (no-op for MVP, ready for certs)

### 23.2 electron-updater — M2 (strategy + wiring, not live feed)
- Wired into build
- Static-file update feed on GitHub Releases / S3 documented
- Signed manifest + delta updates designed
- ADR-004 covers rationale

### 23.3 Why this is enough
JD says *"packaging and updating full flow."* Shippable `dmg`/`exe` + electron-updater wiring + signed-capable config + documented rollout strategy satisfies "full flow" without a live server. Interview answer (ADR-004): *"Implementing the live update feed is a configuration step, not an engineering step — I've designed it, and the code path is in place."*

---

## 24. Failure Paths

| Failure | Handling |
|---|---|
| Analyze failure | Error + retry; `analysis.json` unchanged |
| Plan generation failure | Project preserved; regenerate button; bad-JSON self-correction one retry |
| Sidecar crash | M1 log + notify; M2 auto-restart N times then UI offers "Restart" + Export Diagnostics |
| Interrupted tasks | Marked `interrupted` on reopen, visible in Task Panel |
| Concurrent modification (M3) | mtime check on save; prompt user to reload or overwrite |
| Corrupt project.json | Migration fallback → read-only → export to new project |
| LLM API failure in demo | `COEDIT_LLM_PROVIDER=mock` fallback — documented in `DEMO-SCRIPT.md` |

---

## 25. Directory Structure

```text
coedit/
├── apps/
│   ├── desktop/
│   │   └── src/
│   │       ├── main/
│   │       │   ├── ipc/
│   │       │   ├── commands/
│   │       │   ├── project/
│   │       │   ├── tasks/
│   │       │   ├── storage/
│   │       │   ├── supervisor/
│   │       │   └── windows/
│   │       ├── preload/
│   │       │   └── index.ts
│   │       └── renderer/
│   │           ├── components/
│   │           │   ├── Timeline/
│   │           │   ├── Preview/
│   │           │   ├── AIPanel/
│   │           │   ├── TaskPanel/
│   │           │   ├── ProjectPanel/
│   │           │   └── DevMetrics/
│   │           ├── engine/
│   │           │   ├── timeline-engine.ts
│   │           │   ├── preview-resolver.ts
│   │           │   ├── player-adapter.ts
│   │           │   ├── command-bus.ts
│   │           │   └── commands/
│   │           ├── store/
│   │           └── hooks/
│   └── analysis-service/
│       └── src/
│           ├── routes/
│           ├── pipeline/
│           └── writers/
├── packages/
│   ├── shared/
│   │   ├── schemas/
│   │   ├── types/
│   │   ├── ipc/
│   │   └── errors/
│   └── llm-provider/
│       ├── interface.ts
│       ├── claude.ts
│       ├── openai.ts
│       ├── mock.ts
│       ├── agent-loop.ts
│       ├── retriever/
│       └── prompts/
├── docs/
│   ├── api/
│   ├── adr/
│   ├── architecture/
│   ├── PROGRESS.md
│   ├── DEMO-SCRIPT.md
│   └── DEPS.md
├── fixtures/
├── scripts/
└── .github/workflows/
```

---

## 26. Milestones

Three tiers. **Never start tier N until tier N-1 is runnable end-to-end.** M1 is ruthlessly scoped for 2-day delivery by a single engineer augmented by Claude Code.

---

### 🎯 Milestone 1 — Must-do (Day 1–2): Architecture-demonstrated vertical slice

**Goal**: a runnable, demoable E2E slice with all architectural boundaries in place. Everything optional is deferred to M2.

**M1.1 — Monorepo + Electron skeleton** (~2h)
- pnpm workspaces: `apps/desktop`, `apps/analysis-service`, `packages/shared`, `packages/llm-provider`
- Electron main/preload/renderer with sandbox + contextIsolation + strict CSP
- Vite + vite-plugin-electron
- **Validation**: `pnpm dev` opens window; preload bridge echoes test message

**M1.2 — Shared contracts** (~2h)
- zod schemas in `packages/shared/schemas/`: Project, Timeline, TaskRecord, AnalysisResult, EditPlan, SegmentFeature, TimelineCommand
- IPC channel constants + request/response contracts in `packages/shared/ipc/`
- **Validation**: `pnpm -F @coedit/shared test` — schema round-trip tests pass

**M1.3 — Canvas timeline + Command Pattern** (~4h)
- `timeline-engine.ts`: pure state + `dispatch(cmd)`, `undo()`, `redo()` with history/future stacks
- `timeline-canvas.tsx`: rAF loop, **full-frame redraw on state change** (M2 adds dirty-layer + viewport culling)
- Commands implemented: applySuggestion, rejectSuggestion, moveClip, deleteClip, commitAllSuggestions
- **Validation**: `pnpm -F @coedit/desktop test timeline-engine` — `fast-check` property tests pass for every Command and generated timeline state

**M1.4 — Node Analysis Service** (~3h)
- `apps/analysis-service`: Fastify + zod + OpenAPI at `/docs`
- `/analyze` POST: ffprobe metadata → **ffmpeg scene-filter for shot-change detection** (threshold 0.3) → per-shot motion score (mean abs pixel delta over 3 sampled frames) → one keyframe thumbnail per shot → writes `analysis.json`
- `/healthz` GET
- WebSocket `/progress` with taskId filter
- **OpenAPI spec artifact**: build step writes `docs/api/analysis-service.openapi.json` from the live Fastify spec and commits it. This file *is* the contract.
- **Validation**: `curl localhost:<port>/healthz` returns 200; analyze a fixture video produces valid `analysis.json` with N shots (N depends on fixture); `docs/api/analysis-service.openapi.json` exists and validates

**M1.5 — Service Supervisor (minimal) + SQLite (minimal)** (~3h)
- Supervisor in main: spawn sidecar, log on crash, SIGTERM on app quit (no auto-restart yet — M2)
- better-sqlite3 with WAL; two tables only: `projects`, `tasks`
- Plain CRUD — no migration runner yet (M2)
- On app start, `tasks.status='running'` rows → `'interrupted'`
- **Validation**: kill app mid-task, reopen, Task Panel shows "interrupted"

**M1.6 — LLM Provider + Agent Loop (2-step, real)** (~4h)
- `LLMProvider` interface + `MockProvider` (deterministic, per §15.5) + `ClaudeProvider` (wired, gated smoke test behind `ANTHROPIC_API_KEY`)
- `AgentLoop.run()` with full `AgentStep` union; **M1 runs `maxSteps=2`** and emits the visible trace `plan → tool_call(retriever.query(goal, k=10)) → tool_result → respond`. JSON self-correction retries once.
- `KeywordRetriever` implementing `SegmentRetriever` (BM25-lite)
- `prompts/edit-plan@v1.md` committed per §15.4
- `agentTrace` written into every `EditPlan.agentTrace` (including MockProvider's synthetic trace)
- **Validation**: `pnpm -F @coedit/llm-provider test` — MockProvider produces valid `EditPlan` on fixture analysis; `EditPlan.agentTrace` contains ordered steps `plan → tool_call → tool_result → respond`

**M1.7 — End-to-end flow + Dev Metrics (basic)** (~3h)
- Full path: create → import → analyze → plan (MockProvider) → accept suggestion → save → reopen
- Task Panel shows progress through every step
- AI Panel shows suggestions + `reason`
- **Dev Metrics overlay (basic)**: FPS counter (turns red when <30), IPC call count + P50 latency, **Agent trace panel** showing last run's step timeline — toggled via `⌘⇧D`
- `docs/DEMO-SCRIPT.md` written: 2-minute walkthrough with exact click sequence
- **Validation**: demo script completes in < 2 min without code changes, FPS visible throughout

**M1.8 — Packaging baseline** (~2h)
- `electron-builder.yml`: dmg (mac) + nsis (win), asar + integrity, fuses
- **Validation**: `pnpm build` produces artifact that launches on a clean path

**M1.9 — Core tests + architecture diagrams** (~2h)
- Vitest covers: shared schemas, timeline commands, `fast-check` property tests for Command reversibility, MockProvider, SQLite basic CRUD
- `docs/architecture/system.mmd` (mermaid system diagram)
- `docs/architecture/flow-import-analyze-plan.mmd` (mermaid sequence)
- **Validation**: `pnpm test` green across all packages; diagrams render on GitHub

**M1.10 — Meta docs** (~1h)
- `CLAUDE.md` + `AGENTS.md` committed
- `docs/PROGRESS.md` up-to-date
- `README.md` skeleton with §28 sections
- **Validation**: reviewer can navigate README → product-design → PROGRESS without friction

**M1 time budget**: ~25 engineer-hours, ~2 days with Claude Code augmentation.

**M1 exit gate (all must pass)**:
```bash
pnpm typecheck && pnpm lint && pnpm test && pnpm build
```
Plus:
- ✅ 2-minute demo runs clean per `DEMO-SCRIPT.md`
- ✅ `dmg` or `exe` launches on a clean path
- ✅ Undo/redo works on every edit action
- ✅ Dev Metrics overlay shows real FPS and IPC numbers
- ✅ Sidecar starts/stops cleanly with the app
- ✅ System + flow diagrams in `docs/architecture/`

---

### 🚀 Milestone 2 — Strongly recommended (post-M1, ~2 days)

Goal: raise the floor from "works" to "professional." Don't start until M1 is fully green.

| # | Slice | Why |
|---|---|---|
| M2.1 | Typed service client (main) against sidecar OpenAPI | FastAPI-ready, interview winner |
| M2.2 | IPC timeouts + AbortSignal cancellation end-to-end | IPC maturity signal |
| M2.3 | Dirty-layer + viewport-aware Canvas rendering | Performance story + numbers |
| M2.4 | Dev Metrics full version (long tasks, CPU, RSS, agent trace) | Demo asset |
| M2.5 | SQLite migration runner + read-only fallback | JD SQL depth |
| M2.6 | electron-updater wiring + signed-manifest strategy doc | JD "packaging full flow" |
| M2.7 | Agent Loop M2: `maxSteps=3+`, refined-query re-retrieval, streaming agentTrace to UI | JD AI Agent line |
| M2.8 | Playwright-Electron smoke E2E in CI | Test discipline |
| M2.9 | ESLint boundaries + Prettier + Husky + commitlint + lint-staged | JD engineering standards |
| M2.10 | ADRs (5+): Node-not-FastAPI, WebCodecs-adapter, SQLite+JSON, Command-Pattern, pnpm-workspaces, MQ/Redis-not-needed | Decision visibility |
| M2.11 | Demo video (screen recording + subtitles) + 1 blog post | JD bonus (community/creation) |

**M2 exit gate**:
- ✅ E2E test passes in CI
- ✅ Demo video published
- ✅ At least one blog post drafted
- ✅ All ADRs written
- ✅ Dev Metrics shows real numbers in recorded demo

---

### 🌟 Milestone 3 — Stretch

Pick independently from this pool after M1 + M2 are solid.

- **Editor depth**: Ripple/Slip/Slide, marker system, multi-select move, J/K/L playback, cursor-anchored zoom
- **Preview depth**: WebCodecs multi-track compositing, proxy media, waveform render, two-pass filmstrip
- **Storage depth**: auto-save debounce, checkpoint ring buffer, SHA-256 asset dedup, external-modification detection
- **Security depth**: macOS notarization, Windows signtool, crash reporter, ASAR integrity verify
- **AI depth**: streaming suggestions, `OllamaProvider`, prompt versioning UI, full multi-step agent trace visualization, result caching
- **Backend depth**: pino structured logging, perf marks dashboard, diagnostics export zip, telemetry pipeline
- **Audio path**: transcript ingestion, subtitle import, keyword extraction
- **Testing depth**: visual regression snapshots, type-level tests, performance budget gates
- **Docs depth**: terminology glossary, module responsibility matrix, data-flow diagrams

---

## 27. Deliverables

- Runnable desktop app (`dmg` + `exe`)
- Open-source GitHub repo
- Project bundle format + sample projects in `fixtures/`
- `analysis.json` and `edit-plan.json` examples
- `docs/api/analysis-service.openapi.json` — committed service contract artifact
- README with hero GIF + architecture diagram + 5-minute demo script
- `docs/architecture/` mermaid diagrams
- `docs/adr/` decision records
- `docs/DEMO-SCRIPT.md` — step-by-step demo narration
- 1–2 minute demo video
- 1–2 technical blog posts

---

## 28. README Guidance

Order:
1. One-paragraph what-is + hero GIF
2. 5-minute demo script (link to video)
3. Architecture diagram + walkthrough
4. **Real numbers, with methodology**: state how each number was measured
   - FPS: measured on timeline with K clips × M tracks during a sustained drag operation, averaged over 10 seconds
   - IPC P50/P95: measured over 1000 `timeline:dispatch` round-trips
   - Analysis duration: fixture video (length, resolution) → seconds
   - Plan generation duration: MockProvider vs ClaudeProvider, median of 10 runs
5. Why Node sidecar, not FastAPI
6. Why Canvas timeline + Command Pattern
7. Why SQLite + JSON
8. Why preload is bridge-only
9. Why AI suggestions go to a draft layer
10. Quickstart (install, dev, build)
11. Project structure
12. Roadmap (M1 → M2 → M3)
13. License

A script `scripts/bench.ts` produces these numbers reproducibly and is committed. Numbers without methodology are prose; numbers with methodology are engineering.

---

## 29. Interview Arsenal

This section exists because the project only pays off at the interview. Everything that makes the interview easier is in scope.

### 29.1 Resume bullet points (ready to paste)

> Once M1 completes, run the benchmark harness (§28) and replace `<N FPS>`, `<K clips>`, `<X ms>` with measured values. Numbers with methodology are stronger than prose.

```
CoEdit Desktop — AI-assisted collaborative video rough-cut editor
Role: Solo designer + engineer, 2-day M1 vertical slice, 3–4 days total polish
Tech: Electron, React + TS, Node (Fastify sidecar), SQLite, Canvas, zod, AI agent + RAG

• Designed a desktop editor with clean process boundaries
  (Renderer / Preload / Main / Node sidecar), ESLint-enforced at lint time;
  all IPC zod-validated with timeouts and AbortSignal-based cancellation.

• Built a Canvas-rendered multi-track timeline using Command Pattern for
  reversible edits (apply/invert round-trip verified via property tests),
  measured at N FPS with K clips via an in-product Dev Metrics overlay.

• Shipped a pluggable LLM layer with a typed agent-loop interface
  (plan → tool_call → tool_result → respond) and a BM25-style segment
  retriever, forming a keyword-level RAG that swaps cleanly to embeddings.

• Engineered a decoupled Node analysis service (Fastify + OpenAPI + WebSocket
  progress) supervised by main — interface-compatible with a future FastAPI
  replacement without touching the rest of the system.

• Shipped signed-capable dmg/exe via electron-builder with electron-updater
  wired and documented; CSP + sandbox + contextIsolation + Electron fuses
  enabled; SQLite (better-sqlite3, WAL) for task persistence across restart.
```

### 29.2 Five-minute demo script (spoken)

> **[0:00–0:30] Intro + project creation**
> "CoEdit Desktop — an AI-assisted rough-cut editor demonstrating senior-level Electron + React + Node architecture. Watch the Task Panel on the right — each step is a persisted task that survives restart. Import hits the sidecar; you can see WebSocket progress events."

> **[0:30–1:30] Timeline + Command Pattern**
> "The timeline is Canvas-rendered, not DOM. Every edit is a Command with an inverse, so undo/redo is essentially free. I'll move this clip, undo, redo. Dev Metrics overlay shows the timeline redrawing at 60 FPS with IPC round-trips under 10ms."

> **[1:30–3:00] AI with agent trace visible**
> "Now the AI part. Goal: '20-second rough cut, punchy pacing.' This hits an agent loop through a pluggable LLM provider. The agent queries a keyword retriever over the analysis segments, assembles a prompt, generates a JSON plan validated against a zod schema with one self-correction retry. Suggestions appear on the draft track — highlighted differently from committed clips because AI can never touch committed state."

> **[3:00–4:00] Reversibility + persistence**
> "I accept this suggestion — it moves from draft to committed via a Command. I can still undo. Save. Close. Reopen — everything restores: timeline, tasks (running tasks became 'interrupted' — visible in Task Panel)."

> **[4:00–5:00] Architecture recap**
> "Under the hood: Node sidecar running Fastify with OpenAPI docs, typed IPC with zod validation and timeouts, SQLite for task persistence, signed-capable electron-builder config. The sidecar boundary is interface-equivalent to a FastAPI service — migrating to Python would not change the main process. That's CoEdit."

### 29.3 FAQ — likely interview questions with answers

**Q: Why not `<video>` for everything?**
A: `<video>` doesn't support frame-accurate seek or multi-track compositing. M1 uses it because single-track preview is fine for the demo. The `player-adapter` interface lets a WebCodecs implementation drop in for multi-track — the M3 path. WebCodecs gives hardware-accelerated `VideoDecoder` → `VideoFrame` → `OffscreenCanvas`, frame-accurate.

**Q: Why Node instead of Python/FastAPI?**
A: Three reasons. First, 2-day delivery demands familiar toolchain. Second, ffmpeg bindings are more mature in Node. Third — the important one — I built the sidecar as a separate OS process with an OpenAPI contract. Main consumes it via a typed client. Swapping to FastAPI + Pydantic changes only the sidecar; rest of the system is untouched. The architectural story is identical.

**Q: This looks over-engineered for a 2-day M1 / 3–4 day total MVP.**
A: Every non-trivial piece maps to a JD line (see §2). I cut hard: no Redux, no UI library, no ORM, no Turbo, no ffmpeg.wasm, no real auto-update server, no full ASR. What's left is the minimum that demonstrates senior-level choices.

**Q: Is the AI part real? Isn't this just `fetch(claude) → JSON.parse()`?**
A: M1 runs a real mini-agent loop whose visible trace is `plan → tool_call(retriever) → tool_result → respond`. You can see that ordered trace live in the Dev Metrics overlay. The `AgentStep` type is the full agent shape — `plan | tool_call | tool_result | respond | error` — and the loop supports arbitrary `maxSteps`. M2 raises the ceiling so the agent re-queries with a refined query. M3 streams steps to UI. The retriever interface swaps keyword scoring for embeddings without touching the agent — that's RAG.

**Q: How do you handle the demo if the LLM API fails live?**
A: `COEDIT_LLM_PROVIDER=mock` env var falls back to deterministic MockProvider. It produces valid EditPlans from the analysis alone using a motion-score heuristic. I can switch mid-demo — it's documented in `DEMO-SCRIPT.md`.

**Q: How do you know performance is OK?**
A: Dev Metrics overlay shows real numbers in the demo — FPS, IPC P95, task durations. I measured FPS N with K clips; IPC P95 was X ms. README includes benchmark methodology.

**Q: Undo/redo on a timeline editor is hard. How did you do it?**
A: Command Pattern. Every edit is a typed `TimelineCommand` with `apply(state, cmd)` and `invert(state, cmd) → TimelineCommand`. Engine maintains `history` and `future` stacks of `CommandSnapshot`. Undo pops history, applies inverse, pushes onto future. Reversibility is property-tested: `apply(invert(apply(x))) === apply(x)` for every command.

**Q: How would you scale beyond single-machine?**
A: The Task Manager interface is queue-shaped. Replacing the in-memory implementation with BullMQ + Redis would let the sidecar run on separate machines. The Analysis Service already exposes OpenAPI over HTTP — it can become a remote service without changing main. This is ADR-006 territory.

**Q: Why should I trust AI-assisted work?**
A: It's AI-assisted, not AI-generated. I wrote `CLAUDE.md` as a spec-driven SOP — architecture rules, dependency allowlist, file size caps, per-slice validation commands, common-pitfalls list. Every slice has a validation gate. Read `docs/PROGRESS.md` for the commit-by-commit timeline and `docs/adr/` for decisions. The methodology is itself a deliverable — I'll write it up as a blog post.

### 29.4 Counter-attack prep (awkward questions)

- *"Not enough AI depth."* → Show agent trace in Dev Metrics; describe `AgentStep` type; describe how retriever → embedding swap lands RAG; mention `OllamaProvider` stub for on-device inference.
- *"Canvas rendering is old news."* → Agree. Show `player-adapter` interface and explain why multi-track preview requires WebCodecs + OffscreenCanvas, with WebGL/WebGPU effect-chain path in mind.
- *"3–4 days with AI — anyone could do this."* → Walk through the ADRs. Show three non-obvious decisions and trade-offs. Show a failing test that caught a real bug. The judgment is the signal.
- *"Why no real auto-update server?"* → Interface-complete (electron-updater wired), feed config documented. It's a DevOps step, not engineering. Deploying is configuration.
- *"Why doesn't this do what CapCut does?"* → CapCut is a consumer product with 500+ engineers and years of UX. CoEdit is a reference architecture for AI-native desktop editors — different goal. §3.5 covers positioning.
- *"Isn't the Canvas timeline here too simple?"* → M1 is full-redraw on state change, deliberately; I wanted the correctness story tight before optimization. M2 adds viewport-aware dirty-layer rendering with measured before/after FPS in the README. Optimization with a baseline is a stronger signal than premature optimization.

### 29.5 Opening statement (the 30-second walk-in)

> "I've spent the last several years as a frontend engineer specializing in Canvas rendering engines — most recently on a shipping product's video timeline at Tencent. Given the JD, I built CoEdit: a 2-day M1 vertical slice and a 3–4 day polished desktop editor MVP that exercises the exact surface your team works on — Electron with clean process boundaries, React + TS renderer, a decoupled Node backend with OpenAPI, a Canvas-rendered multi-track timeline with Command-Pattern reversibility, and a pluggable AI layer with a real 2-step agent loop. Everything is open source with ADRs, a Dev Metrics overlay showing live performance numbers, and a methodology doc on how I used spec-driven AI-assisted development to ship it this fast. I'd love to walk you through it and then discuss how your team handles the hard parts."

This opener does three things: establishes Canvas-engine credibility upfront, frames the project as *designed for this role* (not a generic portfolio piece), and pivots to a conversation about *their* architecture — which is what senior interviews should be.


### 29.6 M1 UI labels and panel contract

Use these exact panel names in the shipped demo unless there is a strong reason to change them:

| Area | Required text |
|---|---|
| Window title | `CoEdit` |
| Primary AI CTA | `Generate Rough Cut` |
| Suggestion actions | `Accept` · `Reject` · `Commit All` |
| Status badge | `Ready` · `Analyzing` · `Planning` · `Saved` |
| Dev Metrics toggle | `⌘⇧D` |
| Fallback note | `Provider: Mock` when `COEDIT_LLM_PROVIDER=mock` |

This seems small, but it matters: reviewers and coding agents stop wasting cycles on naming, and the demo script matches the UI 1:1.

### 29.7 `docs/DEMO-SCRIPT.md` template (commit this shape)

```markdown
# CoEdit Demo Script

## Goal
Show a deterministic 2-minute walkthrough of the M1 vertical slice.

## Preconditions
- Fixture video: `fixtures/videos/demo-broll.mp4`
- Env: `COEDIT_LLM_PROVIDER=mock`
- Clean project folder available
- Dev Metrics shortcut verified: `⌘⇧D`

## Script
1. Open app. Confirm empty-state text: `Import a local video to begin`.
2. Create a project named `Demo`.
3. Import fixture video.
4. Start analysis and narrate sidecar boundary + Task Panel progress.
5. Open Dev Metrics and point at FPS + IPC + sidecar health.
6. Enter goal: `Give me a 20-second rough cut, prefer stronger pacing.`
7. Click `Generate Rough Cut`.
8. Narrate the visible agent trace: `plan → tool_call → tool_result → respond`.
9. Accept one suggestion, reject one, then `Commit All`.
10. Save, close, reopen, and verify state restoration.

## Backup path
If real provider fails, set `COEDIT_LLM_PROVIDER=mock` and rerun from step 6.

## Talking points
- Canvas timeline
- Command-pattern undo/redo
- Node sidecar + OpenAPI artifact
- Deterministic demo fallback
```

---

## 30. Development Methodology (Meta Deliverable)

This section is itself a deliverable. CoEdit is developed with Claude Code (and optionally Codex CLI) driven by `CLAUDE.md` / `AGENTS.md` as an explicit SOP:

- **Single source of truth**: `docs/product-design.md` is authoritative; agent files reference it
- **Dependency policy**: explicit allowlist + denylist; agents may not install anything off-list without permission
- **Slices with verification**: every M1 task has a validation command; progress marked complete only on pass
- **PROGRESS.md protocol**: session-persistent memory surviving agent restarts; allows switching between Claude Code and Codex mid-project
- **Destructive-change guardrails**: changing IPC contracts requires updating all call sites + typecheck in the same commit
- **Common pitfalls list**: concrete reverse-patterns so agents don't repeat known mistakes
- **Meta-signal**: this is intentionally an AI project built with spec-driven AI assistance, so the repo itself demonstrates how to manage agentic coding instead of hand-waving about it

This methodology is the answer to *"how did you ship this so quickly"* and a signal of engineering maturity in its own right. It becomes a blog post in M2: *"Spec-driven AI-assisted development: how I shipped a production-shaped Electron app in 4 days with Claude Code."*

---

## 31. Acceptance Criteria

### Product
- Create / import / analyze / generate plan / accept-reject-commit / undo-redo / save / reopen
- All persisted files include `schemaVersion`
- `dmg` / `exe` launches on a clean path
- Dev Metrics shows real numbers

### Architecture
- Renderer has no `fs` / `child_process` / `require`
- Preload exposes only the allowlisted surface
- All IPC zod-validated (M1) · with timeouts + cancel (M2)
- Analysis Service runs out-of-process with OpenAPI docs + WebSocket progress
- Timeline edits go through Command Bus
- Timeline is Canvas-rendered; preview-resolver + player-adapter are distinct modules
- SQLite holds task + project index; project bundle holds content

### JD alignment
- **Responsibilities**: Electron + React + Node full-stack ✅ · IPC + typed contracts ✅ · independent backend service ✅ · packaging + update path ✅
- **Qualifications**: React/TS at component + state + engine levels ✅ · Electron prod patterns (security, fuses, updater) ✅ · Node service + SQL ✅ · API design + validation ✅
- **Bonus**: ffmpeg + WebCodecs adapter ✅ · Agent Loop + RAG retriever ✅ · open source + blog ✅

---

## 32. Risks and Trade-offs

| Risk | Mitigation |
|---|---|
| M1 scope creep | Time-boxed slices; optimization (viewport-aware, dirty-layer, auto-restart, migration runner) all in M2 |
| Canvas timeline rabbit-hole | M1 uses full-frame redraw; M2 optimizes — both are explicit |
| LLM non-determinism in demo | MockProvider required in M1; `COEDIT_LLM_PROVIDER=mock` fallback documented |
| WebCodecs eating time | M1 ships only the interface stub; M3 implementation |
| Looks over-engineered | §2 JD mapping table shows every piece earns its place |

**Core trade-off**: architecture credibility over AI magic. Every contested choice falls on clear boundaries, typed contracts, and reversibility.

---

## 33. Final Recommendation

Build CoEdit as a **desktop architecture MVP for Human-AI collaborative rough-cut editing** — the shape that best amplifies 9 years of frontend + Canvas engine depth while matching every line of the JD. Ship M1 first, then M2. M3 is for the victory lap. Publish the repo, publish the demo video, publish the methodology blog post — the interview will feel different when the reviewer has already seen the work.
