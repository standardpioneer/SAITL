# SAITL Skill Seed Specification

> **Document Purpose:** Self-contained, reconciled source specification for **SAITL (Supervising Agent In The Loop)**, structured for downstream decomposition into modular `SKILL.md` files across the three-tier SAITL skill stack.
>
> **Status Legend:**
> - `[Settled]` — Agreed architectural contract ready for immediate skill authoring.
> - `[Draft — Needs Definition]` — Core concept in active design; working definition provided for refinement before locking.
> - `[Deferred — Iterative Discovery]` — Intentionally left open for empirical iteration or future phases; downstream skills must treat as pluggable/configurable rather than hardcoding assumptions.

---

## 1. Executive Framing & Core Principles `[Settled]`

**SAITL (Supervising Agent In The Loop)** is a reusable, intent-driven template and skill system for building, testing, operating, and evolving multi-agent business workflows without collapsing under prompt bloat, state drift, or cross-agent coupling.

### Core Inversion: Test by Intent ("What", Not "How")
- Humans specify **Intent** (declarative *what* outcomes, priorities, and acceptance examples), not imperative implementation steps (*how*).
- Direct out-of-band edits to execution agents or their outputs are prohibited. All behavioral changes enter the **Outer Loop** (via **SAITL Desktop** or the **SAITL Companion App**) so updates ripple consistently across sub-agents, tests, and UI.
- SAITL continuously tests the system against **all active intents** across every iteration so new capabilities never silently regress previously satisfied intents.

### Three-Tier Skill Architecture
SAITL specifications are intentionally layered so universal mechanics stay clean and reusable:
1. **`SAITL Universal Skill`** — Core, domain- and organization-agnostic skills defining the Outer Loop, Intent Ingestion/Coaching, Sub-Agent Runtime, Companion App contract, Cycle Telemetry, Cross-Model Code Review, and Injectable RSI.
2. **`SAITL Corporate Standard Addendum`** — Organization-specific defaults layered on top of the Universal Skill (e.g., preferred UI frameworks such as Solid/Lit web components over React, starter scaffolds such as `df-bucket-locator`, naming conventions, notification providers, and formatting standards).
3. **`SAITL Specific Addendum`** — Per-use-case skills, domain heuristics, and intent entries for one concrete SAITL instance (e.g., Video-Making Pipeline, Hourly Logger).

### Operational Boundary: Always-Beta Scope `[Settled]`
- By definition, a self-modifying agentic system is **always beta**—in the worst case, a change can break execution (mitigated by automatic rollback to last known working state).
- **Never deploy SAITL for life-critical or zero-failure-tolerance systems** (e.g., banking, shopping carts/payment flows, or medical systems).

---

## 2. Canonical Glossary & Ontology

> **Maintenance Convention:** Keep the tables below concise and scannable. Whenever a term outgrows a brief table row, add a `[more details](docs/terms/<term>.md)` link to a dedicated external Markdown file rather than bloating the table.

### 2.1 Settled Terms `[Settled]`

