# CLAUDE.md — CoEdit Desktop Build Instructions for Claude Code

## 0. Mission

You are building **CoEdit Desktop**, an architecture-first MVP for a desktop AI-assisted collaborative rough-cut editor.

Your job is to ship a **credible desktop editor architecture**, not a flashy AI toy.
When trade-offs appear, prefer in this order:

1. desktop architecture credibility
2. timeline/editor abstraction quality
3. IPC/task design clarity
4. human-in-the-loop AI collaboration
5. feature breadth

---

## 1. Source of Truth

Primary spec: `docs/product-design.md`

Rules:
- If this file conflicts with any other instruction file, `docs/product-design.md` wins.
- Do not silently invent requirements that are not in the product design.
- Do not simplify away architectural boundaries for convenience.

JD priority order:
1. Responsibilities
2. Qualifications
3. Bonus Points

---

## 2. First-Time Bootstrap (empty or near-empty repo)

If the repository only contains docs or is nearly empty, do this **before** starting M1 work.

### 2.1 Workspace
```bash
git init
pnpm init
```

Create `pnpm-workspace.yaml`:
```yaml
packages:
  - 'apps/*'
  - 'packages/*'
```

### 2.2 Packages
Create:
- `apps/desktop`
- `apps/analysis-service`
- `packages/shared`
- `packages/llm-provider`

### 2.3 Root config
Create:
- `tsconfig.base.json`
- `.gitignore`
- `.env.example`
- `.editorconfig`
- `.nvmrc`
- `README.md`

Minimum `.env.example`:
```bash
ANTHROPIC_API_KEY=
OPENAI_API_KEY=
COEDIT_LLM_PROVIDER=mock
```

### 2.4 Docs skeleton
Create:
- `docs/api/.gitkeep`
- `docs/PROGRESS.md`
- `docs/architecture/.gitkeep`
- `docs/adr/.gitkeep`
- `docs/DEMO-SCRIPT.md`
- `docs/DEPS.md`
- `fixtures/.gitkeep`
- `scripts/.gitkeep`

### 2.5 Initial `docs/PROGRESS.md`
```markdown
# Progress Log

**Current milestone**: M1
**Started**: <today>

## M1 — Must-do
- [ ] M1.1 Monorepo + Electron skeleton
- [ ] M1.2 Shared contracts
- [ ] M1.3 Canvas timeline + Command Pattern
- [ ] M1.4 Node Analysis Service
- [ ] M1.5 Service Supervisor (minimal) + SQLite (minimal)
- [ ] M1.6 LLM Provider + Agent Loop (real)
- [ ] M1.7 End-to-end flow + Dev Metrics (basic)
- [ ] M1.8 Packaging baseline
- [ ] M1.9 Core tests + architecture diagrams
- [ ] M1.10 Meta docs
```

### 2.6 First commit
```bash
git add -A
git commit -m "chore: initial scaffold per product-design.md"
```

Then proceed to M1.1.

---

## 3. Session Startup Checklist

At the start of every new session:

1. `cat docs/PROGRESS.md`
2. `git log --oneline -20`
3. `git status`
4. read `CLAUDE.md`
5. identify the next unfinished slice
6. state the slice, validation command, and plan
7. then write code

If the tree is dirty, a test is already failing, or required files are missing, fix that first.

---

## 4. Progress Protocol

`docs/PROGRESS.md` is the handoff memory across sessions and agents (Claude Code / Codex).

Rules:
- Never mark a slice complete unless its validation command passed.
- Include the date.
- If blocked, write what is blocking and how to unblock it.
- If switching between agents, leave a short handoff note.

Format:
```markdown
- [x] M1.2 Shared contracts — validated `pnpm -F @coedit/shared test` (2026-04-17)
- [ ] M1.3 Canvas timeline + Command Pattern — engine done, canvas pending
```

---

## 5. Execution Discipline

### 5.1 Before touching code
Always state:
- current slice
- validation command
- short implementation plan

### 5.2 After finishing a slice
Report in this exact format:
```text
✅ M1.X <slice name> complete.
  Validation: <command>
  Commits: <sha>
  Next: M1.Y <slice name>
```

### 5.3 When blocked
Report in this exact format:
```text
⚠️ Blocked at M1.X.
  Reason: <one sentence>
  Options: <A> / <B>
  Recommendation: <A or B> because <reason>
```

