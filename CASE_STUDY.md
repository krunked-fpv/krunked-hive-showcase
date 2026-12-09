# Harnessing the Harness: Building a Self-Hosted Multi-Model Agentic Operating System

Most discussions about AI engineering still treat frontier models like smarter autocomplete inside a single chat box—or, at the other extreme, like fully autonomous swarms you fire off and pray don't burn $80 in tokens arguing in a loop.

Both break down fast on real production codebases.

Single-agent chats hit a hard context and stamina ceiling. Naive multi-agent swarms collapse into "too many cooks": merge conflicts, context rot from dumping raw transcripts across agents, noisy log walls, orphaned background processes, and operator burnout.

To solve both failures at once, I architected and built **Krunked Hive**—a self-hosted, local-first multi-model agentic operating system that unifies **Gemini, Claude, and Codex** under one local orchestration bus, fail-closed verification gates, a zero-daemon local toolbelt, and a 120Hz WebGL2 spatial telemetry interface.

More importantly, Krunked Hive is **recursively self-hosted**: after its initial bootstrap, the system was designed, refactored, audited, and verified *from inside itself*.

---

## 1. Core Architecture: Asymmetric Sovereignty Over a Unified Local Bus

Relying on a single vendor forces bad trade-offs: either you burn scarce, metered reasoning quota on brute-force codebase reads and browser QA, or you sacrifice architectural restraint and visual craft to save tokens.

Krunked Hive treats rival frontier engines as a **specialist bay** unified behind a single local runtime and auth boundary (*brains, not bodies*):

- **Wire Protocols:** Native **ACP (Agent Client Protocol)** bridges for Gemini and Claude paired with Codex's stdio **JSON-RPC (`codex app-server`)** protocol—avoiding network-daemon sprawl while keeping tool calls, approvals, usage metadata, and streaming lifecycles normalized across providers.
- **Asymmetric Routing Strategy:**
  - **High-Throughput Scaffolding & QA (~75%):** Repo-wide exploration, typed contract scaffolding, data models, and automated Playwright + Chrome DevTools performance sweeps.
  - **Surgical Craft & Refactoring (~18%):** Architectural restraint, micro-interaction polish, shader/visual craft, and delicate state-machine edits.
  - **Adversarial Verification (~7%):** Bounded protocol debugging and independent read-only pre-merge **Sniper Audits** that explicitly hunt for regressions, security flaws, and dead code written by other models.
- **The Four-Seat Studio Principle:** Rather than automating the human out of the loop, the harness automates *mechanical verification* while preserving high-leverage architectural taste, diff review, and merge authority for the operator.

---

## 2. The Kitchen Expediter Pattern: Solving "Too Many Cooks"

Multi-agent setups fail when models share mutable workspaces and unstructured chat histories. Krunked Hive enforces strict isolation boundaries modeled after a restaurant kitchen expediter:

1. **Isolated Git Worktrees & Untouchable Live Runtime:** Every coding agent operates inside an ephemeral git worktree branch with a strict 4-session global concurrency cap. The live running runtime is never mutated mid-flight; merges happen exclusively via dry-run rebase-checked, fast-forward-only landings through a dedicated review surface (**The Harbor**).
2. **Frozen Contracts Between Passes:** High-throughput scaffolding passes establish frozen TypeScript interfaces, data models, and bounded CSS tokens first. Downstream craft passes drop directly into scoped files without spelunking the whole repository.
3. **Anti-Context-Rot Handoffs:** Cross-provider pipelines never dump sprawling multi-turn transcripts from Model A into Model B. Instead, the orchestrator passes compact structured handoff artifacts (changed file list, diff summary, contract paths, and structured audit findings).
4. **Strict Module Quarantine:** Automated static import-closure tests prevent provider-specific subsystems from cross-importing, keeping shared primitives clean and flat.

### Five Production Agentic Patterns Implemented
- **Prompt Chaining (Declarative Pipelines):** Built-in recipes (*Feature Shipper*, *Liquid Glass Tag-Team*, *Bug Exterminator*) chain providers sequentially (`Scaffold → Read-Only Sniper Audit → Fix Findings → Gate-Watch`).
- **Role-Based Routing:** Maps specialist roles (*Scout*, *UI Craft*, *Sniper Audit*, *Visual QA*) with `Prefer` (graceful fallback) vs. `Always` (strict engine lock) policies.
- **Worktree Parallelization:** Disjoint feature lanes execute concurrently across separate git worktrees guarded by overlap radar and clean post-land teardown.
- **Orchestrator-Workers:** Combines native in-engine subagents with cross-provider `/delegate` task dispatch returning bounded results to the parent session.
- **Fail-Closed Evaluator-Optimizer (Gate-Watch):** Runs a deterministic release gate (`tsc --noEmit`, `vite build`, CSS contract guards, import-boundary audits, and **3,050+ unit/integration tests**). On failure, a structured parser slices *only* the exact failing trace and diff to a repair worker—enforcing a hard max-retry cap and an **identical-error hash circuit breaker** that halts immediately if attempt *N* reproduces attempt *N−1*.

---

## 3. Context-Window Discipline & Zero-Daemon Local Toolbelt

