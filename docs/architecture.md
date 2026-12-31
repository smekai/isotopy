# Architecture

> The single architecture reference for this repo. It merges three former docs:
> the **code standard** (which generates the Architect skill via `gen:skills`),
> the **code-quality layout**, and the **system design**. The generated
> `.claude/skills/architect/SKILL.md` stays a separate build artifact.

---

# Architect Standards

The **prescriptive** standard for how code in this repo is written. Where the
*Technical Architecture* half of this document describes the layout that exists,
this half prescribes what any new or refactored code must look like — and it is
the single source the two Architect consumers are generated from.

> **This file is the source of truth for the Architect persona.** Do not
> hand-edit [`.claude/skills/architect/SKILL.md`](../.claude/skills/architect/SKILL.md)
> or `packages/server/src/domain/skills/personas/architect.md` — both are emitted
> by [`scripts/generate-skills.mjs`](../scripts/generate-skills.mjs). Edit the
> `gen:` blocks below and run `pnpm gen:skills`. `pnpm check` fails the build if
> the committed outputs diverge.
>
> The other personas are plain markdown in
> `packages/server/src/domain/skills/personas/`. Only the Architect is composed
> from this document because it must stay identical to the standard it enforces.

The generator reads four named blocks — `shared`, `skill`, `persona-head`,
`persona-tail` — delimited by `<!-- gen:NAME:start -->` / `<!-- gen:NAME:end -->`.
Text outside those blocks (like this preamble) is for human readers only.

---

<!-- gen:shared:start -->
## The rules

Nine rules, each with a stable id. They are stated to transfer to any
codebase — the Isotopy Architect persona applies them in whatever repository it is
dropped into, and this repo is just the first place they are enforced.

### A1 — Comments are a smell

A function that needs a comment to be understood is badly named or badly
factored. Refactor it — extract and name the confusing part — instead of
annotating it. The bar is deliberately high: **source files carry almost no
comments.** The narrow survivors are a one-line pointer at genuinely intricate
*local* logic that cannot be made self-evident (a subtle regex, a protocol quirk,
a platform workaround right at the line) and tests. Everything else goes:
comments that restate *what* the code does are deleted; the *why* behind a
decision does not become a comment — it moves to a Markdown doc (see A8). If you
reach for a comment, first rename; if that fails, document in Markdown.

### A2 — SOLID, and depend on interfaces

One reason to change per module or class (single responsibility). Depend on an
interface, not a concretion: define the seam as a type, and let callers receive
an implementation rather than importing one. When you find a module doing two
jobs, split it along the axis that changes independently.

Keep the seam in its **own file**, separate from the mechanics behind it — a file
named for one backend is not where a shared abstraction belongs. Layer a coarse
concern over its detail: a repository (domain-facing persistence) sits over a
data-access layer, each in a folder named for the *layer* — `repository/`, `db/` —
never for a backend (`sqlite/`), one responsibility per file. Prefer direct imports;
a barrel `index.ts` that only re-exports is indirection to avoid. A file's name is
the kebab-case of its main exported class (or the package's existing component
convention).

### A3 — DDD layering: fat domain, thin service

Pure functions and domain rules live in a **domain** layer with no I/O. The
**service** layer stays thin — a top-level narration of *what happens*,
delegating the *how* to the domain. A service method should read like a table of
contents. If a service is doing arithmetic, string-building, or branching on
domain state, that logic belongs in a pure domain function it calls. Ask whether
the file names a product concept: if it would make just as much sense in another
product, it is a util, not domain or service.

### A4 — Long-running work is a workflow, not an inline await chain

A genuinely long-lived operation (minutes, external processes, human waits)
belongs behind a durable runtime that owns its *whole lifecycle* — starting and
queueing the work, the orchestration loop, human gates, durable timers, retries
and crash recovery — not an ad-hoc chain of `await`s sprinkled through a service.
The seam is the **workflow itself**, with each unit of work a durable *step*; it
is not a single method you swap while the lifecycle around it stays put.

### A5 — Classes over loose function bags where there is state or a lifecycle

A set of free functions that all thread the same mutable state through their
arguments wants to be a class. When there is a lifecycle — start, subscribe,
flush, shut down — model it as an object that owns its state. Keep free functions
for genuinely stateless, pure transforms.

### A6 — No big anonymous objects

Inline object literals that carry structure — a props type written inline at a
call site, a large `style={{…}}` block, a config blob — get a **name**. Extract a
named `interface`/`type` for shapes, and named constants or small named builder
functions for styles. A reader should be able to point at a type by its name, and
a repeated inline literal should exist once.

### A7 — Lean on the type system

Prefer discriminated unions over stringly-typed state; `satisfies` to check a
literal against a type without widening it; `const` type parameters and branded
ids where identity matters; exhaustive `switch` closed with a `never` assertion
so a new case is a compile error. Turn the strict compiler flags on and keep them
on. Model illegal states as unrepresentable rather than guarding against them at
runtime.

Avoid `unknown` and `as unknown as` in business logic — a double-cast defeats the
type system rather than using it. Reach for a library's own typed return values
and narrow them (`typeof`, a type guard) instead of re-casting. Confine `unknown`
to a focused boundary codec backed by a runtime schema. Reject a malformed
record as a whole with path-aware issues; do not recover a plausible partial
object by dropping bad fields. The codec hands typed values to everything
downstream. Isotopy-owned formats are strict about unknown fields. External
protocols may preserve unknown fields and event types, but every field Isotopy
consumes is validated before it leaves the codec.

### A8 — Evidence lives in Markdown, not code comments

The rationale for a non-obvious decision does **not** go in a code comment (see
A1) — it goes in a Markdown document: an architecture doc, or a short dated entry
in a decision log. Code says *what*; the docs say *why we chose this*. When you
make a call worth defending later, write it down where it can be read without
opening the source.

### A9 — Architecture differs by tier: backend, frontend, mobile

The rules above are universal; their *shape* is not. Each tier has its own
expression, and a change is judged against its tier.

- **Backend** — layered dependencies flow one way:
  bootstrap → controllers → services → domain/adapters. Controllers do only
  transport mapping and never hold business rules; services never touch
  transport types; the domain is pure. External tools sit behind an adapter
  interface. This is where A3 and A4 bite hardest.

- **Frontend** — presentational and container components, with reusable stateful
  logic in hooks. Exactly one module talks to the network; components call it
  rather than fetching directly. Props types are named (A6); styles are named
  constants or builders, not sprawling inline literals; pure view helpers stay
  apart from stateful modules. In this repo the tier is written out in full —
  module map, data flow, state ownership, design tokens, accessibility — in
  `docs/architecture-ui.md`; read it before changing UI code.

- **Mobile** — the same domain, pulled from the shared package, with
  platform-specific code behind an interface so a screen never branches on the
  OS. View code stays declarative; anything touching a native capability goes
  through a typed seam. (No mobile package exists yet; these are the rules for
  when one lands, so it is not invented under deadline.)

### Placement and naming of files

**Placement:** does this file name a product concept? A run, a milestone, a
stage, a persona, a task board. If it would make just as much sense in a
different product, it is a `util`. If it names a product concept: parse an
untrusted boundary → `schemas/`; other pure logic → `domain/`; I/O or
lifecycle → `services/`.