### 5.4 Commit style
Use Conventional Commits:
- `feat:`
- `fix:`
- `refactor:`
- `docs:`
- `test:`
- `chore:`
- `build:`
- `ci:`

Rules:
- One slice = one focused branch = one squashed merge to `main`
- Branch naming examples: `m1/monorepo-skeleton`, `m1/shared-contracts`, `m1/canvas-timeline`, `m2/ipc-timeout`
- Never commit directly to `main` except the initial bootstrap scaffold
- Every commit message must reference the slice, e.g. `feat(shell): electron skeleton (M1.1)`
- Before marking a slice complete: run the validation command, update `docs/PROGRESS.md`, and commit only files relevant to that slice
- If a slice is unfinished, `wip:` commits are allowed only on the feature branch and must never be merged to `main`

---

## 6. Architecture Invariants

### Renderer owns
- Timeline UI
- Preview UI
- AI Panel
- Task Panel
- Project Panel
- Dev Metrics
- Zustand store
- timeline engine modules under `renderer/engine/`

### Renderer must NOT
- import `fs`
- import `child_process`
- import `path`
- call `window.require`
- own file I/O
- spawn processes
- call external network APIs directly

### Preload owns
- allowlisted `contextBridge` surface only

### Preload must NOT
- contain business logic
- perform file I/O
- spawn processes

### Main owns
- IPC router
- command bus
- project manager
- task manager
- storage manager
- service supervisor
- window lifecycle

### Sidecar owns
- ffmpeg / ffprobe work
- shot detection
- motion scoring
- optional OCR / ASR adapters
- `analysis.json` writes
- progress reporting

### Non-negotiable boundaries
- Timeline is Canvas-rendered, not DOM clips.
- Timeline engine is pure state logic.
- Preview resolver is a separate pure module.
- Player adapter is a separate module.
- AI suggestions go to draft tracks first.
- All IPC contracts live in `packages/shared/ipc/`.

---

## 7. IPC Rules

Only three categories:
1. commands
2. events
3. large-output path passing

### Command rules
- Validate every payload with zod on both sides.
- Keep channel names centralized.
- Use timeout-wrapped request/response.
- M2 adds AbortSignal cancellation end-to-end.

### Event rules
- Push task progress and state changes as typed events.
- Do not poll if an event stream already exists.

### Large payload rules
Do not send large analysis payloads repeatedly over IPC.
Write to disk and pass:
```ts
{ taskId: string; outputPath: string; summary: Record<string, unknown> }
```

---

## 8. AI Rules

### 8.1 Providers
Required:
- `MockProvider`
- `ClaudeProvider` wiring
- `LLMProvider` interface

Never hardcode API keys.

### 8.2 Prompt files
Keep prompt templates in:
- `packages/llm-provider/prompts/edit-plan@v1.md`
- `packages/llm-provider/prompts/segment-query@v1.md`

### 8.3 M1 agent shape
M1 is not allowed to be a one-shot fake agent.

Required visible trace:
```text
plan → tool_call(retriever.query) → tool_result → respond
```

Interpretation:
- `maxSteps=2` at the loop level
- but the recorded `agentTrace` must show planning, tool usage, tool result, and response

### 8.4 M1 retriever
Use `KeywordRetriever` or BM25-lite scoring over:
- transcript
- keywords
- ocr

### 8.5 Demo fallback
`COEDIT_LLM_PROVIDER=mock` must work end-to-end.
The live demo must never depend on a real API being available.

---

## 9. Dependency Policy

### Allowed without asking

Core:
- `electron`
- `electron-builder`
- `electron-updater`
- `@electron/fuses`
- `@electron/rebuild`
- `vite`
- `vite-plugin-electron`
- `vite-plugin-electron-renderer`
- `react`
- `react-dom`
- `typescript`
- `zustand`
- `zod`

Backend:
- `fastify`
- `@fastify/swagger`
- `@fastify/swagger-ui`
- `@fastify/websocket`
- `fastify-type-provider-zod`
- `better-sqlite3`
- `pino`
- `pino-pretty`

Media:
- `ffmpeg-static`
- `ffprobe-static`
- `fluent-ffmpeg`

LLM:
- `@anthropic-ai/sdk`
- `openai`