Raw context bloat silently destroys both accuracy and unit economics. Instead of wiring dozens of always-on MCP servers that dump thousands of schema tokens into every prompt turn, Krunked Hive pairs consumer model tiers with a lean, **on-demand local machine toolbelt**:

- **97.8% Prompt-Cache Hit Rate:** Disciplined prefix stability, structured handoffs, and isolated worktree scoping keep multi-turn cache reuse above 97% across active engineering sessions.
- **Scoped Serena LSP MCP (Symbol Intelligence):** Registered strictly for symbol-level code navigation and editing (with 16 overlapping shell/file tools explicitly excluded to keep tool schemas minimal), slashing whole-file read burn by 50–70%.
- **Context7 CLI (`ctx7`):** Version-exact third-party library documentation invoked on demand via shell CLI—delivering grounded API signatures with **zero always-on MCP schema overhead**.
- **Isolated Browser QA (Playwright + Chrome DevTools MCP):** Strictly segregated to high-throughput QA passes on ephemeral throwaway ports, capturing real CDP traces, DOM mutation checks, and frame-drop audits without polluting metered coding agents' tool lists.
- **Deterministic Windows Process-Tree Hygiene:** Solved a subtle Windows teardown race where killing a parent CLI before walking its process tree orphaned stdio LSP/MCP children in RAM. Enforced child-first `taskkill /T /F` tree teardown verified by automated regression tests.
- **Zero-Cost Offline Local Voice:** Wired a local loopback bridge running **Kokoro-82M TTS** (~513 ms warm, ~3.7× faster than real-time on CPU) and **Moonshine STT** (~210 ms warm, ~8.3× faster than real-time on CPU) behind dual native and OpenAI-compatible endpoints.

---

## 4. Spatial Telemetry & Calm-First Ergonomics (Why 98,000 Voxels Matter)

When you run three rival AI engines across parallel worktrees, traditional scrolling terminal panes become an unreadable anxiety wall. You don't need more raw log lines—you need **instant situational awareness**.

Krunked Hive replaces passive log sprawl with a flattened **Liquid Glass** interface backed by real-time spatial telemetry:

- **The Universe & Velvet Warp-Dive:** Inactive chats rest as quiet deep-field fallback stars while active sessions across Gemini, Claude, and Codex blaze as foreground neutron stars whose heat and brightness ramp dynamically with work phase (`1/6 → 6/6`), linked by directional plasma arcs whenever cross-provider pipelines pass a baton. Clicking any star triggers a ~480 ms Velvet Warp-Dive straight into that session's workspace.
- **Three 3D Floating Pocket Archipelagos (~96k–99k Micro-Voxels at ~2.0 ms/frame):** Built a custom lazy-loaded WebGL2 / Three.js instanced voxel engine (`InstancedMesh` batching under 98 draw calls, `2048×2048` soft shadows, procedural PMREM reflections, HDR bloom, and deterministic **4-lever `PocketSeed`** geometry so every chat session inhabits a subtly unique island). Each workspace features an `Overlook | Cutaway` interior view and Chase camera where live crews react to real tool calls, edits, and tests—running at **~2.0 ms/frame** on a consumer desktop GPU.
- **120Hz Zero-Jitter Streaming & Unified Token Contract:** Eliminated subpixel streaming bounce down to `0.0 px` relative drift across 160+ animation frames at 1.0× and 1.25× DPR, enforced a strict CSS token contract (`0` raw `#hex` colors, `0` unbounded `z-index`), kept SSE budgets tight (`≤ 2` desktop / `≤ 1` mobile / `0` WebSockets), and replaced noisy alerts with a single calm **`Needs You`** digest paired with virtualized **`@pierre/diffs`** review.

---

## 5. By the Numbers

| Dimension | Measured System Spec |
| :--- | :--- |
| **Unified Engines** | 3 frontier providers (`Gemini`, `Claude`, `Codex`) over ACP + stdio JSON-RPC |
| **Verification Gate** | **3,050+** automated frontend, backend, audit, and boundary tests (`run-gate.mjs`) |
| **Prompt-Cache Efficiency** | **97.8%** prompt-cache hit rate across multi-turn repository workflows |
| **WebGL2 Spatial Telemetry** | **96,012 – 98,524** micro-voxels per world · **74–97** draw batches · **~2.0 ms/frame** |
| **Streaming Stability** | **0.0 px** footer/anchor drift across 160+ rAF frames (`1.0×` & `1.25×` DPR) |
| **Local Offline Voice** | **513 ms** TTS (Kokoro-82M) · **210 ms** STT (Moonshine) · `$0` cloud cost |
| **Safety Posture** | Read-only default audits, isolated git worktrees, zero silent merges to `main` |

---

## 6. Why Build It This Way?

This project started with a simple north star—building something worthy of my daughter, Vi: proof that in a world flooded with AI, humans with taste, systems discipline, and clear boundaries don't become passive consumers. They hold the wheel and build whole worlds.

*Want to talk agentic harnesses, multi-model orchestration, or AI infrastructure engineering? Connect on [LinkedIn](https://www.linkedin.com/in/alexgoresch/) or GitHub (`github.com/krunked-fpv`).*