| Term | Definition |
| :--- | :--- |
| **SAITL** | *Supervising Agent In The Loop.* Both the overall pattern and a specific supervising instance (Outer Loop) governing a single business use case. *(Note: SA-ITL is an intentional word-play on H-ITL, emphasizing that the Supervising Agent plays much of the same role as a Human, in this design.)* |
| **SAITL Standard Configuration** | The complete interworking group for a use case: one **SAITL** instance (Outer Loop), its **SAITL Sub-Agents**, its **SAITL Companion App**, and its **SAITL Managed Services**. |
| **SAITL Hello World Configuration** | A fully operational **SAITL Standard Configuration** where all machinery (Outer Loop, Inner Loop, Companion App, Managed Services, logging) runs end-to-end, but no material business intent or use-case features are engaged yet. Serves as the starting baseline for the Progressive Intent Loop. |
| **SAITL Desktop** | SAITL running inside a local frontier AI client (Claude Code, Codex, Antigravity, Copilot, etc.) directed interactively by a human admin rather than schedules/events. Ideal for initial creation, debugging, admin, and iterative trial-and-error on intent changes. |
| **SAITL CFOS** | SAITL deployed onto **Cloudflare OS** and triggered autonomously by schedules (cron) or external events/messages. Long-term primary production runtime. |
| **SAITL Portability Handoff (`Desktop ↔ CFOS`)** | The bidirectional workflow for migrating a SAITL instance from **SAITL Desktop** to **SAITL CFOS** (*Transfer & Deploy*) and pulling it back into **SAITL Desktop** when debugging or heavy intent iteration is needed. *(Concrete sync/handoff mechanics are `[Deferred]`.)* |
| **DO (Durable Object)** | Cloudflare stateful compute unit backed by embedded SQLite. Used **exclusively** for agent-private runtime state (cycle logs, git metadata)—never for shared domain data. |
| **SAITL Sub-Agent** | A headless, isolated, **non-RSI** Inner-Loop worker coded by, managed by, and running under SAITL. Scoped to a narrow responsibility ("smallest reasonable agent") to keep context small and allow cheaper/smaller models. Persists its own cycle/git logs in its DO and reports them back to SAITL upon completion. |
| **SAITL Companion App** | The default RBAC or white-list secured web application for humans to interact with **SAITL Managed Services** (CRUD, team sharing, HITL review/approval) and optionally submit intent updates or system-fix requests (`[FIX THE SYSTEM HERE]`) back to the Outer Loop. Always a conventional app—never a gadget/sub-agent. |
| **SAITL Companion App Deployment** | Physical build and deployment of a **SAITL Companion App** (e.g., JS bundles onto target hosts/static hosting). |
| **SAITL Managed Services** | Shared external persistence and infrastructure accessed by both SAITL Sub-Agents and the human team via the Companion App (Cloudflare D1, R2, KV as defaults; conceptually cloud-agnostic). Explicitly distinct from any agent's private DO SQLite. |
| **HITL (Human In The Loop)** | Any human who manages, feeds inputs to, authors intent for, reviews outputs from, or consumes **SAITL Managed Services**. Operates in two hats (often the same person): *HITL Operator/Consumer* (via Companion App) and *HITL Admin/Intent Owner* (via SAITL Desktop or Companion App intent ingress). |
| **Cycle** | A single tracked execution/LLM turn capturing prompt + prior context, model identifier, response, and generated/modified artifact diffs (e.g., `server.js`, `client.js`, skill files). |
| **Cycle Correlation Key** | A parent-generated timestamp/run ID passed from the Outer Loop down to every invoked **SAITL Sub-Agent** so distributed cycle logs and git commits can be joined for cross-agent root-cause diagnosis and regression testing. |
| **SAITL CFOS Cycle Data** | Per-cycle request/response/artifact records persisted in **DO SQLite** when running on **SAITL CFOS**. |
| **SAITL Desktop Cycle Data** | Per-cycle request/response/artifact records persisted in local **JSON** when running on **SAITL Desktop**. |
| **Cycle Telemetry Return** | The structured completion payload a **SAITL Sub-Agent** sends back up to **SAITL** containing its Cycle Data, git commit reference, and execution outcome so the Outer Loop can execute regression tests and RSI over sub-agent work. |
| **Decision Model (`System-1` / `JEV-style Model`)** | A fast, ultra-low-cost classification/typing/routing model invoked ahead of frontier LLMs in both Outer-Loop and Sub-Agent flows whenever discrete routing or typing decisions can prevent unnecessary expensive LLM calls. |
| **Progressive Intent Loop** | The capacity to work with any amount of provided intent, from zero to 100% complete. SAITL immediately ships a working **SAITL Hello World Configuration** if zero intent is provided, letting the HITL react to concrete behavior and iteratively append missing intent, as it is provided - either in small iterations, or all at once. |
| **Intent Coach (`What-Not-How Guard`)** | Outer-Loop ingestion behavior that flags imperative "How-to" user input, infers the underlying declarative "What" (Intent), confirms it with the user, and progressively trains humans to think in Intents/OKRs. |
| **Resource-Gap Escalation** | A structured halt triggered when SAITL cannot start or test a cycle because HITL-expected files, data, credentials, or test resources are missing—routing an actionable request back to the HITL via the Companion App / notification channel. |
| **Cross-Model Code Review** | Mandatory lightweight Outer-Loop code review performed by a **different LLM model** than the model that generated the code. |
| **Injectable RSI Pass** | Practical, cycle-level Recursive Self-Improvement running *between* Cycle *N* and Cycle *N+1*. Grades persisted Cycle Data strictly against declared **SAITL Intent** (never inventing unstated goals) and proposes targeted updates to skills, prompts, or code. |
| **Golden Suite (Regression Test Inputs)** | *(Origin: `.agents/rules/saitl_architecture.md`.)* Representative input payloads and test resources curated to verify that new Intent additions or RSI mutations do not break established baseline behaviors. |