Testing / DX:
- `vitest`
- `@vitest/ui`
- `@testing-library/react`
- `happy-dom`
- `@playwright/test`
- `fast-check`
- `eslint`
- `@typescript-eslint/*`
- `eslint-plugin-boundaries`
- `eslint-plugin-react`
- `eslint-plugin-react-hooks`
- `prettier`
- `husky`
- `lint-staged`
- `@commitlint/cli`
- `@commitlint/config-conventional`
- `concurrently`
- `cross-env`
- `tsx`
- `@types/*`

### Forbidden

State:
- `redux`
- `@reduxjs/toolkit`
- `mobx`
- `recoil`
- `jotai`

UI kits:
- `antd`
- `@mui/material`
- `@chakra-ui/react`
- `react-bootstrap`

Routing:
- `react-router`

Storage wrappers:
- `electron-store`
- `conf`
- `lowdb`

IPC abstraction helpers:
- `electron-ipc-*`

ORMs:
- `prisma`
- `typeorm`
- `sequelize`
- `drizzle-orm`

Monorepo tools:
- `turbo`
- `nx`
- `lerna`

Media:
- `ffmpeg.wasm`

Styling:
- `styled-components`
- `emotion`

Renderer HTTP helper:
- `axios`
- `got`

### Ask before adding
Anything not listed above.

When asking, include:
- why it is needed
- bundle/runtime cost
- what alternatives were considered

---

## 10. Code Conventions

### Size
- Soft cap: 300 LOC per file
- Hard cap: 500 LOC without explicit reason

### Types
- `strict: true`
- derive TS types from zod schemas
- do not duplicate runtime schema and type definitions

### Naming
- modules: `kebab-case.ts`
- React components: `PascalCase.tsx`
- zod schemas: `FooSchema`
- types/interfaces: `Foo`

### React
- functional components only
- no class components
- no business logic in preload
- no accidental randomness in render

### Imports
Order:
1. external
2. workspace packages
3. relative imports

### Testing
- co-locate tests with implementation when practical
- test every command handler
- test pure engine logic
- test zod schemas
- do not hit real LLM APIs in CI

---

## 11. M1 Slices and Validation

Do not mark complete until validation passes.

### M1.1 — Monorepo + Electron skeleton
Validation:
```bash
pnpm dev
```
Must open a window showing `CoEdit` and verify the preload bridge.

### M1.2 — Shared contracts
Validation:
```bash
pnpm -F @coedit/shared test
```

### M1.3 — Canvas timeline + Command Pattern
Requirements:
- pure timeline engine
- undo / redo
- Canvas renderer
- command bus
- draft + committed tracks

Validation:
```bash
pnpm -F @coedit/desktop test timeline-engine
```
Must include `fast-check` property tests for command reversibility.

### M1.4 — Node Analysis Service
Requirements:
- Fastify
- zod
- `/healthz`
- `/analyze`
- WebSocket `/progress`
- OpenAPI docs
- committed artifact at `docs/api/analysis-service.openapi.json`
- shot detection via ffmpeg scene filter

Validation:
```bash
pnpm -F @coedit/analysis-service dev
curl localhost:<port>/healthz
```

### M1.5 — Service Supervisor + SQLite
Validation:
Reopen after killing the app mid-task and verify `interrupted` task state is visible.

### M1.6 — LLM Provider + Agent Loop
Requirements:
- `MockProvider`
- `ClaudeProvider`
- `KeywordRetriever`
- prompt file committed
- `agentTrace` persisted into `EditPlan`

Validation:
```bash
pnpm -F @coedit/llm-provider test
```
The trace must contain:
```text
plan → tool_call → tool_result → respond
```

### M1.7 — End-to-end flow + Dev Metrics
Requirements:
- create
- import
- analyze
- plan
- accept/reject
- save
- reopen

Dev Metrics minimum:
- FPS
- IPC call count
- IPC latency
- sidecar health
- last agent trace

Also commit:
- `docs/DEMO-SCRIPT.md` using the product-design template
- `scripts/bench.ts` skeleton or working harness for reproducible performance measurement

Validation:
Manual demo completes in under 2 minutes following `docs/DEMO-SCRIPT.md`.

### M1.8 — Packaging baseline
Validation:
```bash
pnpm build
```

### M1.9 — Core tests + diagrams
Validation:
```bash
pnpm test
```

### M1.10 — Meta docs
Required:
- `CLAUDE.md`
- `AGENTS.md`
- `docs/PROGRESS.md`
- `README.md`
- `docs/DEPS.md`
- `scripts/bench.ts`