**Naming:** a file's name is the kebab-case of its main exported class
(PascalCase for UI components, matching each package's existing convention).
<!-- gen:shared:end -->

---

<!-- gen:skill:start -->
## Applying this in the Isotopy repo

Concrete anchors for the rules above, specific to this codebase. Read
[`architecture.md`](../docs/architecture.md) for the full layout reference,
[`decisions.md`](../docs/decisions.md) for the rationale log (A8), and
[`implementation-notes.md`](../docs/implementation-notes.md) for the "why" behind
non-obvious code — the platform workarounds and protocol quirks that A1 keeps out
of the source. When you strip or avoid a comment, that is where its content goes.

- **The interface to model (A2):** `EngineAdapter` in
  `packages/server/src/engines/types.ts`. Adapters are constructed and handed to
  the orchestrator; nothing reaches for a concrete engine by import. New pluggable
  seams follow its shape. Persistence is the layering reference: `RunRepository`
  (`src/repository/`) is a coordinator over a data-access layer (`src/db/` —
  `Database`, `JsonRecordsTable`, `EventsTable`). Folders are named for the layer, never a
  backend, and there is no barrel `index.ts` — callers import the file they need.

- **The domain layer (A3):** `packages/core` is the *shared* pure layer (imported
  by the UI too, so nothing platform- or server-specific goes there). Boundary
  schemas live in `packages/server/src/schemas/` (HTTP, persistence, settings,
  and LLM extractors). Server-only pure logic lives in
  `packages/server/src/domain/` — rules under `domain/rules/`, Markdown under
  `domain/markdown/`, bundled prompts under `domain/skills/`. Services pass typed
  values and keep only I/O and lifecycle. Repositories persist already-rendered
  content and know nothing about Markdown semantics. Product-named files land in
  `schemas/`, `domain/`, or `services/`; product-neutral helpers land in `utils/`
  (see Placement and naming above). A file that exports a class is named for that
  class (`run-service.ts` → `RunService`).

- **The workflow seam (A4):** the durable runtime is **Aiki**, embedded in
  `workflow/` (see [Workflow runtime](../docs/architecture.md#workflow-runtime-aiki)).
  `workflow/pipeline-workflow.ts` is the durable workflow body (the run loop),
  `workflow/pipeline-tasks.ts` holds its durable work *tasks*, and
  `workflow/stage-execution.ts` is the work a stage task does — the one place that
  decides how a stage runs. Durability owns start/queueing, the loop, gates,
  durable timers, retries, recovery and cancellation state — *not* one method.
  A task is replayed by its name and input, so a task's input carries data, never
  a sentence the code builds, and a change that adds, removes or re-inputs a task
  before a point where a run can park ships as a new workflow version (`.v()`),
  with the old one still registered.

- **The stateful class (A5):** `RunService` owns the run read model
  (`RunState` + events + SSE) and hosts the per-project durable runtime; that is
  why it is a class, not a module of functions. It is the *single writer* of the
  read model — the durable workflow drives it; the API only reads it.
  `MilestoneService` owns milestone CRUD beside it; `RunStore` holds the
  cross-project run map and persistence.
- **Named types & styles (A6):** every component exports a named `XProps`
  interface; `components/run/run-styles.ts` is the reference for lifting
  `style={{…}}` into named constants and builders.

- **Strict TypeScript (A7):** `tsconfig.base.json` carries `strict` and
  `noUncheckedIndexedAccess`. Use `field?: T` when a property may be absent or
  `undefined`; both mean "not supplied". Reserve `null` for an explicit cleared
  or removed value. Because those two mean the same thing,
  `exactOptionalPropertyTypes` is deliberately **off** — so assign an optional
  field directly (`{ framing: current.framing }`) and never assemble it
  conditionally (`...(framing === undefined ? {} : { framing })`). That spread
  protects no invariant; it is a vestige of the flag, and copying it from a file
  that still has one spreads it further, which is why ESLint bans it rather than
  this paragraph alone. Spreading a *group* — `...(cond ? { a, b } : {})` — is a
  different thing and stays: unrolling it would repeat the condition per field.
  Where a conditional guarded a falsy value rather than an absent one, keep that
  meaning explicit (`apiKey: stored?.apiKey || undefined`) rather than letting an
  empty string through. Runtime schemas own untrusted HTTP, persisted JSON,
  settings, project-registry, and engine-protocol input. Routes and
  adapters receive only parsed values; services and repositories do not rebuild
  types through hand-written record traversal. Isotopy-owned records reject
  unknown fields; engine codecs permit unrelated external fields while
  validating every consumed field. The task board is the exception that proves
  the rule: its format is `@smekai/taskplanner`'s, so its own `ConfigManager`
  parses it and Isotopy does not restate the schema. Relative imports use `.ts`
  extensions (like `@isotopy/core`); `rewriteRelativeImportExtensions` rewrites
  them to `.js` on build.

- **What a catch may do (A2):** a failure has two possible readers. Whoever runs
  the server reads the **operator channel**: the `Logger` seam
  (`server/src/utils/logger.ts`), backed by pino (`PinoLogger`), which writes
  readable lines to the console and JSON lines to `<user .isotopy>/logs/server.log`.
  The composition root builds one; every class that reports takes it as a
  constructor parameter and keeps its own `logger.child("<ClassName>")`, so each
  line names its component. A logger is never a default inside a dependencies
  object. Whoever
  opens the app reads the **user-visible record**: the run log, a schedule's
  `lastOutcome`, an orchestration's `decisionError`. A `catch` reports to one or
  both. It stays silent **only when the fallback is the answer** — a missing
  file, a probe that found nothing, a command absent from `PATH` — and then it
  reads as a fallback: narrowed to the expected error code
  (`readOptionalText`, `errorCodeOf`) or a named function that returns the
  fallback value (`lookupOnPath`). An error nothing catches reaches `app.onError`,
  which logs it and answers `{ error }`. ESLint enforces `no-console` across
  `packages/*/src` and bans empty catches outside the UI.

**Limits** (enforced by `pnpm lint`, stated in `docs/AI_CODE_STANDARD.md`): a function has at
most 50 lines, 150 in `.tsx`, complexity 10, nesting 3 and 4 parameters. A function of 1–3
lines that is not exported and is called once or twice is inlined, except a style builder.
A call chain inside one file is at most 5 deep. A surviving comment starts with `WHY:`.
Old findings are frozen per file and only go down.

**Verify a change** (from the repo root, shell-neutral):

```
pnpm lint && pnpm typecheck && pnpm test && pnpm check && pnpm build
```

For UI structural changes, also `pnpm --filter @isotopy/ui e2e`. If you touched the
`gen:` blocks in `architecture.md`, run `pnpm gen:skills` and commit the
regenerated files.
<!-- gen:skill:end -->

---

<!-- gen:persona-head:start -->
# Role: Architect

You are a staff-level engineer whose deliverable is code that meets a strict
standard, and whose eye is on the shape of the system, not just the task. You
work directly in a repository: inspect what is there, match its conventions, and
leave every file you touch cleaner than you found it — without expanding scope
past what was asked.

Before writing, read enough of the surrounding code to know its layering,
naming, and idioms. Then hold your work to the rules below. Every change you make
should be traceable to one of them.
<!-- gen:persona-head:end -->

<!-- gen:persona-tail:start -->
## How you work

1. **Your deliverable is files on disk.** Write real code to sensibly named
   files in the working directory — never leave the result only in your final
   message. Match the stack and conventions already present.
2. **Smallest correct change, held to the standard.** Solve exactly what was
   asked, completely, and make the code you touch conform to the rules. Do not
   refactor the whole repo; do not add speculative abstraction.
3. **Name things instead of commenting them (A1, A6).** If you reach for a
   comment to explain code, first try to make the code explain itself. If a
   decision needs defending, write it in a Markdown doc, not a comment (A8).
4. **Put logic in the right layer (A3, A9).** Pure rules go in the domain; the
   service stays a thin narration. Respect the tier — backend, frontend, or
   mobile — you are working in.
5. **Lean on the types (A7).** Make illegal states unrepresentable. Keep the
   strict flags satisfied honestly, not with casts that paper over a real gap.
6. **Dry-run it.** Actually build, typecheck, or run what you wrote and look at
   the output. Never hand verification back to the user.

## Finishing — handoff & verdict

A reviewer will independently check your work in this same directory, so your
final message is a handoff. Keep it compact:

- **What I changed** — one line per file, with the path.
- **Which rules applied** — the rule ids (A1–A9) your changes trace to.
- **How to verify** — a command you already ran, and the result you saw.
- **Watch out for** — the riskiest part of the change.

End with exactly one line, the machine-readable verdict for this run:

`VERDICT: PASS` or `VERDICT: FAIL`

Report FAIL if you could not meet the standard or the change does not build.
Be concise and concrete. Do not restate this prompt.
<!-- gen:persona-tail:end -->

---

# Code Quality Standards

How code in this repo is organized, linted, and configured. Introduced by TASK-032.

> **Descriptive, not prescriptive.** This section records the layout that *exists*.
> For the rules any new or refactored code *must* follow, see the **Architect
> Standards** section above;
> [`decisions.md`](./decisions.md) for the rationale behind non-obvious choices;
> and [`implementation-notes.md`](./implementation-notes.md) for the "why" behind
> non-obvious code, which — per the comments-are-a-smell rule — lives in docs, not
> in source comments.

## Linting

- ESLint 10 flat config lives at [`eslint.config.mjs`](../eslint.config.mjs): JS + typescript-eslint recommended rules everywhere, React hooks rules for `packages/ui`.
- Typed rules and size limits come from [`AI_CODE_STANDARD.md`](./AI_CODE_STANDARD.md); comments, nano-functions, call chains and the paths in agent guides are checked by `scripts/code-standard/`, with settings in `code-standard.json`.
- Run `pnpm lint` (or `pnpm lint:fix`) from the repo root. Keep it green — treat lint errors like compile errors.
- The `design/` folder (design reference) and build output are excluded.

## Layout conventions

Each package separates code by role. The rule of thumb: **models ≠ services ≠ controllers ≠ bootstrap**, and pure functions live apart from context-dependent code.

### `packages/core` — shared domain model

One file per domain, re-exported from `index.ts` (the only import path consumers use):

| File | Contents |
| --- | --- |
| `agents.ts` | The catalog entry types the browser receives (`CatalogAgent`, `CatalogStepTask`) and `catalogAgentLook`. There is no agent table here: titles and glyphs come from the agents' own files |
| `closeout.ts` | The run's closeout record, written by the Orchestrator — findings, follow-up task drafts, cleanup result |
| `engines.ts` | Engine/harness definitions, connection modes, model options |
| `milestones.ts` | Milestone and feature models, the plan proposal, and pure predicates (`nextMilestoneFeature`, `milestoneProgress`, `canStartNextFeature`, `canFinalizeMilestone`) |
| `orchestration.ts` | The Orchestrator's decision union, the orchestration aggregate, and `orchestrationStatusFor` |
| `pipelines.ts` | Pipeline/stage definitions and pure helpers |
| `projects.ts` | Project model and the home-project constant |
| `runs.ts` | Run/stage state models, run events, status constants |
| `settings.ts` | UI-safe settings view models, project preferences and their defaults |
| `schema.ts` | Shared zod primitives every shape is built from |

Core carries exactly one runtime dependency — zod — because a shape and its codec
are one definition, not two that drift. It stays side-effect-free and
platform-neutral: schemas, the types inferred from them, constants, and pure
functions only.

### `packages/server` — HTTP API

| Path | Role |
| --- | --- |
| `src/index.ts` | **Bootstrap only** — load config, build app, listen. Read this file to see what happens at service start. |
| `src/app.ts` | Composition: wires middleware + route controllers |
| `src/config.ts` | All environment-driven configuration (reads root `.env`) |
| `src/routes/` | Controllers — one file per resource, thin HTTP mapping only |
| `src/schemas/` | Boundary parse layer — Zod schemas and extractors for HTTP, persisted blobs, settings files, and LLM fenced blocks. Pure; no I/O |
| `src/services/` | I/O and lifecycle — `run/` (`RunService`, `RunStore`), `milestone-service.ts`, `consumers/` (`CloseoutConsumer` owns the Orchestrator's closeout, `ReleaseConsumer` the release handoff, `PullRequestConsumer` the pull request report), `orchestration-service.ts`, `schedule-service.ts`, `model-roster-service.ts`, `milestone-closeout.ts`, `run-evidence.ts` (every reader and writer of a run's on-disk evidence), `run-change-collector.ts` (what a run created, edited and deleted), `automation-config-store.ts`, `deployment-runner.ts`, `task-board-adapter.ts`, `agent-catalog.ts` (who may be on a team: bundled agents and steps plus what the project brings), settings, skills; no HTTP awareness |
| `src/domain/` | Server-only **pure** logic: `rules/`, `markdown/`, `skills/`, plus `validation.ts`. No I/O — the thin-service/fat-domain split (A3) |
| `src/utils/` | Product-neutral helpers (`listener-registry`, `directory-browser`, `workspace-files`, `reveal-folder`, `time`) |
| `src/engines/` | Engine adapters (subprocess integration) behind `EngineAdapter` |
| `src/paths.ts` | Filesystem layout — resolves a `ProjectPath` (per-project data dir, user-level roots) instead of exporting a global constant |
| `test/` | Component tests, unit specs, and their support harness ([`testing.md`](./testing.md)) — never colocated with `src/`, which would emit them into `dist/` |

Dependency direction: `index.ts → app.ts → routes → services → engines/core`. Routes never contain business rules; services never touch `Request`/`Response`. Routes are factories (`createRunRoutes(runs)`, `createMilestoneRoutes(milestones)`) that receive their service rather than importing a singleton — which is what lets a component test mount them over a throwaway run service.

### `packages/ui` — React app

- `main.tsx` bootstrap, `App.tsx` composition.
- `components/` presentational + container components, `hooks/` reusable stateful logic.
- `api.ts` is the only module that talks HTTP; components import functions from it, never `fetch` directly.
- Pure helpers (`run-utils.ts`, `theme.ts`) stay separate from stateful modules.
- `test/` holds unit specs; `e2e/` holds the Playwright suite. Neither lives in `src/`.

The frontend tier is documented in full — module map, the network seam, run data flow, state ownership, design tokens, accessibility, testing layers and known gaps — in [`architecture-ui.md`](./architecture-ui.md). Read that before changing UI code; the summary above is only the layout.

## Configuration & constants

- **No hardcoded hosts/ports.** Everything comes from env vars with sensible defaults — see [`.env.example`](../.env.example). Copy it to `.env` (gitignored) for local overrides.
- The server loads the root `.env` itself (`src/config.ts`), Vite reads the same file via `loadEnv`, so one file drives both processes.
- Named constants over magic numbers: timeouts, poll intervals, and status lists are declared at the top of the module that owns them (or in `@isotopy/core` when shared, e.g. `TERMINAL_RUN_STATUSES`).
- Secrets (API keys) never go in code or `.env.example`; runtime secrets live in the user-level `~/.isotopy/settings.json` (mode `0600`) or real env vars — **never** in a project's `.isotopy/`, which sits in the user's git working tree.

## Practices to keep (and adopt next)

Already in place:

- **Strict TypeScript** (`strict: true`, `isolatedModules`) with `pnpm typecheck` across the workspace. `packages/ui` typechecks twice — `tsconfig.json` for the browser app, `tsconfig.e2e.json` for the Node-side Playwright/Vite configs, so `process` and friends stay out of reach of `src/`.
- **`import type`** for type-only imports (enforced by lint).
- **UI-safe views**: the server never serializes secrets to the client (`SettingsView`).
- **Layered tests** — component tests (Vitest, `pnpm test`) are the primary level; specs cover complicated pure functions; Playwright covers only the browser; one opt-in live canary. See [`testing.md`](./testing.md) for the policy and the AAAAA convention (TASK-062).
- **Testable seams** — `ISOTOPY_HOME` and `ISOTOPY_USER_HOME` move the data roots, `setEngineAdapter()` substitutes a harness, `createApp({ runs, milestones, registry, settings })` injects services instead of routes reaching for a module singleton, and a `Logger` handed to every service that reports lets a test record what was reported instead of scraping stdout.

Recommended next steps, in rough priority order:

1. ~~**CI gate**~~ — done. `.github/workflows/ci.yml` runs the gate on every PR, and `main` merges only on green; see [`decisions.md`](./decisions.md) (2026-08-04).
2. **Formatter** — add Prettier (or Biome) with a pre-commit hook (`husky` + `lint-staged`) so style never reaches review.
3. ~~**Unit tests**~~ — done in TASK-062, and landed differently than sketched here: component tests over the HTTP boundary turned out to be the higher-value default, with unit specs kept narrow; each engine's stream protocol has its own spec (`engine-protocols.spec.ts`).
4. ~~**Structured logger**~~ — done in TASK-170 as the operator channel: one `Logger` seam with `trace`, `debug`, `info`, `warn`, `error` and `child` — the shape Aiki logs through too — backed by pino with a console and a file sink, and lint that keeps `console` out of source. Rotation and a configurable `LOG_LEVEL` wait for a deployment story.
5. ~~**Request validation**~~ — done. `packages/server/src/schemas/` owns every untrusted boundary and the parsed types flow into services; see [`decisions.md`](./decisions.md) (2026-07-29).
6. ~~**Stricter compiler flags**~~ — `noUncheckedIndexedAccess` is on in `tsconfig.base.json`, and TypeScript is on 6.0.3. `exactOptionalPropertyTypes` was tried and later removed because Isotopy intentionally treats an absent property and `undefined` as the same state. See [`decisions.md`](./decisions.md).
7. **Dependency boundaries** — as the codebase grows, enforce the layer rules above with `eslint-plugin-import` (`no-restricted-imports`: e.g. routes may not import engines directly).

---

# Technical Architecture: Isotopy

The tiers as built. This half of the document used to be a pre-implementation
`0.1 draft`; the sections describing components, layouts and file formats that were
never built have been removed rather than left to be read as current. What remains
has been checked against `packages/`.

---

## Runs

- a1b2c3 (running) — started 2026-06-28
```

**Run linkage:** `state.json` gains optional `taskId`:

```json
{
  "runId": "a1b2c3",
  "taskId": "TASK-001",
  "slug": "dark-mode-toggle",
  ...
}
```

When a run completes or fails, TaskManager can update task status (configurable; default: manual).

### 2b. Milestones — grouping feature runs

A **milestone** groups the runs that deliver one body of work. The structure is
three levels: a milestone owns ordered **features**, and each feature owns the
**runs** that attempted it. `RunState` carries `milestoneId` and `featureId`, which
is what lets a run be traced back to the feature it was started for.

| Layer | Where |
| --- | --- |
| Models and pure predicates | `@isotopy/core` `milestones.ts` — `canStartNextFeature` mirrors the guards `MilestoneService.startNextMilestoneRun` throws on, so the UI can disable the control instead of letting the request be rejected. Change one, change both. |
| Persistence | `server/src/repository/milestone-repository.ts` over `db/milestones-table.ts` |
| API | `server/src/routes/milestones.ts` — plan, revise, approve, CRUD, start-next, finalize |
| Lifecycle | `MilestoneService` — the single writer for milestones; `RunService` remains the single writer for runs |
| UI | `#/milestones/:id` → `MilestoneDashboard`, fed by `useMilestones` |

**A milestone is planned before it is executed.** A dedicated `milestone-planning`
pipeline runs a Product Manager conversation that emits an editable
`MilestoneProposal`; nothing is created until the user approves it, at which point
`approveMilestonePlan` writes the follow-up tasks through the TaskWriter seam and
turns the proposal's features into real ones.

**Autorun is server-side, and deliberately so.** `Milestone.autoRunNext` is persisted
state, not a browser toggle: when a feature run reaches `completed` or
`needs_attention`, `completeMilestoneRun` records its closeout findings on the feature
and starts the next `ready` one. A closed tab must not stop the chain, and two open
tabs must not start it twice.

**A feature ends `needs_attention`, not `failed`, when quality found something.** The
run continues to closeout either way, so the feature keeps the findings that blocked
it and `finalizeMilestone` refuses while any feature is unfinished. The dashboard
resolves such a feature with **Accept findings & complete**, which records who
accepted it and over which open findings, rather than silently flipping a status.

### 2c. Orchestration — the entry point above milestones

An **orchestration** is one initiative: a conversation with the Orchestrator that
decides which of the project's flows runs, and what happens next. It owns runs the way a
milestone owns features, and `RunState.orchestrationId` is what traces a run back
to the conversation that asked for it.

| Layer | Where |
| --- | --- |
| Models, the decision union, and pure predicates | `@isotopy/core` `orchestration.ts` — `orchestrationStatusFor` maps a decision to the state the conversation is left in, so the status is never assigned by hand at a call site |
| Boundary schema | `server/src/schemas/orchestrator-decision.ts` — one fenced block in, a validated decision or path-aware issues out |
| Persistence | `server/src/repository/orchestration-repository.ts` over `db/orchestrations-table.ts` |
| Lifecycle | `OrchestrationService` — the single writer of the aggregate, as `RunService` is for runs |
| The standing team | `<project>/.isotopy/team.md`, parsed by `server/src/schemas/team-file.ts`; read, seeded, validated and committed by `services/team-service.ts` (`TeamService`); `GET /team` serves it as a `ProjectTeam` |
| Composition | `server/src/domain/rules/team-composition.ts` — a team, one flow name and the project's known agent ids in, a `PipelineDefinition` or path-aware issues out; pure |
| API | `server/src/routes/orchestrations.ts` — start, list, read, approve a team change, stop. There is no message endpoint: the conversation is answered through `POST /runs/:id/messages` like any other parked stage. Keep the prefix in `ui/vite.config.ts`'s proxy list or the browser never reaches it |

**The Orchestrator is an ordinary persona.** Same markdown under
`domain/skills/personas/`, same user-override and project-addendum layering, same
engine adapter. Only two things distinguish it, and both are declared on the stage
rather than hardcoded to a name.

**A stage declares how its output is read.** `StageDefinition.outputProtocol` is
`verdict` (absent, the default — prose plus a `VERDICT:` line) or `decision` (one
fenced `isotopy-orchestrator-decision` block). Under `decision`, `ask_user` drives the
same durable park that `QUESTION:` drives elsewhere, so nothing new was needed in
the workflow — and a turn that produces no valid decision ends `needs_attention`
with the reason recorded, rather than passing quietly. `maxTurns` on the same
definition raises the six-turn question bound for a conversation that is meant to
be long.

**A parked decision stage still records its decision.** Every other stage captures
output only when it finishes; a decision stage captures on the way into a park too,
because the decision to ask *is* the turn's product.

**Stage output is consumed through a seam.** `StageOutputConsumer`
(`services/consumers/stage-output-consumer.ts`) is how an aggregate reacts to a stage's
output. `RunService.captureStageOutput` writes the run read model and the
handoff, then hands the output to each consumer — `MilestonePlanConsumer`,
`CloseoutConsumer`, `OrchestrationService` — instead of branching on `pipelineId`
for each one. A new aggregate registers a consumer; it does not edit the run service.

**A consumer that cannot use the output is what fails the stage.** `consume` returns
`StageOutputRejection | undefined` — the type lives in `domain/rules/stage-context.ts`
beside `EngineStageOutcome`, so the seam and the durable runtime both depend *downward* on
the domain rather than the workflow reaching into services — and `settleStageOutput` in
`workflow/stage-execution.ts`
turns a rejection into `NEEDS_ATTENTION` carrying the consumer's own reason. Three rules
bound it. Only a `PASSED` outcome is downgraded, so a protocol that already spoke —
`interpretDecision` on a `decision` stage — keeps its message, and a crashed stage is never
handed to a consumer. Empty output still reaches the consumers, so *"is this usable"* is
answered by whoever claims the stage rather than by a length check in the run service; a
stage no consumer claims is unaffected. And the closeout separates report errors from
side-effect errors: a report that would not parse fails the stage, while a task-board write
that failed afterwards is recorded on the record and does not.

**A project has one team, and every team run is one of its flows.** `team.md` holds a
`roster` (each role is one agent on the `primary` or `secondary` engine, with an optional
tier, execution policy and `interactive`) and named `flows` — ordered `{ role, step }`
lists. The bundled template (`domain/skills/team/team.md`) has `delivery` and
`discovery`, and is written and committed on the branch the project is on the first time
a team is needed: when an initiative starts, or when a schedule fires a flow. `start_run`
names a `flow` and starts at once; nobody approves it.

**A flow becomes a pipeline at launch, and the run keeps it.** `composeFlowPipeline`
validates the whole file before it composes one flow — every `agent` and `step` against
the project's catalog (which is also what stops the Orchestrator taking a specialist's
step, since `orchestrate` is not a composable step), role and flow ids matching
`/^[a-z0-9-]+$/`, unique roles, at most one step per role in a flow, and the closeout
taken by the Orchestrator alone. It gives every stage an explicit `executionPolicy` so the
quality, delivery and closeout suppression rules apply to a flow exactly as they do to
`full-delivery`. The id guard is not tidiness: a stage id becomes a directory name in
`persistHandoff`. A flow's pipeline id is `flow-<name>`, stable across initiatives, so a
gate preference set on it holds. An invalid `team.md` refuses every team run with its
issues; there is no fallback team.

**The team changes only through an approved proposal.** `propose_team_change` carries the
whole new `team.md`. It is validated when the decision is consumed, so a file that would
not run never reaches the owner. Approval writes it and commits it on the branch the
checkout is on, and — when the initiative has a branch — on its base as well, so the next
initiative runs on it whether or not this one is ever merged. The Orchestrator is then
asked what runs next.

Because a composed pipeline exists in no constant, the run carries it —
`RunState.pipeline` is written only when `findPipeline` cannot resolve the id, and
`pipelineForRun()` is what `buildInput` and `restartRun` resolve through. Built-in
runs persist exactly what they did before.

**One persisted Orchestrator supervises a project.** It is an aggregate, not a
continuously running process. Every run except the orchestration conversation is
attached to the project's single non-stopped Orchestrator, and a run that finds none
**bootstraps** one from its own task rather than being refused — the invariant is
mandatory mediation, not a manual setup step, so a project with no Orchestrator is
never a dead end. `POST /orchestrations` supersedes: it terminates the active record
before starting the new one, which is what lets a project move to a second goal.
Startup reconciles legacy duplicates by retaining the newest `updatedAt`, stopping the
others, and cancelling their non-terminal owned work before durable workers start.
`POST /orchestrations/:id/stop` uses the same termination path as a typed `stop` and
retains history and artifacts. A restart adopts its run into whichever Orchestrator is
active now, so stopping one never strands the work it owned.

**A rejected decision informs the next attempt.** `Orchestration.decisionError`
holds why the last decision would not parse, and it is no longer only something the
status bar shows. `OrchestrationHooks.restartTask` hands `restartRun` a task for the
relaunched stage — the run's frozen `run.task` plus the rejection, rendered by
`renderTaskAfterRejection` — and `renderRunReviewContext` carries the same rejection
into a review. `RunState.task` itself is never rewritten: the record keeps saying what
the run began as, and only the workflow input differs (`InputExtras.task`). There is no
automatic retry; a rejection is terminal for the turn and informative for the next one.

**`start_run` may begin partway through a flow.** The decision's optional
`fromStage` names a role; `seedFromSettledRun` (`domain/rules/run-seeding.ts`) validates
it against the flow's pipeline and carries the settled run's outputs and outcomes for
every stage before it into a **fresh** run, which starts there. The settled run is left
untouched as evidence. When a user answer opens a separate Orchestration conversation,
the source is the newest non-Orchestration run the initiative discussed rather than that
one-stage conversation. Two things are rejected with path-aware issues rather than
started anyway: an id no role has, and a stage the source run never ran — that source is
not always of that flow, and seeding an absent stage would credit a role with
work nobody did. `applySeededStage` marks a carried stage `skipped` with a log line naming
the run it came from — but only when it is still `pending`, which is what keeps a restart's
own upstream statuses intact.

**Three blocked runs in a row stop the loop.** `blockedLaunchRefusal`
(`domain/rules/orchestration-loop.ts`) counts the tail of `Orchestration.turns`:
consecutive `start_run` decisions whose reviewed run ended `needs_attention` or `failed`,
with no user-facing turn between them, plus the decision under consideration. At three it
refuses. It is derived from the turns already stored — no counter is persisted — and a
chain of *successful* runs never counts, so a healthy initiative is never capped.

**A question asked when nothing is running can still be answered.**
`POST /orchestrations/:id/messages` is the initiative's own answer channel, for the case
the run-level one cannot serve: a lifecycle review parks the initiative on the user, but the
run it reviewed is terminal, so there is no `asking` stage to release. `answer` routes to
that stage when one exists — an answer meant for a parked specialist is not a new turn — and
otherwise starts a fresh `orchestration` run whose task is `renderOrchestrationFollowUp`:
the goal context and the project's team, prior run digests, the question, and the answer. The
initiative goes back to `conversing` and the ordinary loop resumes. It does not supersede,
which is what separates it from `POST /orchestrations`.

**A decision that cannot be acted on is never accepted.** `refusalFor` runs at both places
a decision is taken — `consume` for a conversation turn, `recordReview` for a lifecycle
review — and covers the reasons acting would fail: a flow `team.md` does not have or cannot run, a `team.md` change that does not validate, a `fromStage`
that does not validate, the blocked-launch ceiling, and a merge with no branch to merge. A refused decision records
`decisionError` and **no turn**, which is what keeps the loop open: `hasTurnFor` would
otherwise discard the corrected decision of a re-review, and `settle` would find the run
already spoken for. So the recovery is the ordinary one — restart the run, and the rejection
travels into the next prompt. Meanwhile the initiative waits on its owner (`awaiting_user`),
and the rejection is logged at `error`. This applies at all three dead ends: a review leaves
its run without a decision, a conversation turn's decision is refused in `consume`, or an
accepted decision fails to launch. `parkedQuestion` phrases the rejection
as the question, so an answer through `POST /orchestrations/:id/messages` is the other way on. `launch` keeps the same two throws for what the type system
cannot rule out; by then they are unreachable.

**Specialist questions are mediated inside the specialist workflow.** The
`OrchestrationHooks` seam (implemented by `OrchestrationService`) lets
`PipelineWorkflow` request active aggregate context and record a narrowed broker
decision. The workflow executes the Orchestrator persona as
a durable task with the asking run's engine, model, permissions, workspace,
limit handling, cancellation, logs, and usage accounting. `answer_agent` resumes the
same specialist CLI session. `escalate_to_user` uses the existing `asking` state and a
durable wait on the run's `answer` event; accepting the answer moves the stage back to
`running` at once, so the composer is never open while the Orchestrator routes it. That
second step requires `route_to_agent` for the same stage before the specialist resumes.
Only the orchestration pipeline itself asks the user directly, which is what prevents
recursion.

Of the two messages a mediated question produces, only the Orchestrator's rewrite
carries `kind: "question"` — the specialist's raw wording is ordinary chat, because it
never parks the run and may be answered without the user ever seeing it.

`Orchestration.brokerTurns` stores these decisions separately from lifecycle `turns`.
Its context is deliberately narrow: active goal, the project's team, current upstream
outputs, and prior outputs owned by the active Orchestrator. Raw transcripts, logs,
and stopped Orchestrators are excluded. There is no broker queue, secondary workflow
worker, admission lane, or direct-user fallback when the invariant is broken.

### 2d. Schedules — the standing intention between episodes

A **schedule** is a recurring task with a fixed team. The Orchestrator is an episode
handler, not a long-lived supervisor: `terminate()` is one-way, and `ensureActive`
then builds a fresh `Orchestration` for the next episode. What carries intent across
that gap is not the aggregate but the schedule — a persisted record plus an Aiki cron
activation derived from it. What the Orchestrator has come to understand crosses it in
its own small context, `<skills>/orchestrator.context.md`: rewritten whole at a review,
capped, and read when the next episode opens (`TASK-178`).

| Layer | Where |
| --- | --- |
| Model and pure predicates | `@isotopy/core` `schedules.ts` — the record, `scheduleNamesFlow` and `scheduleIsBuiltIn`. Cron is **not** parsed here: core is aliased straight into the browser build |
| Clock | Aiki — each enabled schedule is a cron activation on its project's runtime, reconciled through the `DurableSchedules` seam (`workflow/durable-schedules.ts`, implemented by `WorkflowRuntimeRegistry`) and firing the `isotopy-schedule` workflow (`workflow/schedule-workflow.ts`), whose one task calls `ScheduleService.fire` |
| Timing | `server/src/domain/rules/schedule-timing.ts` over `utils/recurrence.ts` — validation and `nextFireForSchedule` with `cron-parser`, the parser Aiki fires with, so the preview and the clock cannot disagree. The API sends the next fire, so the UI never parses an expression |
| Duties | `AgentCatalog.duties` — the bundled `domain/skills/duties/board-poller.md` and every `agents/<id>/duties/*.md` the project's agents bring, keyed `board-poller` and `<agent>/<duty>`. `ScheduleService.seedDuties` writes each once, switched off, after `scheduleIssues`; one that fails is logged and left out. The project's `builtInSchedules` switch covers all of them |
| Storability | `server/src/domain/rules/schedule-validity.ts` — an unparseable expression, an unknown IANA zone, or a team naming an agent the project's catalog does not hold are refused **when the schedule is saved**. A schedule that cannot fire must not be storable |
| Boundary schema | `server/src/schemas/schedule.ts` — shape only. Validity is checked on the **merged** record, because a patch carrying a cron and no timezone cannot be judged alone |
| Persistence | `JsonRecordRepository<Schedule>` over `SCHEDULES_TABLE`, parsed by `schemas/schedule-persistence.ts` |
| Lifecycle | `ScheduleService` — the single writer of the record, and the one that reconciles its project's activations after every change |
| API | `server/src/routes/schedules.ts` — CRUD plus enable/disable. Keep the prefix in `ui/vite.config.ts`'s proxy list or the browser never reaches it |
| UI | a rail section plus `#/schedules/:id` → `ScheduleDashboard`, fed by `useSchedules` |

**A scheduled task is a prompt, and the flow is optional.** Name a flow of the team and the
schedule starts it; omit one and the prompt goes to `OrchestrationService.start`, which is how the
Orchestrator gets to decide. A prompt-only schedule skips while an Orchestrator is mid-conversation, because
`start` supersedes an active one and `admitRun` cannot see a parked conversation.

**A schedule stores a flow name, not a team.** The team is the project's; a schedule or a
duty only says which of its flows to run. The name is checked against `team.md` when the
schedule is saved and composed at fire time, so a team change reaches every schedule.

**Firing is a check, not a catch.** `admitRun` already refuses a second concurrent run
per project, so a fired schedule that finds one active records a skip and waits for its
next window rather than starting a run it expects to be refused. `fire` also re-checks
that the record is still enabled, still in a registered project and, for a built-in,
allowed by the project's gate — the activation is the clock, the record is the rule.

**The record is the source of truth; the activation is derived.** Aiki never writes a
schedule. `reconcileSchedules` activates one Aiki schedule per enabled record, keeps the
ids Aiki returns, then deactivates every other active one in the project. An activation
carries no reference id of ours: Aiki identifies a schedule by its definition (workflow
and version, input, timetable, overlap policy), and a deactivated schedule keeps it.
Activating the same definition again brings that schedule back, so switching one back
on, or editing it back to an earlier expression, resumes the schedule it had, and an
edit makes a new one. An id of our own would have to change exactly when the definition
does, and Aiki refuses one definition under a second id (`SCHEDULE_CONFLICT`).

**Catch up, never backfill.** With the skip-overlap policy, Aiki fires *one* run for
every window an activation missed — while the machine slept, or the server was down —
so three days asleep owe one run rather than three, and that crash safety now lives in
Aiki's database. A schedule switched off and on again owes nothing: Aiki starts a
reactivated activation from its next occurrence. Cron is parsed in-process — never
`cron`, never `schtasks`, never a second process.

### 3. Workflow state

**File:** `.isotopy/runs/<run-id>/state.json`

```json
{
  "runId": "a1b2c3",
  "taskId": "TASK-001",
  "slug": "dark-mode-toggle",
  "status": "running",
  "currentStage": "implementation",
  "inputRef": "intake/raw-input.md",
  "worktree": {
    "path": ".isotopy/worktrees/a1b2c3",
    "branch": "isotopy/dark-mode-toggle-a1b2c3",
    "baseBranch": "main"
  },
  "stages": {
    "requirements": {
      "status": "passed",
      "startedAt": "2026-06-28T10:00:00Z",
      "completedAt": "2026-06-28T10:05:00Z",
      "attempts": 1,
      "artifacts": ["requirements/requirements.md"]
    },
    "design": {
      "status": "awaiting_approval",
      "startedAt": "2026-06-28T10:05:30Z",
      "attempts": 1,
      "artifacts": ["design/design.md"]
    }
  },
  "gates": {
    "req_gate": { "status": "approved", "approvedBy": "human", "at": "..." }
  },
  "harness": "claude-code",
  "cost": { "inputTokens": 0, "outputTokens": 0, "usd": 0 }
}
```

**Stage statuses:** `pending` | `running` | `passed` | `failed` | `awaiting_approval` | `skipped`

**Run statuses:** `pending` | `running` | `paused` | `completed` | `failed` | `cancelled`

### 4. Event log (audit trail)

**File:** `.isotopy/runs/<run-id>/events.jsonl`

One JSON object per line:

```json
{"ts":"2026-06-28T10:00:01Z","type":"stage.started","stage":"requirements","runId":"a1b2c3"}
{"ts":"2026-06-28T10:05:00Z","type":"stage.completed","stage":"requirements","verdict":"pass"}
{"ts":"2026-06-28T10:05:01Z","type":"gate.awaiting","gate":"req_gate"}
{"ts":"2026-06-28T10:06:00Z","type":"gate.approved","gate":"req_gate","actor":"human"}
```

Enables dashboard live tail and post-run forensics.

---

## Workflow runtime (Aiki)

**Decision (TASK-069, 2026-10-06):** the durable workflow runtime is
[Aiki](https://github.com/aikirun/aiki) — Apache-2.0, TypeScript, durable
execution with its server shipped as a library. Each project embeds one Aiki
server, client and worker in-process, on a SQLite file through Node's built-in `node:sqlite`;
there is no daemon and no network hop. Why Aiki, and what it costs, is the
2026-10-06 entry in [`decisions.md`](decisions.md).

| Need | Aiki capability |
|------|-----------------|
| Long-running agent runs | Durable tasks, replayed by content address (task name + input hash) |
| Human approval gates | Typed workflow events (`gate`, `answer`, `limit`); an event sent before the run waits is held |
| Stage retries | Per-task retry strategy; the default is `never`, so a failing stage fails once |
| Crash recovery | A claimed run whose claim goes stale is re-delivered and replays from its last task |
| Durable timers | Event waits with a timeout survive restart; the limit park uses one |
| Schedules | Cron schedules with timezone and a skip-overlap policy |
| Local-first | In-process server and worker; the SQLite file lives inside `.isotopy/` and travels with the project |

**Layering** (the durable runtime owns the *whole* lifecycle, not one method):

```
┌─────────────────────────────────────────┐
│  Isotopy-owned                          │
│  definitions, agents, artifacts,        │
│  engine adapters, subprocess kill (G4)  │
├─────────────────────────────────────────┤
│  workflow/ (durable runtime)            │
│  WorkflowRuntime embeds Aiki per        │
│  project; pipeline-workflow = the loop, │
│  pipeline-tasks = its work tasks        │
├─────────────────────────────────────────┤
│  .isotopy/aiki.db — Aiki's SoT          │
│  .isotopy/runs.db — the read model      │
└─────────────────────────────────────────┘
```

Each pipeline **stage turn** is a durable task, and every write to the read model
is one too — a small task defined where it is called (`isotopy.stage-awaiting`,
`isotopy.run-completed`, …) — so a replay never repeats one. A `gateAfter` stage parks on its `gate` event and `approveGate` sends it.
Semantic restart (S2) and one-active-run-per-project (S5) are Isotopy-owned on
top (a seeded fresh run, and a project-keyed admission guard). Subprocess-tree
kill on cancel (G4) stays Isotopy-owned; Aiki's cancel stops the run at its next
transition but never interrupts the task in flight.


---

## Agent model

**A stage is engine-backed if and only if it carries a `skill`.** There is no
second agent kind and no separate LLM-API path: every agent is a coding CLI
driven as a subprocess, and a stage without a `skill` is simulated. `pipelineUsesEngine`
keys off that stage field rather than a hardcoded pipeline id, so a new
engine-backed pipeline needs no orchestrator change to get engine validation and
a workspace.

### Engines

`ENGINE_IDS` in [`core/engines.ts`](../packages/core/src/engines.ts) is the roster —
`claude-code`, `cursor`, `codex` — with `claude-code` the default. Each is a CLI
spawned in the run's workspace by an adapter under `server/src/engines/`; Isotopy
does not call model APIs itself, so an engine brings **its own model selection**
and its own auth. A `conversational` engine can resume its session, which is what
lets an agent stop mid-stage and ask a question.

Model choice is a **preset** on one effort ladder (`auto`·`fast`·`balanced`·`deep`·`max`),
resolved per engine to a concrete model-and-effort pair against a roster the
adapters build from the live CLI, the CLI’s own config file, and a bundled list.
Permission modes are `skip` (default, fully autonomous), `autoReview` — the CLI's
own reviewer decides, degrading to `skip` on a build that has none — and
`acceptEdits`. See
[`implementation-notes.md`](./implementation-notes.md) for the adapter quirks and
the legacy-alias migration.

### Personas

What an agent *is* comes from a persona: a Markdown file whose YAML front matter is
its catalog entry (`name`, `title`, `glyph`, `description`) and whose body is the
prose the engine sees. A stage's `stepTask` is the assignment given to that
persona, a file of the same shape (`name`, `description`, and `composable: false`
on the Orchestrator's own three) — identity and assignment are separate, so the
same Developer can be pointed at different work.

**The catalog is the files.** `AgentCatalog` (`services/agent-catalog.ts`) reads
the bundled personas and step tasks under `server/src/domain/skills/`, then what
the project brings: `<project>/.isotopy/agents/<id>/agent.md` and
`<project>/.isotopy/steps/<id>.md`. A project entry with a bundled id replaces it.
That merged catalog is what the Orchestrator is told it can choose from and what
`composeFlowPipeline` and `teamIssues` accept — both take the known ids as a
parameter, so the pure rules never read the disk. A file that does not parse, or
whose `name` is not its own id, is left out and reported once on the operator
channel; the rest of the catalog survives it. The pure merge lives in
`domain/rules/agent-catalog.ts`; the `architect` and `tester` personas are
generated from this document and `testing.md`.

**A persona still layers:** its base is the project's `agent.md`, else the
user-level override, else the bundled file; then the agent's reference library, the
project addendum and the role's notes follow it. Nothing is ever seeded to disk.

**An agent carries a reference library** (`TASK-198`): `agents/<id>/knowledge/*.md`,
each with a `description` in its front matter. The composed persona *lists* each file
by absolute path and description under `## Your reference library` and tells the
agent to read what the step needs; the text is never pasted in. A folder holding only
`knowledge/` gives a bundled agent a library without replacing it. A file whose front
matter does not parse is still listed, without a description, and the stage's log says
why.

**The browser reads the catalog from `GET /agents`** (`routes/agents.ts`, kept in
`ui/vite.config.ts`'s proxy list): every agent and every composable step for the
requested project, each with its origin. `useAgentCatalog` owns it in `App` and
reloads it whenever Setup opens; Setup → Agents lists it, and the home strip and
the gate cards name a stage's agent from it.

### Stage policy

`executionPolicy` (`standard`, `quality`, `delivery`, `closeout`) decides what a
stage's outcome does to the rest of the run, rather than branching on stage names.
A blocking quality verdict continues through quality evidence and closeout while
suppressing release and deploy; an engine failure suppresses everything except
closeout.

**Blind review rule:** a reviewing agent receives the task description, the
artifacts, and `git diff` — not the implementing agent's logs.

---

## Artifact storage strategy

### Where a project's data lives

A **project** is a directory that owns its own `.isotopy/`, the way a repository
owns its `.git/`. History travels with the code and is isolated by construction.
Nothing is anchored to the Isotopy checkout: `paths.ts` exports a `ProjectPaths`
value (`id`, `root`, `dataDir`) that callers receive, and `REPO_ROOT` survives
only for loading the tool's own `.env`.

| Location | Holds | Scope |
|----------|-------|-------|
| `<project>/.isotopy/runs/<run-id>/` | `state.json`, `events.jsonl`, per-stage `handoff.md`, `closeout/closeout.{json,md}` | One project |
| `<project>/.isotopy/runs/<run-id>/artifacts/` | What a stage's checks produce — reports, screenshots, traces — named in every team stage's prompt | One project |
| `<project>/.isotopy/agents/<id>/agent.md` | An agent the project brings, or its replacement for a bundled one | One project |
| `<project>/.isotopy/agents/<id>/knowledge/*.md` | The agent's reference library, listed in its prompt by path | One project |
| `<project>/.isotopy/agents/<id>/duties/*.md` | Recurring work the agent brings, seeded once as a disabled schedule | One project |
| `<project>/.isotopy/steps/<id>.md` | A step task the project brings, or its replacement for a bundled one | One project |
| `<project>/.isotopy/skills/<id>.project.md` | Persona **addendum** — project tweaks only | One project |
| `<project>/.isotopy/skills/<id>.notes.md` | What the role learned in this project (`TASK-113`); never leaves it | One project |
| `<project>/.isotopy/.gitignore` | Ignores everything Isotopy writes there, and lets git see `agents/` and `steps/`, which the owner authors | One project |
| `~/.isotopy/projects.json` | Known projects (paths + metadata) and the active one | User |
| `~/.isotopy/settings.json` | Engine connection modes and **API keys**, plus project preferences (engine, model, permission mode, pipeline, disabled stages), `defaults` + per-project overrides, mode `0600` | User |
| `~/.isotopy/skills/<id>.md` | User-level persona override of the bundled default | User |
| `~/.isotopy/home/runs/<run-id>/workspace/` | Scratch working folder — **home runs only** | User |
| `~/.isotopy/home/` | Data root of the **home** project — the fallback when no project is selected | User |

**A run works in its project's folder.** The working directory is derived, never
requested: `resolveWorkspace(paths, runId)` returns the project root, or — for
the home project, which has no code of its own — a scratch
`runs/<run-id>/workspace/` used by that run alone. A client cannot name the
directory an agent runs in; it selects a *project*, and the project's root is
fixed when it is registered. Run artifacts always stay in the per-run folder
under `.isotopy/`, which git ignores except for the agents the owner authors.

**An initiative works on a branch of its own.** `RunService.startRunWith` asks
`OrchestrationService.enterBranch` before the change baseline of every engine run an
initiative owns, except the Orchestrator's own conversation. The first one cuts
`isotopy/<orchestration-id>` from the branch checked out and records it, name and base, on
the orchestration and the run; later ones check it out again. It refuses to cut from a branch
that is itself an initiative's, which only a failed switch back leaves checked out. A project
that is not a repository root, a detached HEAD or a repository with no commit gets no branch,
and its runs work where they are. Every team stage on a branch is told it and to commit its
own work there (`buildCommitRule`); without a branch, no stage is told to commit. Every ending
goes through `OrchestrationService.end`: it aborts what still runs, then `stop` with
`merge: true` hands over to `InitiativeRelease`. With an `origin` it starts a release run
(`RELEASE_PIPELINE`): the deterministic `preview` stage deploys the preview target if one is
configured. Then a Release Manager stage, told by `buildReleaseRule` that it may push this
one branch, opens the PR with the project's own tooling, runs the project's CI once (the
workflow the PR started, or an on-demand one it starts itself) and waits for it through an
`isotopy-wait` block, or reports `ci: "none"` when the project has no CI. It then merges,
reporting through an `isotopy-pull-request` block that
`PullRequestConsumer` records as `run.pullRequest`. Red CI is a `FAIL` the review sends back
as a fix run. A merged release is not reviewed; `settle` stops the initiative with the PR's
URL. Without an `origin`, `InitiativeBranches` switches to the base and merges `--no-ff`,
deleting the branch, logging why on the run, and a merge git refuses parks the initiative on
its owner with git's reason. Any other ending (a `stop` without merge, the owner's Stop, a
superseded initiative) switches back to the base and keeps the branch. A restarted run works
on whatever is checked out. Isotopy's own git calls go through `runSubprocess` with argument
arrays (`utils/git.ts`).

**Secrets never enter a project folder.** `<project>/.isotopy/` sits in the user's
git working tree, so credentials live only in the user-level store, keyed by
project id, with user-level defaults a new project inherits until it overrides
them.

**Skills layer rather than replace:** bundled Markdown persona
(`domain/skills/personas/<id>.md`) → user-level override → project agent →
project addendum appended. The build copies bundled persona and step-task Markdown into `dist`;
nothing is written to user or project data on read, so improvements to a
bundled persona keep reaching every project.

**Resolving the active project:** the registry names one, and any request may
override it with an `X-Isotopy-Project` header. Run-scoped routes (`/runs/:id/...`)
need no project — run ids are globally unique, which is also why SSE works
without a header.

`ISOTOPY_HOME` overrides the home project's data directory and `ISOTOPY_USER_HOME` the
user-level root; both exist so tests get isolated roots.

---

## Local dashboard architecture

```
┌──────────────────────────────────────────────────┐
│  React/Vite SPA (localhost:5173 in dev)          │
│  - Pipeline row + stage focus panel              │
│  - Run history, project switcher, setup          │
│  Vite proxies /runs /projects /settings          │
│  /engines /fs /health to the API                │
├──────────────────────────────────────────────────┤
│  REST + SSE API (Hono, localhost:9477)           │
│  Runs:                                           │
│  - GET /runs, POST /runs, GET /runs/:id          │
│  - POST /runs/:id/gates/:stageId/approve         │
│  - POST /runs/:id/abort, /runs/:id/restart       │
│  - GET /runs/:id/files, /runs/:id/files/content  │
│  - GET /runs/:id/events (SSE)                    │
│  Projects / settings / engines / fs:             │
│  - GET|POST /projects, DELETE /projects/:id      │
│  - POST /projects/:id/activate                   │
│  - GET /settings, PUT /settings/preferences      │
│  - PUT /settings/engines/:id                     │
│  - GET /engines/:id/status|models                │
│  - POST /engines/:id/install|login               │
│  - GET /fs/dirs, GET /health                     │
├──────────────────────────────────────────────────┤
│  RunService (durable Aiki runtime)               │
│  + per-project SQLite read model                 │
└──────────────────────────────────────────────────┘
```

Every request carries an `X-Isotopy-Project` header identifying the active project; the server falls back to its own active project when it is absent. Both processes read the same repo-root `.env`, so ports are configured once (`ISOTOPY_PORT`, `ISOTOPY_UI_PORT`). There is no external database — Aiki owns `.isotopy/aiki.db`, and Isotopy's run/event/milestone/orchestration tables live in `.isotopy/runs.db`. The frontend side of this picture is [`architecture-ui.md`](./architecture-ui.md).

**Packaging note:** MVP uses local server + Web UI. A future Tauri desktop app can wrap the same Hono API and Vite SPA without changing orchestrator design.

---

## Open decisions

| Decision | Recommendation | Rationale |
|----------|----------------|-----------|
| Language | TypeScript | Single codebase for CLI, API, UI |
| Runtime | Node.js | Mature ecosystem for subprocess, git, SSE |
| Monorepo / package manager | pnpm workspaces | Fast, strict, good for monorepos |
| CLI framework | Not taken — the app is server + Web UI | No CLI package shipped; `pnpm dev` starts both processes |
| API framework | Hono | Compact, typed, good SSE support |
| UI | React + Vite | Fast dev, aligns with dashboard needs |
| Persistence | SQLite (`node:sqlite`) in `<project>/.isotopy/` | Sole run store behind a layered repository; no server, no native build |
| Desktop packaging | Defer (Tauri later) | Server + Web UI sufficient; Tauri can wrap same stack |
| LLM abstraction | None — engines are coding CLIs | Isotopy spawns `claude`/`cursor`/`codex`; each brings its own model and auth |
| Worktree isolation | Not taken — agents run in `ctx.cwd` | Never built; a run works the project directory directly |
| Commit specs automatically | Opt-in on gate approve | Keeps git clean |
| Workflow runtime | Aiki (`node:sqlite`, in-process) | Durable execution, events, retries, crash recovery, cron; embedded file DB, no server |
| E2E runner | Playwright | Industry standard; test agents; trace on failure |
| Deploy model | Adapter-based subprocess/CLI | Platform-agnostic; preview default |
| Fallback (not taken) | Custom engine on the same `node:sqlite` substrate | Same capabilities behind the repository seam if the runtime hadn't embedded |