### 2.2 Terms Under Active Definition `[Draft — Needs Definition]`

| Term | Working Definition (Draft — To Be Refined Together) |
| :--- | :--- |
| **SAITL Intent** *(or **SAITL Intent Ledger**)* | The canonical, versioned collection of declarative "What" outcomes, boundaries, OKR-like priorities, and acceptance examples defining a SAITL use case. On each cycle, SAITL derives concrete, ephemeral testable assertions and evaluation rubrics from this ledger for regression testing and RSI. *(Exact schema, layering, and compaction mechanics remain open to refinement.)* |
| **SAITL Cycle Decision Policy** *(Working name for the multi-factor cycle filter / squish matrix)* | The multi-factor evaluation and disposition policy governing how SAITL grades a cycle and decides what to do next—replacing brittle binary pass/fail rules. Coordinates multiple interacting factors: (1) intent fidelity / "good enough" thresholds, (2) re-run triggers and token-budget ceilings, (3) artifact/side-effect handling (atomic discard vs. partial-meal preservation vs. junk cleanup), (4) release/promotion mode, and (5) HITL escalation priority and notification channel. *(Formal factor matrix deferred pending dedicated design pass.)* |

---

## 3. System Architecture & Topology

### 3.1 Logical Layers `[Settled]`

```text
┌───────────────────────────────────────────────────────────────────────┐
│                         HITL (Human In The Loop)                      │
│   • Declares/refines Intent ("What")   • Feeds inputs & reviews HITL  │
└──────────────────┬─────────────────────────────────┬──────────────────┘
                   │ Interactive Dev/Admin           │ Daily Ops / Review /
                   │ (SAITL Desktop)                 │ Optional Intent Input
                   ▼                                 ▼
┌─────────────────────────────────────┐   ┌─────────────────────────────┐
│        SAITL (Outer Loop)           │◄──┤    SAITL Companion App      │
│ • Intent Ledger & Intent Coach      │   │ • Secured CRUD over Services   │
│ • Design Doc & Sub-Agent Compiler   │   │ • HITL Review & Approvals   │
│ • Cross-Model Code Review           │   │ • [FIX THE SYSTEM] Ingress  │
│ • Regression Tests & Injectable RSI │   │ • Resource-Gap Alerts       │
│ • Cycle Storage (DO SQLite / JSON)  │   └──────────────┬──────────────┘
└──────────────────┬──────────────────┘                  │
                   │ Invokes w/ Cycle Correlation Key    │ Reads / Writes
                   │ Receives Cycle Telemetry Return     │ Shared Domain State
                   ▼                                     ▼
┌─────────────────────────────────────┐   ┌─────────────────────────────┐
│     SAITL Sub-Agents (Inner Loop)   │──►│   SAITL Managed Services    │
│ • Headless, isolated, non-RSI       │   │ • Shared DB (D1 default)    │
│ • Smallest reasonable scope/context │   │ • Shared Object Store (R2)  │
│ • Private DO SQLite (cycle/git log) │   │ • Shared KV / Queues        │
│ • Dedicated per-sub-agent Git repo  │   │   (Never inside a DO)       │
└─────────────────────────────────────┘   └─────────────────────────────┘
```