Validation:
Reviewer can navigate README → product design → progress without confusion, and the README points to a committed benchmark harness.

### M1 exit gate
```bash
pnpm typecheck && pnpm lint && pnpm test && pnpm build
```

---

## 12. M2 Direction (do not pull into M1 unless trivial)

- typed service client from OpenAPI
- IPC timeout + cancellation
- dirty-layer + viewport-aware Canvas rendering
- full Dev Metrics
- migration runner
- electron-updater wiring
- agent loop `maxSteps=3+`
- Playwright E2E
- lint + boundaries + hooks + commit tooling
- ADR set
- demo video + blog post

M1 first. Always.

---

## 13. Common Pitfalls

### Wrong: DOM timeline
```tsx
<div>{clips.map(...)}</div>
```

### Right: Canvas timeline
```tsx
drawTracks(ctx, timeline, viewport)
drawClips(ctx, timeline, viewport)
drawPlayhead(ctx, timeline.playheadMs, viewport)
```

### Wrong: `fs` in renderer
```ts
import fs from 'fs'
```

### Right: bridge through preload → main
```ts
await window.coedit.project.open({ path })
```

### Wrong: mutate timeline directly
```ts
timeline.committedTracks[0].clips.push(newClip)
```

### Right: dispatch commands
```ts
commandBus.dispatch({ type: 'applySuggestion', suggestionId })
```

### Wrong: skip zod at IPC boundary
```ts
ipcMain.handle('analysis:start', async (_, input) => startAnalysis(input))
```

### Right:
```ts
ipcMain.handle('analysis:start', async (_, raw) => {
  const input = AnalysisStartInputSchema.parse(raw)
  return startAnalysis(input)
})
```

### Wrong: test with real LLM in CI
```ts
await agent.run({ provider: claude })
```

### Right:
```ts
await agent.run({ provider: mock })
```

### Wrong: ambiguous UI text invented ad hoc
Use the product-design UI labels and the committed `docs/DEMO-SCRIPT.md` template.

### Wrong: hardcoded API keys
```ts
const client = new Anthropic({ apiKey: 'sk-ant-...' })
```

### Right:
```ts
const apiKey = process.env.ANTHROPIC_API_KEY
if (!apiKey) throw new Error('ANTHROPIC_API_KEY not set')
```

### Wrong: large analysis payloads returned over IPC
```ts
return { segments: hugeArray }
```

### Right:
```ts
return { taskId, outputPath, summary: { segmentCount } }
```

### Wrong: forgetting sidecar shutdown
Do not leave the analysis service orphaned when the app quits.

### Right:
Supervisor must send `SIGTERM` on app quit and only escalate if shutdown times out.

### Wrong: persisted files without `schemaVersion`
Every persisted JSON artifact must include `schemaVersion`.

### Wrong: 600-line timeline file
Split engine, commands, canvas rendering, and hooks into separate modules before the file exceeds the size cap.

---

## 14. ADR Minimum Set

By M2, write ADRs for:
- why Node sidecar, not FastAPI, in MVP
- why HTMLVideo + WebCodecs adapter split
- why SQLite + JSON
- why no live auto-update server in MVP
- why pnpm workspaces
- why MQ / Redis are unnecessary in M1
- why Command Pattern for timeline edits

Use one ADR per file under `docs/adr/`.

---

## 15. Stop-and-Ask Conditions

Stop and ask if:
- a required dependency is off allowlist
- product-design and implementation constraints materially conflict
- an architecture invariant must be relaxed
- a slice validation target looks unrealistic
- a real provider is required but no API key exists
- the requested feature is clearly M3 while M1 is not green
- you are about to rewrite a large working subsystem without necessity
- you are about to bypass the branch discipline and commit directly to `main`

Do not stop for:
- naming decisions
- minor refactors
- writing tests
- obvious bug fixes
- allowlisted dependencies

---

## 16. Quality Bar

Good output looks like:
- a desktop production-tool prototype
- a serious editor architecture sample
- a human-AI collaboration workflow with reversible actions
- measured performance instead of claimed performance

Bad output looks like:
- a generic chat UI with video attached
- a one-click generator
- a renderer-heavy toy with no process boundaries
- auto-generated code without judgment

---

## 17. Final Rule

When in doubt, choose the smaller implementation that keeps the architecture honest.

Do not optimize away the interview signal.
Do not fake the agent story.
Do not collapse process boundaries for speed.
Do not skip validation.