### 3.2 Storage & Repository Layout `[Settled — Tentative Pending Iteration]`
Unifies the file-based specification structure from `.agents/rules/saitl_architecture.md` with the dual-mode runtime telemetry and per-component Git boundaries from the check-in sessions:

1. **Specification & Intent Store (Outer Loop Git Repo):**
   - `outer-loop/core-invariants.yaml` — Hard binary circuit breakers (e.g., max 5 non-negotiable rules).
   - `outer-loop/entries/` — Append-only atomic intent, failure-mode, and negative-pattern records with structured YAML frontmatter (`id`, `type`, `layer`, `weight`, `status`, `supersedes`).
   - `outer-loop/golden-suite/` — Curated regression test inputs and test resources.
   - `outer-loop/compiled/` — Generated execution and evaluation harnesses (`harness-vN.json`) compiled from active entries.
   - Skill stack files: `SAITL Universal Skill`, `SAITL Corporate Standard Addendum`, and `SAITL Specific Addendum`.
2. **Runtime Cycle Telemetry (Dual-Mode):**
   - **SAITL CFOS:** Persisted in **DO SQLite** (one DO for SAITL Outer Loop + one DO per SAITL Sub-Agent), keyed by `Cycle Correlation Key` (timestamp) for LLM cycles and by commit hash for git logs.
   - **SAITL Desktop:** Persisted in local **JSON** files mirroring the same cycle schema (`correlation_key`, `model`, `prompt_with_context`, `response`, `artifact_diffs`, `git_commit`).
   - **Upward Aggregation:** Upon completion, every **SAITL Sub-Agent** sends a **Cycle Telemetry Return** payload back to the Outer Loop so the Outer Loop has full visibility for cross-agent regression testing and RSI.
3. **Code Repositories:**
   - **SAITL Outer Loop:** Dedicated Git repo holding intent, skill addenda, compiled harnesses, and orchestration metadata.
   - **Each SAITL Sub-Agent:** Its own isolated Git repository (independent inputs/outputs/code).
   - **SAITL Companion App:** Its own conventional pre-AI Git repository (`server.js`/`client.js` or org-standard web bundle).
4. **Shared Domain Data:**
   - Strictly external in **SAITL Managed Services** (default Cloudflare R2 for media/files, D1 for relational metadata, KV for lightweight state). Never stored inside a DO.

### 3.3 Model Routing & Cost Optimization Heuristic `[Settled]`
- **Decision / System-1 (`JEV-style`) Models:** Both the Outer Loop and Sub-Agent workflows should proactively deploy fast, low-cost Decision / System-1 models wherever discrete typing, classification, pre-filtering, or routing decisions can avoid invoking expensive frontier LLMs.
- **Tiered Sub-Agent Models:** Because **SAITL Sub-Agents** are intentionally kept narrow with small contexts ("smallest reasonable agent"), default to smaller/cheaper models for repetitive sub-agent execution, reserving frontier models for Outer-Loop design compilation, complex intent grading, and Cross-Model Code Review.

---

## 4. Core Operational Workflows

### 4.1 Progressive Intent Loop `[Settled]`
To support any level of initial specification—from zero intent to 100% complete—without stalling on waterfall design:
1. **Never Block on Sparse Intent:** SAITL must never stall its creation workflow due to thin or incomplete initial intent specs.
2. **Ship Hello World Immediately:** Given zero or minimal intent, SAITL compiles and stands up a fully operational **SAITL Hello World Configuration** (Outer Loop + minimal Inner Loop + empty/minimal Companion App + Managed Services wiring) that works reliably even if it has almost no domain features yet.
3. **Observe & Iterate:** The HITL exercises the working system and iteratively appends or refines Intent—either in small increments or all at once.
4. **Loop & Regression-Test:** SAITL ingests the new Intent, re-compiles affected Sub-Agents and Companion App pieces, runs regression checks against *all* prior intents, and ships the next working increment.

### 4.2 Intent Ingestion & the Intent Coach (`What-Not-How Guard`) `[Settled]`
Because thinking in declarative Intents/OKRs is unnatural for most humans (especially engineers trained to issue imperative instructions), SAITL embeds active coaching at every intent ingress point (**SAITL Desktop** and **SAITL Companion App**):
1. **Detect Imperative Drift:** When a human submits a new requirement, classify (ideally via a low-cost **Decision Model** first) whether the request is framed as declarative *What* (Intent) or imperative *How-to* (implementation steps).
2. **Flag & Translate (Kick-Back Pattern):** If the input reads as *How-to*, pause ingestion and respond with a gentle coaching prompt:
   > *"I am trying to figure out the 'What' from your request — it is reading a bit more like a 'How-to.' My best guess is that your intent ('What') is: `[inferred declarative outcome]`. Is that correct? Getting this right will help me self-test better going forward."*
3. **Confirm & Record:** Once confirmed or adjusted by the HITL, append the normalized declarative entry to `outer-loop/entries/`, checking for logical conflicts against `core-invariants.yaml` (halting for human resolution if a core invariant conflict occurs).
4. **Dual Ingress Rule:** Intent entries may originate from either **SAITL Desktop** or the **SAITL Companion App** (e.g., `[FIX THE SYSTEM HERE]` review notes), but *both* channels write exclusively through the Outer-Loop Intent Ingestion pipeline.

### 4.3 Pre-Flight Resource Check & Resource-Gap Escalation `[Settled]`
1. Before executing an Inner-Loop task or regression test, verify that all HITL-supplied prerequisites (input files, seed data, credentials, or test resources) are present in **SAITL Managed Services** or `golden-suite/`.
2. If required human-provided resources are missing, **do not burn retry tokens**. Immediately trigger a **Resource-Gap Escalation**:
   - Record the specific missing inputs and why they block the cycle.
   - Surface an actionable request to the HITL via the **SAITL Companion App** (and configured notification channel—e.g., daily digest vs. urgent push/SMS—governed by the **SAITL Cycle Decision Policy**).
   - Resume automatically once the HITL supplies the missing resource.

### 4.4 Outer-Loop Compilation, Cross-Model Code Review & Sub-Agent Execution `[Settled]`
1. **Compile:** Transform active Intent entries + `SAITL Corporate Standard Addendum` + `SAITL Specific Addendum` into a Design Document, target Sub-Agent specs/code, Companion App updates, and `compiled/harness-vN.json`.
   - *Optional Topology Review Hook `[Deferred / Configurable]`:* When an intent change causes the Outer Loop to dynamically split, merge, or re-allocate responsibilities across Sub-Agents, optionally pause for a brief HITL Design Document sanity check (configurable trade-off between pure Intent abstraction and preventing structural misunderstandings).
2. **Cross-Model Code Review:** Before deploying/running newly generated or modified Sub-Agent or Companion App code, run a lightweight automated code review using a **different LLM model** than the authoring model.
3. **Dispatch Sub-Agents:** Generate a `Cycle Correlation Key` and invoke headless **SAITL Sub-Agents** against **SAITL Managed Services**.
4. **Collect Telemetry:** Each Sub-Agent persists its own cycle + git metadata in its DO and returns a **Cycle Telemetry Return** payload to the Outer Loop upon completion.
5. **Evaluate & Decide:** Grade outputs against Hard Assertions (`core-invariants.yaml` + blocking intents) and multi-factor intent rubrics, apply the **SAITL Cycle Decision Policy**, and run **Golden Suite** regression checks against all previously satisfied intents.

### 4.5 Injectable RSI Pass (Between Cycles) `[Settled]`
1. **Trigger:** Runs *between* Cycle *N* completion and Cycle *N+1* initiation (e.g., between scheduled runs or between interactive desktop turns).
2. **Inputs:** Persisted Cycle Data (Outer Loop + Sub-Agent Cycle Telemetry Returns), active **SAITL Intent**, and current skill/code artifacts.
3. **Strict Intent Boundary:** RSI optimizes **strictly against explicitly declared Intent**—it must never invent unstated optimization goals.
4. **Outputs:** Targeted improvement proposals injected into the next cycle (updating skill rules, refining sub-agent prompts/code, or compacting accumulated failure-mode entries when thresholds are exceeded).

### 4.6 Rollback to Last Known Good & "On-the-Hook" HITL Contract `[Settled]`
1. **Implicit Intent-Change Contract ("On the Hook"):** Submitting an intent change carries an implicit contract that the HITL will be available for any required deployment intervention. If the HITL fails to complete their required intervention, SAITL automatically rolls back the pending intent change until they do.
2. **Universal Failure Rollback:** Any failure during an RSI pass, deployment, or other system modification triggers an automatic rollback to the **last known working version** until the change is verified and deployed cleanly—implying Cloudflare version/deployment rollback controls on **SAITL CFOS**.

---

## 5. Deferred & Open Design Modules `[Deferred — Iterative Discovery]`

Downstream skills must expose clean interfaces/placeholders for these areas rather than hardcoding premature solutions:

1. **Formal `SAITL Intent` Schema & Compaction Rules (`[Draft — Needs Definition]`):**
   - Exact representation of declarative intent entries, examples ("good enough" vs. "perfect"), OKR-style priority weighting, and how ephemeral cycle tests are derived and compacted over time.
2. **Multi-Factor `SAITL Cycle Decision Policy` (`[Draft — Needs Definition]`):**
   - Replaces simple binary pass/fail and defers resolving the tension between **ephemeral atomic sandbox discard** (`.agents/rules/saitl_architecture.md`) and **partial-meal preservation / periodic "reject-but-release" runs** (`261207`/`261208`).
   - Must model multiple interacting factors cleanly:
     - Intent quality tier (hard invariant fail vs. good enough vs. polish opportunity)
     - Retry budget & token-cost cutoff (when to stop paying for retries and escalate to HITL)
     - Re-run artifact hygiene (what to keep aside as done vs. garbage-collecting junk from failed retries)
     - Release/promotion disposition (block, release-for-this-period-with-HITL-approval, accept-with-review, auto-promote)
     - HITL notification urgency & channel (silent log, daily email digest, Companion App queue, urgent SMS/push—including for **Resource-Gap Escalations**)
3. **Bidirectional `SAITL Desktop ↔ SAITL CFOS` Portability Protocol (`[Deferred]`):**
   - Long-term target is seamless round-tripping between local frontier clients (JSON cycle logs, local workspace) and **Cloudflare OS** (DO SQLite, scheduled/event triggers, Managed Services).
   - Beyond the persistence mismatch (JSON vs. DO SQLite), additional runtime/auth/sub-agent handoff mismatches will be discovered empirically during prototyping.
4. **Stateless LLM Churn Guardrails (`[Deferred — Future Feature]`):**
   - Preventing stateless LLM sessions from needlessly rewriting already-working sub-agents or entire codebases during small intent edits (e.g., canonical access points, bounded cycle lookback). Intentionally excluded from the current initiative.
5. **Dynamic Workload-Split HITL Review Policy (`[Open Trade-off]`):**
   - Whether/when humans should review the Outer Loop's dynamic decisions on splitting work across Sub-Agents/clients between runs (arguments for: catches structural misunderstandings early; arguments against: leaks "How" back into the HITL).
6. **`SAITL Desktop` Dry-Run Execution of Sub-Agents (`[Deferred — Prototype Discovery]`):**
   - How **SAITL Desktop** dry-run tests Sub-Agents prior to a `Desktop → CFOS` handoff. Current leaning: run each sub-agent's skill *internally* inside **SAITL Desktop** rather than invoking already-deployed CFOS sub-agents—acknowledging open trade-offs around unforeseen side effects, deployment parity, and rollback complexity.

---

## 6. Reference Use Cases (For `SAITL Specific Addendum` & Onboarding)

Onboarding and teaching SAITL must lead with concrete running examples rather than abstract architecture lectures:

1. **Minimal No-Tools Demo — `Hourly Logger`:**
   - Single headless **SAITL Sub-Agent** writing hourly log entries to **SAITL Managed Services**, paired with an initially minimal/un-deployed **SAITL Companion App**.
   - Demonstrates declarative intent vs. assumption (e.g., explicitly declaring *"run at exactly the same time every day"* rather than expecting RSI to guess timing accuracy).
2. **Multi-Agent Production Pipeline — `Video-Making Pipeline`:**
   - **Intent examples:** Never store massive dead-air files; ensure screen sizes remain readable on laptops; deliver an "almost perfect" dry-run video for HITL (keeping only the last usable take, allowing reasonable audio choppiness); auto-insert title blocks even if HITL adjusts them later.
   - **Sub-Agents (headless, isolated):**
     1. *Raw Video Maintainer* — ingests raw video to R2, trims dead air/pauses, resizes, creates raw transcripts, logs metadata to D1.
     2. *Topical Sorter-Finder* — extracts requested topics from transcripts into a shared topics DB (D1), tracks fulfillment status, maps matching timestamp segments across all raw video.
     3. *Dry-Run Video Assembler* — compiles rough-cut dry-run videos per unfulfilled topic for HITL review.
   - **SAITL Companion App:** Team sharing, raw video upload/labeling, manual topic CRUD, dry-run HITL review queue, and `[FIX THE SYSTEM HERE]` intent feedback.
   - **Guiding Standard:** *"Good enough is the standard"*—optimizing for rapid turnaround over perfection so the team stays resilient to fast-moving upstream platform changes.

---

## 7. Recommended Downstream Skill Decomposition Map

This seed is structured to decompose cleanly into modular `SKILL.md` files:

| Skill Layer | Proposed Skill Module | Scope & Responsibilities |
| :--- | :--- | :--- |
| **Universal** | `saitl-bootstrap` | Stand up a working **SAITL Hello World Configuration**; run the **Progressive Intent Loop** (0%→100% intent). |
| **Universal** | `saitl-intent-coach` | Ingest intent from **SAITL Desktop** or **SAITL Companion App**; run the **What-Not-How Guard**; maintain `outer-loop/entries/` and `core-invariants.yaml`. |
| **Universal** | `saitl-outer-loop` | Compile active intents + addenda into Design Doc, Sub-Agent specs/code, and test harnesses; enforce **Cross-Model Code Review** and **Decision Model** pre-routing; run **Golden Suite** regression tests. |
| **Universal** | `saitl-sub-agent` | Scaffold and run headless, non-RSI **SAITL Sub-Agents** with private DO SQLite cycle/git logging, external **SAITL Managed Services** I/O, and **Cycle Telemetry Return**. |
| **Universal** | `saitl-companion-app` | Define the RBAC CRUD + HITL review + `[FIX THE SYSTEM HERE]` intent-ingress + **Resource-Gap Escalation** contract (UI framework & scaffold supplied by Corporate Standard Addendum). |
| **Universal** | `saitl-rsi-cycle` | Execute **Injectable RSI Passes** between Cycle *N* and Cycle *N+1* strictly bounded to declared **SAITL Intent**; integrate with the pluggable **SAITL Cycle Decision Policy**. |
| **Universal** | `saitl-hitl-guide` | Human-facing skill/guide teaching HITL Operators and Admins how to author Intent (OKR mindset), respond to Resource-Gap Escalations, and steer the Progressive Intent Loop. |
| **Universal** | `saitl-portability` *(stub/pluggable)* | Interface contract for **SAITL Portability Handoff (`Desktop ↔ CFOS`)**; fleshed out through empirical iteration. |
| **Corporate Addendum** | `saitl-corp-standards` | Organization defaults (e.g., Solid/Lit web components, no React; `datafundamentals/dF` `df-bucket-locator` Companion App scaffold; preferred LLM/Decision Model providers; notification backends). |
| **Specific Addendum** | `saitl-instance-<name>` | Use-case-specific intents, domain heuristics, and Golden Suite resources (e.g., `saitl-instance-hourly-logger`, `saitl-instance-video-pipeline`). |
