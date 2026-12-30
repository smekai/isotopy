# Decision Log

**High-level direction only.** An entry earns its place here if getting it wrong
later would be expensive — where data lives, what owns a boundary, what the
runtime is, what the product refuses to do. Newest first.

This is not a changelog and not a notebook. Three things belong elsewhere:

- *How* something works, and platform or CLI quirks → [`implementation-notes.md`](./implementation-notes.md)
- Structure and conventions of a tier → [`architecture.md`](./architecture.md), [`architecture-ui.md`](./architecture-ui.md)
- What a task did → its entry in `.tasks/DONE.md`

When a later decision supersedes an earlier one, they are **merged into the
survivor** rather than left as a pair to reconcile.

---

## 2026-12-30 — The shared code standard applies, with old findings frozen

**Context:** the user's projects now share one standard, `docs/AI_CODE_STANDARD.md`, whose
checks fail the lint. Isotopy had 317 findings against it.

**Decision:** the rules are errors for new code from day one. What was already there is
frozen per file, in `eslint-suppressions.json` and `code-standard-baseline.json`, and those
counts only go down. Two rules of this repository stand against the standard: absent and
`undefined` stay one state (2026-07-29), and short functions that return `CSSProperties`
stay, because A6 asks for named style builders. The limits are in the Architect skill of
this repository, not in the shared block, so the shipped Architect persona is unchanged.

**Rejected:** fixing everything at once, a large change to a working product with nothing
for its users; and warnings instead of errors, which nobody would read.

---

## 2026-11-18 — Production is checked by an agent that only reads, and rolled back by redeploying an earlier commit

**Context:** after a production deploy Isotopy only polled a health URL. On ShareTravel that URL
answered ok for months while the messaging service crash-looped and `/account` rendered garbage
after a second visit. The only rollback aid was `rollbackNotes`, free text nothing read.
(TASK-228.)

**Decision:** a production target may set `verification.instructions`. A deploy that passes its
health check then starts an internal **Production check** run: the QA Engineer, read only,
against the live URL, ending in a verdict. A target may set `rollback`, a command that redeploys
the commit in `ISOTOPY_ROLLBACK_REF`; the deploy command reports what went live with
`ISOTOPY_DEPLOY_REF`. Isotopy proposes the commit that was live before the latest release, and
only the owner's typed `ROLLBACK PRODUCTION` runs it. `rollbackNotes` is removed; files that
still carry it load without it.

**Rejected:** a rollback by revert commit — it rewrites history the owner reads and needs a
second release to land, where redeploying a known-good commit is one step and `main` is fixed
forward afterwards. An automatic rollback on a failed check — a check can be wrong, and putting
an older build on a live product is the owner's call. A check that may write, e.g. sign up a
throwaway user — production data belongs to real people.

---

## 2026-10-29 — One team per project, in team.md, changed only by an approved proposal

**Context:** the Orchestrator composed a team for every initiative (`propose_team`), the owner
approved it, and it lived on that orchestration alone (`approvedTeam`, `composedPipeline`, a
generation number when a review re-composed it). On ShareTravel this meant a different team
each time and an approval before almost every run. Schedules and duties pinned teams of their
own. Nothing a project could read, version or edit said who its team was. (TASK-208, epic
TASK-206.)

**Decision:** a project has one team, in `<project>/.isotopy/team.md` — a `roster` of roles
(agent, engine, tier, policy) and named `flows` of `{ role, step }`. A project without one gets
the bundled template (`delivery`, `discovery`), committed on the branch it is on the first time
a team is needed. `start_run` names a flow and runs it without approval. `propose_team` is
replaced by `propose_team_change`, which carries the whole new file; the owner approves it
once, Isotopy writes and commits it on the checkout's branch and on the initiative's base, and
it holds for every later initiative. Schedules and duties name a flow. An invalid `team.md`
refuses team runs with its issues. Removed with it: `approvedTeam`, `composedPipeline`, team
generations and the re-composition path, per-role tier edits at approval, and the pinned team
on schedules and duties. Orchestrations stored with a `propose_team` turn no longer parse and
are skipped, as the 2026-07-23 entry allows before 1.0.

**It also retires per-run composition (2026-08-19, TASK-150).** That answer let a review propose a
new team when a run needed another shape, approved only when the composition differed, and
numbered the generations so runs stayed attributable. The need it met — TASK-141's run 3 carrying a
five-role team to fix one function — is now met by flows: a continuation picks the flow that fits,
and `fromStage` runs only the tail. A flow's pipeline id is `flow-<name>`, so runs of one flow are
attributable across initiatives without a generation.

**Rejected:** a default team with per-initiative edits. It keeps the approval on every
initiative that edits it, so the owner keeps approving the same team with one role changed,
and it leaves two sources of truth — the default and whatever this initiative did to it — that
a review, a schedule and the UI must each reconcile. One file, changed deliberately, is what a
real team is.

**Not yet:** the Home composer's fixed pipelines (`pm-dev-test`, `full-delivery`, `solo`)
still start direct runs, and Setup's gates list those pipelines rather than the team's flows.
Both move to the team in `TASK-214` rather than doubling this change.

---

## 2026-10-29 — An agent can wait: durable deferred checks, not a polling loop per integration

**Context:** TASK-210 first waited for CI with `gh pr checks` polled from inside Isotopy. The owner
rejected it on 2026-10-28: `gh` is not on every machine, and waiting is a general need — CI, a
deployment going live, a job someone else runs — not a GitHub feature.

**Decision:** any team stage may end its turn with an `isotopy-wait` block naming what it waits
for, an optional check command, attempts, an interval and a backoff (`fixed`, `linear`,
`exponential`, with a ceiling and an overall timeout). Isotopy sleeps durably inside the pipeline
workflow, runs the check as an argument array in the project root, and wakes the same agent in its
own session — on its stage's engine — with the last check's output. Exit 0 ends the wait early.
Isotopy never interprets what the check means; the agent does, once woken. Interval, attempts,
total time, check duration and waits per stage are capped at the boundary. The run reads
`waiting` meanwhile and keeps its admission.

**Why the check does not widen what an agent may do:** the agent could run the same command in its
own session. The wait only moves the sleeping out of an engine session, where it would burn tokens
and die with a restart.

**Rejected: a cron schedule that polls.** Cron starts work; it does not resume a run in flight.
**Rejected: an integration per forge** (`gh`, `glab`, Azure). Each would be one more CLI Isotopy
depends on and one more code path; the agent already knows which tool the project uses.
**Rejected: waking the agent on every attempt.** It would spend an engine turn per poll; a check
command costs nothing.

---

## 2026-10-27 — An initiative works on its own branch and leaves through a pull request

*Supersedes and absorbs the 2026-10-15 entry "An initiative works on its own branch, and the
Orchestrator decides the merge", whose "Isotopy never pushes" no longer holds.*

**Context:** in `TASK-157` neither team committed anything, QA left reports and test output at
the arcade's root, and both targets ended as untracked changes over the baseline. An
unattended stretch with no commits has no history to evolve, and every run after the first
started on a dirty tree (`TASK-185`). ShareTravel, the next dogfood, is a product in
production, where work cannot land on the branch it deploys from. The first answer (2026-10-15)
merged the branch locally with `--no-ff`; on ShareTravel that put 35 unreviewed commits on the
fork's `main` with no CI having seen them (`TASK-210`).

**Decision, with the owner:** each initiative works on a branch of its own, each stage commits
its own work there, and the Orchestrator decides at the end whether the branch ships or the
work goes on. Shipping means a pull request whenever the repository can have one.

- **Isotopy owns the branch.** The first team run of an initiative cuts
  `isotopy/<orchestration>` from the checked-out branch; later runs check it out again. Every
  ending other than a merge (`stop` without it, the owner's Stop, a superseded initiative)
  aborts what is still running, then switches back to the base and keeps the branch for the
  owner.
- **`stop` with `merge: true` releases through a pull request.** When the repository has an
  `origin`, Isotopy starts a release run (revised 2026-10-29). The run deploys the project's
  `preview` target first, when one is configured. A Release Manager then:
  - pushes the branch;
  - opens the PR, or updates the open one, with whatever the machine has (`gh`, `glab`, the
    forge's API). The body carries the closeout and the per-category table of lines changed;
  - runs the project's CI once, with an `isotopy-wait` block for the run (2026-10-29, "An agent
    can wait"). Nothing is pushed before the release, so this is the one CI run an initiative
    pays for: a workflow on pull requests starts with the PR, an on-demand one the Release
    Manager starts on the branch;
  - on green, or when the project has no CI, merges the PR and fast-forwards the local base.

  **CI is optional (revised 2026-11-10, `TASK-222`).** A project with no CI for the branch
  merges on the team's own gates, the review on the secondary engine and the Tester's
  verification, and the release reports `ci: "none"`. Rejected: requiring CI, which on a fork
  with Actions off left the release waiting out its six hours and merging nothing.

  It reports the URL, the CI result and the merge commit in an `isotopy-pull-request` block. The
  Orchestrator's merge decision is the review the PR needed.
- **Red CI goes back as a fix run.** The Release Manager reports the failing checks and their
  log tails with `VERDICT: FAIL`, and the run settles `needs_attention`; the Orchestrator's review sends them to
  the implementing role exactly as a review FAIL does (2026-10-15, "A finding goes back to the
  Developer as a new run"). The PR stays open and collects the fix commits; the next `merge`
  pushes them and waits again. A `merge` straight after red CI is refused.
- **No `origin` keeps the local merge.** That is a different repository, not a second path for
  the same one: `--no-ff` into the base and delete the branch,
  and a merge git refuses parks the initiative on its owner with git's reason. The run log says
  which happened and why.
- **Only the release stage pushes, and only its branch.** Every other stage keeps "Do not
  push" in its commit rule; the Release Manager's rule names the one branch it may push and
  says it merges only through the pull request. Production deploy
  stays the owner's `POST /automation/deploy/production`; staging is configured as the preview
  target, and there is no third target.
- **An initiative branch is never a base.** When a switch back could not happen (a dirty tree
  is enough) the checkout stays on the old branch, and a new initiative cut from it would merge
  into it. Isotopy refuses to start that run and says which branch to leave.
- **The agent owns the commits.** Every team stage working on an initiative's branch is told
  to commit what it changed there before handing off, to leave out what was already
  uncommitted, and to fix a failing hook rather than bypass it. It writes what its checks
  produce under `.isotopy/runs/<run>/artifacts/`, which git ignores.
- **Where git has nothing to say, Isotopy stays out.** A folder that is not a repository root
  (including one nested inside another repository), a detached HEAD and a repository with no
  commit get no branch; their runs work where they are, as before, and no stage is told to
  commit, since nothing would merge those commits anywhere. A restarted run works on whatever
  is checked out.

**Rejected: Isotopy commits a run's changes when it settles.** A hook that fails would have
nobody to fix it, a file holding both the owner's uncommitted edits and the agent's could not
be split, and every message would be mechanical. Isotopy's own board writes at closeout are
the exception, decided on 2026-10-22. **Rejected: a worktree per initiative.**
Isotopy starts the product and keeps its data from the project root, so the preview would
show the base, not the work. **Rejected: Isotopy pushes and calls `gh` itself** (the first version of `TASK-210`). `gh` is
not on every machine, and each forge would be one more CLI Isotopy depends on; the release
needs judgement anyway: writing the description and reading a red log. The agent picks the tool;
Isotopy keeps the branch boundary in the rule and the durable wait. **Rejected: polling CI from
a cron schedule.** Cron starts work; it does not resume a run that is waiting.
**Rejected: keeping the local merge as an option beside the PR.** One repository, one way out;
the local merge exists only where no PR can.

---

## 2026-10-27 — A stage runs on the primary or the secondary engine, and a reviewer judges in isolation

**Context:** the Standing team epic (`TASK-206`). On ShareTravel one engine ran every run
(`run.engine`, set once), and the reviewer read the Developer's full handoff, so a review was the
same model re-reading its own account of its own work.

**Decision:**

- **Two named slots, not a free engine per role.** A project chooses a `primaryEngine` and an
  optional `secondaryEngine`; a role or stage says `engine: "primary" | "secondary"`. A role
  that named an engine id directly would bake one machine's installs into a team: the same
  team must run on a machine with Codex and one with only Claude Code. The run records the
  resolved engine id and pinned model on each stage, so history does not change when settings
  do. A pinned model belongs to its engine and never reaches a stage on the other. With no
  secondary configured, a secondary stage runs on the primary and its log says so. Every engine
  a run will use is checked before it starts — installed, and logged in unless it connects with
  an API key — so a run never stalls halfway on an engine that cannot run. A project never holds
  the same engine in both slots: promoting the secondary to primary clears the secondary. A limit parks only the stage that hit it; switching engines moves
  that stage and the pending stages on the same engine.
- **An isolated reviewer sees the task, the plan and the diff.** A stage with
  `context: "isolated"` receives the task, the output of the plan stage (`plan-feature`), and the
  initiative branch with its base so it runs `git diff <base>...<branch>` itself. It does not
  receive the Developer's handoff or any other implementation-side report. The plan stays
  visible because it states what was agreed and the acceptance criteria; without it the
  reviewer judges against its own guess at the scope. `review-implementation` defaults to the
  secondary engine and to isolation, in the bundled pipeline and in every composed team.
- **The Orchestrator may grant the handoffs for one run.** `start_run` carries
  `reviewContext: { context: "handoffs", rationale }`; the rationale is logged on each isolated
  stage it opens. It exists for a fix run whose reviewer must know why the last review failed. An isolated stage
  whose grant differs from the run it is restarted from starts cold instead of resuming: a
  resumed session would keep handoffs that were revoked, or skip the prompt that carries newly
  granted ones.

**Rejected:** a per-role free engine id (above), and hiding the plan as well — a reviewer with
only the task and the diff re-litigates scope the owner already approved.

---

## 2026-10-22 — A closeout files only what the initiative will not do, and commits what it files

**Context:** dogfooding on ShareTravel, initiative `bdd1c288` ended two runs of one feature with
33 follow-up tasks written to `.tasks/BACKLOG.md` (`TASK-108`…`140`, down to a P4 "move an
import"). Most were the feature's own open work — gateway tests, a formatting hunk — which the
next run was about to do anyway. The server wrote them after the closeout agent's own commit, so
none was committed, and the next brief told every role to keep off `.tasks` as "someone else's
uncommitted edits".

**Decision:**

- **A blocking finding is carried, not filed.** On a run that belongs to an initiative, a
  follow-up task is filed only when its finding is `non_blocking` or the task carries an
  `assignee`. A blocking finding is by the closeout's own definition work the goal still needs;
  the review reads it from the closeout and names it in the next run's `task`, which is where the
  team will meet it. An assignee keeps a blocking task on the board because it is a call only
  the owner can make, and nothing in a run would make it. The rule rides fields the closeout
  already carries, so the closeout and review assignments say it and nothing new is parsed. A
  run with no initiative files every task, as before.
- **Isotopy commits its own board writes.** When the run works on an initiative's branch and the
  closeout created or moved a task, Isotopy stages `.tasks` and commits it there with a message
  naming the tasks, through the project's own hooks — ShareTravel's pre-commit hook bumps its
  version, and that bump lands in the same commit. Isotopy commits only what it wrote: before
  touching the board it checks that the checkout is on the initiative's branch, that nothing is
  staged and that `.tasks` is clean, because `git commit` records the whole index. If any of
  that fails, or a hook refuses, the reason is recorded on the closeout and the edits stay
  uncommitted rather than ship someone else's half-done work. This is the one exception to the branch decision's
  "the agent owns the commits": those are the server's writes, made after the agent handed off,
  and no agent is left to commit them.

**Rejected: let the agent decide scope through a new task field.** It adds a field to a strict
contract for a judgement severity already makes. **Rejected: file everything and let the review
close the duplicates.** The board would churn twice for every finding, and the next brief would
still be reading tasks the run is about to do. **Rejected: commit the board edits with the
agent's next commit.** The closeout is the run's last stage; the next commit is another run's,
which would be told to leave them alone.

---

## 2026-10-22 — A review that cannot be read gets one repair turn before it waits on the owner

**Context:** run `693e1716`'s review said in prose "starting another run from implementation"
but carried no `isotopy-orchestrator-decision` block, so the initiative parked on its owner for a
formatting slip. The only record of what the Orchestrator wrote was a `stage.log` event cut at
1000 characters.

**Decision:** when the review turn succeeds but a block it owes is missing or invalid, the
Orchestrator is asked once more — in its own session, or with its assignment and answer replayed
on a CLI that cannot resume — for only the blocks named, with the validation issues quoted. The
repair is read before the original answer, so a corrected block wins and a block that was
already fine still counts. Only when the repair cannot be read either does the initiative park on
its owner, as before. Both answers are kept whole under `.isotopy/runs/<run>/review-run/`
(`output.md`, `repair.md`). A decision that parses but cannot be acted on is not repaired: that
is a judgement the owner's answer corrects, not a slip.

**Rejected: retry until a block parses.** A model that cannot produce the block twice is not
helped by a third ask, and each turn costs the owner money.

---

## 2026-10-15 — An initiative's changes ride the project stream

**Context:** the server changes an initiative where no run event announces it. A decision acted
on once its run has completed — a stop, a launch it refused, a merge git turned down — lands after
that run's `run.completed`. The UI guessed when to refetch from the run summaries it was already
hearing, so it asked too early for those changes and then never again: a stopped initiative went on
showing as running. The component tests could not hear the change either, and read
`GET /orchestrations/:id` every 10 ms for up to 10 s until it showed.

**Decision:** `OrchestrationService` publishes a copy of an initiative every time it stores one —
from `persist`, the one place an initiative is written, once the write has landed, so a listener
never sees a state a restart would lose. The project stream (`GET /runs/events?project=`) carries it
as `orchestration.updated` beside `run.summary`. The UI loads the initiatives once and merges every
update after that, through the same subscribe-then-load path as the run list; both listeners share
one connection per project. The component tests wait for the frame instead of reading again. The
payload is the whole initiative: it changes a few times per run, where the reason the summary
channel stays small is the log line, which still does not ride it.

**Rejected: a sibling `/orchestrations/events` channel.** Each open tab would hold a third
connection for as long as it is open, against a browser's six per origin, to carry something that
changes a few times per run. **Rejected: a "changed" ping that the UI answers with a refetch.** It
keeps a round trip and the race between the ping and the read for every change, to save bytes
nobody is short of. **Rejected: a finer refresh key derived from runs.** No run event follows the
changes that were missed, so no key built from runs can see them. **Rejected: `RunService` as the
publisher.** It would make the run read model know what an initiative is; each service publishes
what it owns, and the route joins them.

---

## 2026-10-15 — A finding goes back to the Developer as a new run, not a loop inside one

**Context:** in `TASK-157` a reviewer and QA failed the arcade on a one-line README fix while
every functional check passed. The pipeline has no route from a blocking finding back to
`implementation`, and the product brief promised "fix loops" without saying where they live
(`TASK-183`).

**Decision:** the loop is the Orchestrator's. A quality FAIL settles the run as
`needs_attention`; the review reads the findings and, when the implementing role can fix them,
answers `start_run` with `fromStage` set to that role and a task that names the findings. The
approved team starts there without asking the owner, seeded with the earlier roles' output, and
the reviewing roles check the fix. `blockedLaunchRefusal` ends a streak of fix runs that clear
nothing. Every fix is a run of its own in the history, restartable like any other.

**Rejected: one bounded return to `implementation` inside the run.** It would fix every finding,
including the ones the Orchestrator would judge not worth a run, and a stage would run twice
inside one run, which the run view, the stage records and the change baseline all assume
never happens. It also changes the shape of the Aiki workflow, so it would have to ship as a
new workflow version with the old one still registered.

---

## 2026-10-14 — Isotopy runs on the user's own sign-in, and never holds it

**Context:** the pitch says Isotopy never calls a model API and runs on the CLI subscription
the user already pays for. The Mastra comparison found that Anthropic's Agent SDK overview bars
third-party developers, unless approved, from offering claude.ai login or rate limits for their
products, and sends them to API keys. Isotopy does not embed that SDK. Each engine adapter spawns
the `claude`, `codex` or Cursor `agent` binary the user installed: in subscription mode with the
login that binary already holds, in API-key mode with a key the user stored in Setup. This entry
records the vendors' terms as published on this date, before launch copy leans on the
subscription.

**What the terms say.** *Anthropic:* Claude Code's legal page keeps subscription OAuth for
subscribers' ordinary use of Claude Code and Anthropic's own apps. It bars a third-party
developer from offering claude.ai login in its own app, from routing requests through Free, Pro
or Max credentials on its users' behalf, and from collecting, storing or intermediating claude.ai
credentials or session tokens; sign-in must finish in Anthropic's own flow. The same page says
none of this stops an end user signing in to the unmodified binary with their own subscription,
even where a platform hosts Claude Code, provided nobody else pays for, resells or intermediates
the usage. The Help Center (updated 7 October 2026) says `claude -p`, the Agent SDK and
third-party apps still draw on subscription limits; that is the explicit permission the consumer
terms' ban on automated access defers to. Pro and Max limits assume ordinary, individual use.
*OpenAI:* `codex exec` reuses the CLI's saved ChatGPT sign-in. The Codex docs recommend an API
key for automation and call plan sign-in in CI an advanced path, and OpenAI runs Sign in with
ChatGPT, through which listed third-party and open-source apps spend a user's plan. The terms of
use forbid sharing an account and programmatically extracting output; `codex exec` is OpenAI's
own non-interactive interface, so we read it as outside that clause. *Cursor:* the CLI docs
recommend an API key for scripts and CI and say nothing either way about the browser login in a
script. The terms (3 September 2026) forbid scraping and renting or selling the service, and
have no automation clause.

**Decision: the claim is compatible with all three vendors' terms as published, and it rests on
who signs in, not on avoiding the SDK.** Anthropic's headless page calls `claude -p` the Agent SDK's command-line
form, and the SDK starts the same binary, so "we never embed the SDK" carries nothing. What
carries the claim is that Isotopy is not the party the restrictions name: its publisher runs no
service, has no users on whose behalf to route a request, offers no login and never sees a
credential. The user installs the vendor's CLI, signs in through the vendor's flow and runs
Isotopy on their own machine for their own work, under their own agreement with the vendor.

**Decision: what Isotopy refuses to do, so that stays true.** It never shows a login of its own,
never accepts a subscription token (`claude setup-token` output, `~/.codex/auth.json`) and never
reads, copies or forwards a CLI's credential store. It may start the CLI's own login command, as
Setup does with `agent login`, because sign-in then finishes in the vendor's flow. It never
patches the CLI or removes one of its sign-in methods. It never pays for, resells or meters model
usage. It is never hosted on one person's subscription for anyone else: a hosted or shared
Isotopy runs on each user's own key or each user's own sign-in. API-key mode stays a key the
user owns, stored on their machine and billed to them, which Anthropic's page allows.

**Decision: what launch copy may say.** *May:* Isotopy never calls a model API itself; it runs
the Claude Code, Codex or Cursor CLI you already use, signed in with your own account, and its
work counts against your plan's limits like any other session; there is no Isotopy bill and no
API key is needed. "Runs Claude Code" in plain text. On Max and Team, API-key mode can spend the
monthly API credits those plans now include. *May not:* "free", "unlimited" or "no extra cost"
without "within your plan's limits"; "sign in with Claude", ChatGPT or Cursor; a vendor's name
or logo in Isotopy's own name, logo or feature names, or anything that suggests a partnership;
"approved by" or "compliant with" a vendor; "the only tool that runs on your subscription",
because every §8 multiplexer and Mastra's Claude Code wrapper run the same way.

**What remains uncertain.** Anthropic's policy moved five times this year: subscription tokens
refused outside its own apps (January), third-party harnesses moved to paid extra usage (April),
a separate Agent SDK credit announced (May) and paused (June), subscription limits confirmed for
`claude -p` and third-party apps (October). The SDK overview's "rate limits for their products"
can still be read against any product that drives `claude -p` on a plan, enforcement may come
without notice, and nothing defines "ordinary, individual use": unattended scheduled runs are
where Isotopy is most exposed. The headless docs also say `--bare`, which never reads the
subscription login, will become the default for `-p`; subscription mode then needs an opt-out
the CLI may not offer. OpenAI and Cursor prefer API keys for automation without forbidding the
alternative. **What would settle it** is a written answer from Anthropic's sales contact, which
the legal page names for exactly this question, and the same question to OpenAI and Cursor: may
a local open-source tool run the user's own signed-in CLI non-interactively, on a schedule, for
that user's own projects? Until then, copy uses the qualified wording above.

**Rejected: resting the claim on "we never embed the SDK"** — Anthropic draws no line between
the SDK and `claude -p`, and Mastra's wrapper, run on its user's own login, stands where we do.
**Rejected: API-key-only engines** — gives up the cost argument for a risk the vendors' current
pages allow, when API-key mode is already there for anyone who wants it. **Rejected: a sign-in of
our own** (claude.ai login, a Sign in with ChatGPT client) — the first is what Anthropic forbids,
the second makes Isotopy a registered client that holds tokens, and spawning the user's CLI needs
neither. **Rejected: "free" as the headline** — the plan's limits are the price, and a run past
them stops or bills extra usage.

---

## 2026-10-11 — An agent is a file whose front matter is its catalog entry

**Context:** who may be on a team was decided by three lists in code — `PERSONA_CATALOG` and
`STEP_TASK_CATALOG` on the server, `AGENTS` in core — so a project could not add a growth
marketer, and a persona's summary, display name and prose lived in three places (`TASK-196`).

**Decision:** every persona and step task opens with **YAML front matter**, parsed with the `yaml`
package and checked against a strict schema in `schemas/agent-definition.ts`. A persona carries
`name` (its id), `title`, `glyph` and `description`; a step carries `name`, `description` and, for
the Orchestrator's own three assignments, `composable: false`. `name` is always an id and must
equal the file's own; `title` is always what a person reads. The keys follow Claude Code's own
agent and skill files, so one written for either reads in the other. Aliases are refused (a small
file cannot expand into a large document), duplicate keys are refused, and the front matter never
reaches a prompt.

**Decision: the catalog is the files.** A project brings an agent as
`.isotopy/agents/<id>/agent.md` and a step as `.isotopy/steps/<id>.md`; with a bundled id it
replaces the bundled one. The merged catalog is what the Orchestrator chooses from and what team
composition and schedule validation accept, passed to those pure rules as known ids. A project
step that reuses an Orchestrator-only id stays out of what a team may compose.

**Decision: a run records who was on it.** Each stage stores its agent's `title` and `glyph`
when the run is created, and the run log, the run views and the stage-output consumers read
what was recorded. A run saved before this is filled in from the catalog when the server
loads it, and only fields still empty are filled, so renaming or removing an agent never
rewrites history. The core `AGENTS` table is gone; the home strip and the gate cards, which
show pipelines rather than runs, read the catalog.

**Decision: an agent brings its recurring work as duties** (`TASK-199`). A duty is a schedule
template — `title`, `cron`, `timezone`, an optional pinned `team`, and the task as its body. It is
seeded once, switched off, under the key `<agent>/<duty>`, and from then on the schedule is the
project's record: editing the file changes nothing already seeded. The existing
`builtInSchedules` switch covers every seeded duty as well as the board poller, because each is
something the project was given rather than wrote. A duty that cannot be stored — a bad cron, a
team naming an agent nobody brings — is not seeded and the operator log says why.

**Decision: an agent's knowledge is listed, never inlined** (`TASK-198`). A playbook, a
checklist or a market brief lives in `agents/<id>/knowledge/` with a one-line
description; the prompt names each file and the agent reads what the step needs. The
prompt stays the size of the identity, and every harness can read files on its own.
Knowledge is what the owner vouches for and is read-only to the agent; what it learns
still goes to its notes, and turning a note into knowledge is a human edit.

**Decision: no user-level agents directory.** An agent reaches another project by copying its
folder into that project's `.isotopy/agents/`, so everything an engine reads sits inside the project, where every harness may read it,
and git records which version of an agent the product ran with. The user-level override of a
bundled persona stays, because it changes a default rather than adding a team member.

**Rejected: the hand-rolled `key: value` grammar from PR #72's branch** — about 119 lines plus
coercions to maintain a dialect nobody else reads. **Rejected: JSON metadata** — no agent format in
use anywhere carries it, so every file would be ours alone. **Rejected: a second switch for agent duties** — two answers to *may this project act without
me*, for no case the record's own switch does not already cover.
**Rejected: pasting knowledge into the prompt** — every run would pay for every file
whether the step needs it or not. **Rejected: retrieval or embeddings** — a search index
to keep fresh for what a list of described files already answers.
**Rejected: looking each run's agents up in the live catalog** — history would change
whenever an agent is renamed, and the server's run log is written by synchronous code that
cannot wait on a file read. **Rejected: recording without a backfill** — every run from
before would show a bare id such as `developer`. **Rejected: keeping
`skills/<id>.md` beside `agents/<id>/agent.md`** — two ways to replace a persona, one of them
mixed in with the notes that must never travel. No project on the owner's machine had one.

---

## 2026-10-06 — Aiki is the durable workflow runtime, and it keeps the schedule clock

**Context:** OpenWorkflow had been the runtime since `TASK-068` (2026-07-24). Aiki was the
recorded second choice for one reason only: it was Postgres-only. Aiki 0.43.2 (2026-10-02) ships
SQLite and a fully embedded mode — its server is a library — and the owner contributes to it.
`TASK-069` built the switch for real on `feature/aiki-runtime` so it could be decided on evidence
rather than a feature table.

**Decision:** each project embeds one Aiki server, client and worker in-process, on
`.isotopy/aiki.db` through Node's built-in `node:sqlite` (Aiki ≥ 0.44). There is no daemon, no
port, no Redis and no native addon; the file lives in the project's `.isotopy/` and travels with
the folder. It is not `runs.db`: Aiki owns that file's schema and migrations, and two connections
writing one file would contend for one write lock. **The seam is the workflow, not one method** — the pipeline is an
Aiki workflow, its stage turns and every read-model write are durable tasks, and durability owns
start and queueing, gates, durable timers, retries, recovery and cancellation.

**What Aiki takes over** — the first two proven by tests that are red on the OpenWorkflow parent:

- **An event sent before the run waits is held.** OpenWorkflow dropped a signal nobody was waiting
  on, so an approval that landed between the stage going to `awaiting` and the wait starting hung
  the run. Gate, answer and limit are typed events, validated by their schema at the sender.
- **A stage whose work throws fails once.** A task's retry default is `never`; OpenWorkflow
  retried a throwing step ten times with backoff, re-running whatever it had already paid for.
- **Work is pushed, not polled.** An in-process queue starts a run in ~20 ms and resumes one ~15 ms
  after its event; OpenWorkflow's worker slept up to a second, and our own wake loop for it was
  reverted. The worker's stop is bounded; OpenWorkflow's waited forever.
- **The schedule clock.** Cron with timezone and a skip-overlap policy replaced our ticker, its
  window claim, `lastWindowAt` and the whole `@isotopy/scheduler` package.

**Isotopy still owns the semantics on top.** The `RunState` snapshot and event log are a
rebuildable read model with exactly one writer — the workflow drives it, the API only reads it.
Restart-from-a-stage is a fresh run seeded with retained outputs, one active run per project is an
admission guard below the API, and killing the engine's process tree on cancel is ours: Aiki's
cancel refuses a run's next transition but never interrupts the task in flight.

**A schedule is a record; its Aiki activation is derived.** Aiki never writes a schedule: the
record is the rule and the activation only its clock. It catches up one run and never backfills, and
it is identified by its definition rather than an id of ours — an id carrying `updatedAt` once left a
schedule switched back on unable to fire. How each works is in
[architecture.md](architecture.md#2d-schedules--the-standing-intention-between-episodes).
Validation and the next-fire preview use `cron-parser`, the parser Aiki fires with, so preview and
clock cannot disagree; the server sends the next fire and the UI never parses an expression. (The
August choice of `croner` over `cron-parser` was about `luxon`, which Aiki now brings anyway.)

**What it costs, measured:**

- Server production dependencies go from 36 packages (36.5 MB) to 72 (57.5 MB): Drizzle, oRPC
  and arktype stay. Aiki 0.43 also needed `@libsql/client` and its native addon (89 packages,
  69.5 MB, no win32-arm64 build); 0.44 opens SQLite through `node:sqlite` and the root
  `engines.node` follows it to `>=22.16`.
- Source grows by ~200 net lines. Embedding a server, client and two workers, a task per
  read-model write, and reconciling activations outweigh what was deleted.
- A task commits twice, when it starts and when it completes, as an OpenWorkflow step does (~2.3
  commits each, measured). The difference is CPU: ~3–4 ms per task against OpenWorkflow's ~0.8 ms,
  and opening the runtime costs ~1.1–1.4 s of CPU once per process.
  Negligible next to an engine call measured in minutes. On Windows the server suite on one shared
  worker takes 60 s against OpenWorkflow's 81 s, since work is pushed rather than polled, but 27 s
  of CPU against 19 s.
- Replay matches a task by its name and input, not its order. Adding, removing or re-inputting a
  task before the point a parked run reached fails that run on resume, so such a change ships as a
  new workflow version with the old one still registered; Aiki plans no tolerant mode.
- Runs left mid-flight under OpenWorkflow settle as interrupted on upgrade; finished ones load
  unchanged, and the retired `openWorkflowRunId` and `lastWindowAt` are dropped when read. Both
  codecs can go once no install predates 0.12.68.
- Maturity: Aiki is beta, ~42★, one dominant maintainer and about ten minors a quarter; its CI
  runs the unit and SQLite tests on Linux, macOS and Windows since 0.44. All `@aikirun/*` packages
  are pinned to one exact version. Gaps go upstream, not around: 0.44 answered the Windows file
  lock (libsql is gone), migration logging (`migrateApply` takes a logger) and the 500 on an
  invalid cron. Releasing stale claims at boot stays Isotopy's tuning: Aiki cannot know it is the
  only process on a file.

**Rejected: staying on OpenWorkflow 0.10.1.** Zero dependencies and a smaller tree, and 0.10 adds
`rerunWorkflowRun({ fromStep })`. But it still drops an early signal, still retries a throwing step
by default, still polls and still has no cron, so each of those stays Isotopy's code or Isotopy's
bug. **Rejected in the July survey, unchanged:** DBOS (Postgres-only in TypeScript), Restate and
Resonate (no Windows binaries), Reflow (no gates, signals or durable sleep) and TanStack
Workflow (no SQLite store, still 0.0.x).

---

## 2026-10-05 — An agent is told which process is Isotopy, and nothing polices it

**Context:** in `TASK-157`'s arcade a Developer tidied up its dev server with
`Get-Process -Name node | Stop-Process -Force`, which stopped Isotopy's own server too. Nothing was
logged, because nothing failed: the server was killed. Unattended, nobody restarts it.

**Decision:** every stage's `## Environment` names Isotopy's PID and port, and states the rule.
Stop only what you started, by PID or by the port you opened. Never stop by process name. Stop
everything you started before handing off. The agent can do this; the second attempt in the same
run did, by port. It only lacked the fact that another node process on the machine mattered.

**Rejected: a supervisor that restarts Isotopy, or isolating agents in their own process group.**
Each one is a platform-specific mechanism built to catch an agent breaking a rule it was never
told. A boundary is data the agent reads. If agents keep breaking a stated rule, that is the
evidence a guard would need, and there is none yet.

---

## 2026-10-03 — The operator log is pino, to the console and a file

**Context:** TASK-170 gave the server one `Logger` seam over the console. Review asked for an
industry-standard logger and for errors kept somewhere they can be read after the fact, because
the work this is for runs unattended and nobody reads a console nobody is watching.

**Decision:** the seam stays ours — `Logger` with `info`, `warn`, `error` and `child`, plus the
`trace` and `debug` Aiki logs at — and
`PinoLogger` implements it with pino: `pino-pretty` for readable console lines and a synchronous
file destination writing JSON lines to `<user .isotopy>/logs/server.log`. Each class takes the
logger in its constructor and keeps `logger.child("<ClassName>")`; a child is always derived from
the root, so a class handed another component's logger still names itself once. Errors go through
pino's error serializer, so a stack reaches the file instead of `{}`.

**Rejected:** winston — heavier, and its transports solve a multi-sink problem one file does not
have. Keeping a hand-rolled console logger and adding a file writer to it — that is a logging
library written badly. Typing services against pino's `Logger` directly — the seam is what lets a
component test record what was reported, and what keeps the library replaceable.

---

## 2026-09-26 — `pnpm test` proves the product; repo checks run under `pnpm check`

**Context:** the suite mixed two kinds of failure. A component test goes red when the product
broke. A check on the repo itself — domain code importing `node:fs`, a file over the line cap, a
TaskPlanner pin that drifted, a pipeline naming a persona that is not bundled, generated skills
out of sync — goes red when the repo drifted from its own rules. One red suite could mean either.

**Decision:** repo checks live in `packages/*/test/checks/*.check.ts`, a third Vitest project
(`checks`) that only `pnpm check` runs. `pnpm check` also runs `generate-skills.mjs --check`
directly instead of through a test that shells out to it. CI runs `pnpm check` in the Linux job
and in the Windows/macOS matrix, where these checks already ran as part of `pnpm test`.

**Rejected:** keeping them in `pnpm test` (a red suite stays ambiguous); turning each into an
ESLint rule (the bundled-content checks read files at runtime, which a lint rule cannot).

---

## 2026-09-25 — A run claims its source tasks before launch, and releases them when it does not finish

**Context:** Moving `sourceTaskIds` to In Progress lived inside `approveGate` for the intake
stage. With gates off — the default for unattended schedules — `approveGate` never runs, so a
task being worked still reads as Next. The next episode has empty `runIds` and picks it again.
Leaving a crashed run's tasks in In Progress forever is worse: no later episode will consider
them.

**Decision:** claim is a durable board write that happens *before* the work it authorises.
`startRunWith` awaits
`transitionTasks(..., "In Progress")` after the run is persisted and before `launch`. The
intake `approveGate` transition is removed; gated and ungated runs share one claim point.

**Release:** when a run settles as anything but completed, its source tasks still in In Progress
move back to Next — except those a closeout classified as completed or unresolved, which stay as
that closeout left them; releasing those would undo an intentional disposition. The
Orchestrator's run review records a closeout too, but one that classifies no task, so it does not
hold a task back. A completed run leaves the board to closeout (`Done` for completed ids). Only
tasks still in In Progress are moved (`onlyFrom`), so Done is never pulled back.

**Re-claim:** `restartRun` is allowed exactly from the statuses that release, so it moves source
tasks still in Next back to In Progress before relaunching. It re-claims only from Next — the
inverse of the release — so a task a human or a closeout has since moved elsewhere stays there.

**Rejected:** claiming at admit time (no `runId` yet, and engine refusal would strand a claim);
releasing every non-completed status including those with closeout (conflicts with closeout's
board writes); keeping every task of a run that has any closeout record (the run review writes
one for nearly every run, naming no task, so a failed run's task stayed In Progress forever); a
server-side refusal to start against `@owner` (that remains the agent's job per
the 2026-09-10 entry).

---

## 2026-09-10 — `**Assignee:**` is the boundary, and no Isotopy writer clears it

**Context:** `orchestrator.md` already says to escalate *"when it commits money, credentials, or
destructive action"* — and that instinct is right. It is also **a judgment a model makes per
question**: one interruption with a human watching, a coin flip that spends money without one. The
owner's boundary has to be data on a task, not prose in a prompt.

**Decision:** the mark is TaskPlanner's own `**Assignee:**`, which its board already parses,
serializes, renders as `@assignee` and filters on. `FollowUpTaskDraft` and `MilestoneTaskDraft` gain
the optional field, so **a closeout may create a marked follow-up** — the team may propose the
monetisation experiment, the pricing change, the credential-bearing integration; it may not start
one. That asymmetry is the whole boundary: an agent that can mark its own work is useful, one that
can unmark it has removed the boundary.

**Two axes, two stated reasons.** An assigned task belongs to the person named; a task whose
`**Waiting until:**` date has not arrived is blocked on something outside the repository. The board
digest states the reason rather than showing a raw mark, so the agent reads a stated rule instead of
inferring one — boundaries as data, in the form the reader actually receives.

**Rejected, as `TASK-162` recorded:** a tag (TaskPlanner's config allowlist filters drafted tags, so
the mark could be silently dropped); a priority (it overloads an axis a marked task still needs); an
Isotopy-invented field (a second vocabulary for a field TaskPlanner already has); and a server-side
claim gate refusing to start a run against a marked task — that is `TASK-172`'s problem, and
respecting a stated boundary is the agent's job, not the scheduler's.

**The honest limit of the claim.** No Isotopy writer clears the mark: there is no update path, and
`transitionTasks` moves a section verbatim. The agent reads the mark in the digest and is told the
rule, which is where a stated boundary belongs — but nothing yet *prevents* an agent that acquires a
board-writing tool from clearing it. That gap belongs to whatever gives a step such a tool, and it
has to close there rather than here.

---

## 2026-09-22 — Isotopy holds no board-format code; the gaps went upstream

**Context:** Isotopy maintained a second board parser — `taskSummariesIn` — strictly worse than the
one TaskPlanner ships, and it dropped every `**`-prefixed line, which is exactly where the owner's
mark lives. Replacing it was the easy half. The hard half took three attempts and the product
owner asking the same question three times: *why is Isotopy redefining this at all?*

**The first two attempts were wrong, and the reason is worth keeping.** Both kept a second
implementation in Isotopy and justified it by measuring defects in the library: `serializeStateFile`
rebuilt a state file and dropped a comment above a task; `ConfigManager.load()` rewrote the user's
`config.json` on a *read*; CRLF boards parsed as empty. Every measurement was correct and every
conclusion was wrong. **A defect in a dependency you own is not a reason to reimplement it — it is a
bug report.** TaskPlanner is a smekai project; the fixes belonged there, and 2.4.x carries them:
`FileStore.prepareState` is `serializeBoard(parseTasks(original).segments, tasks)`, `load()` takes
`persistMigration: false`, and the parser reads CRLF.

**Decision: Isotopy consumes `TaskStore`, `FileStore` and `ConfigManager`, and owns no board
format.** `openBoard` opens or creates, `createTask` allocates the id and reconciles `nextId`,
`moveTask` moves, `findTaskByAttribute` finds Isotopy's own tasks by the origin it wrote,
`knownTaskIds` answers whether an id is spent across the board *and* the archive,
`prependWorkLogEntry` writes the work log, and `renderBoardDigest` renders the board into the
prompt. What remains in Isotopy is the seam: locate the board, turn a draft into a `Task`, and
refuse model prose that would end a task section.

**Six things moved upstream rather than being written here** (TaskPlanner TASK-067, TASK-069),
including two that TaskPlanner itself had twice — opening a board, and rendering one to text.
`taskplanner_board` now calls the same renderer Isotopy does.

**Rejected: keeping Isotopy's own skip wording per task.** The digest said *"assigned to @owner —
theirs to start, not the team's"* on every line. TaskPlanner marks `@owner` and `⏳ waiting until`,
and the **rule** is already stated once in the Orchestrator's step task. Repeating it per line was
prose duplicating a prompt.

**The built-in board is gone; a project with no board gets one at `<project>/.tasks/`.** The
previous design put it under `<dataDir>/.tasks`, which made it invisible to every TaskPlanner
client: the MCP server walks *upward* for `.tasks/config.json`, and a project runs its agents at
`<root>` while `dataDir` is `<root>/.isotopy`. Isotopy now writes into the user's own repository,
where their tools already look. That also deletes the `backend: "taskplanner" | "isotopy"`
distinction, which existed only to name the built-in board — including from the stored closeout
record and the UI badge.

---

## 2026-08-25 — A scheduled task is a prompt, and the flow it names is optional

**Context:** `TASK-161` specified the board poller as a bespoke feature: a server-side board
reader with a documented pick order, wired to its own preference. The owner's direction was that
the poller is **one instance of a general mechanism**, and that there may be many.

**Decision: a scheduled task carries a prompt, and may or may not name a flow.** With a flow of
the project's team it starts that flow (since 2026-10-29; before, a schedule pinned a team of its
own). Without one it hands its prompt to `OrchestrationService.start`, and the Orchestrator decides
what to do — including which flow runs. `scheduleNamesFlow` is the fork.

**This removed roughly half of what the task asked for.** `orchestrations.start` is the same entry
point the UI's *Start Orchestrator* uses, and `goalContext` already renders the whole board into the
opening turn. So there is no board parser, no priority extraction and no server-side task selection:
a prompt-only schedule sees the board because every Orchestrator conversation does.

**Rejected: the poller picks the task itself, deterministically.** The task argued for it, and the
argument was good — an unattended team applies the pick rule thousands of times with nobody
watching, and a rule in code is a property while a rule in a prompt is a tendency. It was rejected
because it makes the poller a special case that no other schedule can reuse, and because the
Orchestrator is the thing that already reads boards. **The cost is recorded rather than argued
away:** the read order now lives in the poller's prompt, and it is a model's judgement. That is
exactly the class of thing `TASK-162` exists to bound, and it is why `TASK-162` must land before
this is enabled.

**Backlog is in scope**, per the owner: Next first, then Backlog. That is where spikes (`TASK-069`,
`TASK-036`) and work needing a human at the machine (`TASK-169`) sit today, which is a second reason
`TASK-162` comes first.

**A guard the task did not mention.** `orchestrations.start()` terminates any active Orchestrator —
*"Superseded by a new Orchestrator"* — and `admitRun` only refuses concurrent **runs**. A
conversation parked awaiting a human answer has no run in flight, so unattended, a schedule would
have killed it silently. A prompt-only schedule now skips with `orchestrator_busy`. The loop
therefore turns only when the Orchestrator finishes its episode, which is the episode-handler design
from `TASK-156` rather than a limitation.

**Built-ins are a catalog, and off twice.** Since 2026-10-11 the catalog is files: the bundled
`domain/skills/duties/board-poller.md`, and every `agents/<id>/duties/*.md` a project's agents bring
(`TASK-199`), each seeded once per project and switched off. Firing needs
both `ProjectPreferences.builtInSchedules` and the record's own `enabled`. A fresh install is off
because the default is off; an upgrade is off because `normalizeProjectPreferences` falls back to
that default for a key older settings never wrote. Two switches is one more than strictly needed —
chosen deliberately so the gate answers *may this project poll at all* while the record stays
editable like any other schedule.

---

## 2026-08-25 — The server grows by package boundaries, not by services

**Context:** `TASK-171`. `packages/server/src` had grown to ~15,000 lines behind one flat
`services/` directory. Its first extraction, `@isotopy/scheduler`, was deleted again on 2026-10-06
when Aiki took over the schedule clock; the rule below outlived it.

**Rejected: splitting the backend into services.** No new process, no new port, no IPC. This is a
boundary change; a topology change would buy deployment complexity the product has no use for yet.
Recorded so it is not re-proposed each time the server grows a feature.

**A lint rule rejects importing past a package's public surface**, which is what stops the boundary
rotting back one convenient import at a time.

**`@isotopy/engines` is still open** — 2,409 lines across 17 call sites including `subprocess.ts`,
the highest platform-risk file in the repo. It has nothing to do with schedules and gets its own PR.

---

## 2026-08-24 — Scheduled work is one initiative in the rail, and the review turn stays board-blind

**Context:** two consequences `TASK-159` had to resolve rather than discover later. Every episode
that finds no active Orchestrator persists a new Orchestration, and `TASK-149` groups the rail by
orchestration — an hourly schedule would produce roughly 720 initiative groups a month. Separately,
`reviewContextFor` passes no board to the post-run decision turn, while the opening turn gets the
whole board through `goalContext`.

**Decision: the rail groups by schedule, not by orchestration, and caps what a group shows.**
An Orchestration records the schedule that created it, and `railItems()` — already the pure
grouping seam — gathers scheduled runs by that id. Every episode of one schedule lands in one
group showing its most recent fires; the full history is the schedule's own detail route. The
Orchestrator still dies between episodes exactly as `TASK-156` designed; only the label on the
group changed, from the episode that served the intention to the intention itself.

The stamp lands **only when `ensureActive` creates** the orchestration. A schedule that fires
while a manual initiative is open joins that initiative rather than relabelling it, because the
live Orchestrator genuinely owns the run.

**Rejected: one long-lived Orchestration per schedule.** One group falls out for free, and it
contradicts the episode-handler design and re-accumulates the digests that design deliberately
drops.

**Decision: the scheduled agent reads the board and names the next task in its report.** That
report already reaches the Orchestrator as `stageOutputsOf(run)`, so no review context changes.

**Rejected: adding `boardContext` to `renderRunReviewContext`.** It is more reliable than trusting
a stage to report well, and it would raise decision-turn cost on every run in every project,
scheduled or not — the cost `TASK-147` exists to watch. The task said pick one; this is the one
that charges nothing to work that never asked for it.

---

## 2026-08-24 — A stage that never reached a verdict is resumed, not restarted

**Context:** `TASK-142`'s dogfood spent 1h 58m on three verification attempts and got no verdict
from any of them. Each began from nothing: the stage's session was discarded, so attempt two
reinstalled the browser attempt one had already installed, into the same 600s wall.

**Decision:** a stage records the engine session it used, and a restart resumes it — but only when
the stage **never reached a verdict**. A stage that answered `FAIL` finished its thought; resuming
that would continue a conversation that had ended. Being cut off is the case worth carrying, and
it is the one the run record can tell apart, because a verdict is either there or it is not.

Whether the session can be resumed at all is answered by the capability catalog rather than by the
restart code, so a new engine cannot inherit a claim nobody checked.

**Rejected: replaying the prior attempt's transcript instead.** It was the other option the task
named. A transcript is lossy where a session is not — the agent's own working state, what it had
already ruled out, the files it had open — and on an engine that can resume, replaying is strictly
worse than continuing. Where an engine cannot resume, the existing question-loop replay already
covers the ground.

**And every stage is now told its time budget.** The deeper cause was not the retry at all: the
agent had no idea it was on a clock, so it reached for a browser install with four minutes left.
The stage prompt names the minutes and says what overrunning costs — no verdict, no partial
credit. A constraint an agent cannot see is one it cannot budget against.

**Amended 2026-10-05 (`TASK-180`): a resumed turn carries the run's task.** "No verdict" is not
only "cut off": a Developer never reports one, so a Developer that passed is resumable too, and a
fix run that starts at it resumes that session with a new, narrower task. In `TASK-157`'s arcade
the resume prompt had no task, so the Developer found nothing left to do three runs in a row and
the loop never converged. The resume prompt now carries the run's task, whatever brought the
session back. It also carries the current `## Environment`. After a server restart, the session's
earlier turn names a server process that no longer exists, and a product URL that may not be live.
Repeating the time budget is accurate, because every resumed call gets the full budget again.

**Rejected: never resuming a stage that passed.** That session is the Developer's knowledge of what
it built, which is what a narrow fix needs most. The defect was the missing task, not the resume.

---

## 2026-08-23 — An adapter declares what it can do, as data

**Context:** `implementation-notes.md` confidently described three Cursor behaviours that had
stopped being true — no accept-edits mode, auto-review only via a config file, no session resume —
and nothing failed when the CLI grew the flags, because a prose note cannot go red. `TASK-142`'s
dogfood then paid for the resume half at full price: three verify attempts, each starting cold.

**Decision:** capabilities are **data**, not prose and not a switch in each adapter.
`ENGINE_CAPABILITY_CATALOG` is an exhaustive `Record<EngineId, Record<EngineCapability, …>>`, so
adding a capability is a compile error until every engine answers it — the same guarantee a
`never`-closed switch would give, without asking three adapters to restate a table. Support is not
a boolean: `supported`, `unsupported`, `probed` (the CLI build varies and something must ask it),
and `posixOnly`.

**`posixOnly` exists because of a real flag.** `--sandbox enabled` is macOS and Linux only; on
Windows it exits 1. Mapping `acceptEdits` to it as originally planned would have broken every
accept-edits run on Windows. Declaring the gap and degrading with a notice is the standing rule —
name the mechanism, do not infer it — applied to a CLI instead of a skill path.

**Rejected: trusting the plan as written.** `TASK-154` specified `acceptEdits` → `--sandbox
enabled` outright. Running the flag first is what caught it. The rule that produced this entry is
worth more than the entry: verify against the installed binary and pin the version verified
(`cursor-agent 2026.08.11-e8db854`, `claude 2.1.215`).

---

## 2026-08-23 — Milestone F, and what its third dogfood cost to close

**Context:** `TASK-142` ran the Cursor dogfood and closed `FAIL`. The team built the feature
correctly in 4m 18s — 23 tests green, every clause of the goal verified by hand — and then
verification ran three times over 1h 58m and never produced a verdict. The cause was ours, not the
engine's: the Developer stage left a `vite preview` on port 5180, it survived the timeout that
killed its parent process tree, and Isotopy's own product runner then reported the product
`exited` while that product answered 200 at the URL Isotopy had configured. A human killed the
orphan by hand; the Preview then worked in 4.4 seconds.

**Decision:** F stays **open** and the four defects go to Milestone I (`TASK-165`–`TASK-168`)
rather than into F, consistent with how `TASK-141`'s four defects were routed on 2026-08-17. What
is *not* decided, and is the product owner's: whether F can close at all on two passes and one
environment-defect failure, or whether `TASK-165` must come inside F because a demoable MVP is
precisely the thing that cannot require Task Manager. The "nothing else" rule argues the first;
the bar's own wording — *points it at a folder, describes a goal, and sees the thing that was
built* — argues the second.

**Recorded because it will be re-argued:** the run also produced the first *measured* cost of
Cursor's dropped `session_id` (`TASK-154`). Each retry started cold and redid the whole Playwright
setup, so the defect stopped being a design argument and became two wasted attempts. And a stage
reported "Timed out after 600s" after running 5316s, which means no duration in a run record is
trustworthy until that is fixed.

**Closed 2026-08-24.** The four defects were fixed first (`TASK-165`, `TASK-166`, `TASK-154`,
`TASK-167`), which removed the reason the milestone had been left open. F closes on: the bar met
on Claude Code, the feature built correctly on Cursor, and the verification failures fixed and
regression-tested. **Re-running the Cursor path on the fixed build was declined** — Milestone I
does the same thing at a larger scale, on a real product carried on a schedule, and would
re-prove this on better evidence than a second focus timer.

So the honest statement of what F proved: *a first-time user sees the thing that was built* is
**observed on one engine and inferred on a second**. Milestone I is where that stops being an
inference.

**The three-engine evidence F closes on**, since this is the comparison and not the narrative:

| | TASK-128 Codex | TASK-141 Claude Code | TASK-142 Cursor |
| --- | --- | --- | --- |
| Verdict | `SKIP` | `PASS` | `FAIL` |
| Feature delivered | yes | yes | yes |
| Verification reached a verdict | — | yes, caught a real a11y bug | **no, three times** |
| Recovery | — | one partial retry, then self-stop | two partial retries, then self-stop |
| Spend | not recorded | $6.69 | not reportable by the product |
| Wall clock | — | ~35 min | ~2h 03m, of which **4m 18s** was the work |

Cursor's own numbers: baseline `87fe592` restored from the committed bundle (14 files, 9 tests) to
5 files changed, 2 modules added, **721 insertions, 23 tests green**; runs `3606b6ff` (verify
5316s), `cf3c8c7b` (600s), `333406ca` (602s); every stage on `--model auto`, which the CLI echoed
back as `Cursor agent online · Auto`, so the subsidised pool was the one spent. The Orchestrator
then asked the user rather than attempting a fourth run, and was left unanswered.

**One finding in that run was wrong and is kept here rather than quietly dropped.** It was filed
as "the composer displays the tier for a run whose model is pinned". The composer does no such
thing — it already renders *"pinned in Setup, so the model above does not apply"*, tested since
`TASK-129`. The observation came from reading the tier dropdown before the pin was set. A dogfood
finding is a hypothesis, and this one reached a filed P1 task before anyone opened the component.

**Rejected: keeping the per-run record file.** `TASK-142`'s evidence lived at
`docs/dogfood/TASK-142-cursor-2026-08-23.md` in `TASK-141`'s section-for-section format, and was
deleted on 2026-08-24 with the product owner: three copies of one run — the record, the `DONE.md`
entry and this entry — bought less than the lines cost. What a run *decided* belongs here and what
a task *did* belongs in `DONE.md`; a third narrative between them did not earn its place. The cost
is accepted openly: `TASK-141`'s record survives and this one does not, so the two are no longer
diffable section for section, and the table above is what remains of that comparison.

---

## 2026-08-23 — A preset for the cheapest thing a harness sells

**Context:** preparing `TASK-142`'s Cursor dogfood, the account had capacity — Auto + Composer at
11% used, API at 100% — and no preset could reach it. Every Cursor rung was a `gpt-5.3-codex`
variant, and the tier named `auto` meant "pass no `--model`", which inherits whatever
`~/.cursor/cli-config.json` names. The cheapest thing Cursor sells was unreachable from every
preset, including the one called Auto.

**Decision:** `economy` becomes a sixth tier, directly after `auto`, and Cursor's ladder moves to
Composer plus Anthropic. Economy is a **tier rather than a relabelled `auto`** because
`MODEL_TIER_OPTIONS` order is the price ladder `LimitModal` slices for escapes, and `auto` is
excluded from it outright — a cheap pool parked under `auto` can never be offered when a run hits
a limit. Under `economy` it can, which is the whole value: a run that exhausts one pool falls to
the subsidised one and keeps going.

Economy takes today's Fast rung on Claude Code and Codex and Fast moves up one notch, so six rungs
stay monotone. **Rejected: letting Economy duplicate Fast there** — it leaves the picker showing
two presets with one answer and gives the limit ladder a rung that escapes to nothing cheaper. The
price is that Fast costs slightly more on two engines that were not the reason for the change.

Stored preferences need no migration. `tierOf` matches on model id alone and returns the first
tier naming it, so a pre-preset `haiku` pin now adopts Economy rather than Fast — correct, because
the old Fast *was* `haiku`/low, which is now Economy.

---

## 2026-08-21 — Milestone I is a product carried on a schedule, not a better seam

**Context:** F, G and H were all inward-facing — stabilise, rename, react to feedback — and H
closed admitting the user feedback it was gated on never arrived. The evidence base underneath
that is three dogfoods (`TASK-094`, `TASK-128`, `TASK-141`), each **one feature on a target that
no longer exists**. Meanwhile the Orchestrator is an aggregate, not a process, so every increment
begins with a human clicking, and there is no scheduled work anywhere in the codebase. The
product's own wedge is *"then built for v2, v3, and everything after"*, and that half has never
been measured.

**Decision:** Milestone I is **Induction** — Isotopy builds one small real product and then carries
it forward on a schedule, unattended, for a measured stretch. The gap list that falls out is what
MVP and public launch are scoped from. Four things fall out of it and hold beyond this milestone:

- **A schedule is a persisted record, and its clock is Aiki's cron** (2026-10-06). It began as a
  record plus a ticker of our own, because the runtime of the day had no recurrence.
- **Cron is parsed in-process, never delegated to the OS.** `cron` and `schtasks` diverge by
  platform. Timezone resolution follows `domain/rules/engine-limit.ts` — ICU through
  `Intl.DateTimeFormat`, durations in server logs, clock times only in the browser.
- **The Orchestrator remains an episode handler and is allowed to die.** A schedule, not a
  long-lived supervisor, is what carries intent between episodes — which is why a standing goal
  never needed a home on the `Orchestration` record. The project's memory lives in the task board,
  in per-persona notes (`TASK-113`), and in run artifacts on disk, all of which outlive any
  orchestration. Accepted cost: an episode cannot cite the previous episode's artifacts directly,
  because `priorArtifacts()` filters by `orchestration.runIds`. It reads the board and the notes
  instead.
- **Product variants — a Travel build, a Games build, as forks of the core — come after MVP, not
  before.** A fork of a core that cannot carry a product by itself forks the problem too.

**Rejected:** keeping Milestone I as *Isomorphic* — the declarative engine capability catalog —
and deferring the dogfood behind it. It spends a milestone on internal seam quality while the
product's central untested claim stays untested. `TASK-154` survives inside Induction anyway,
because it is the part of that seam an unattended run depends on: an adapter that discards every
session id makes a long stretch measure nothing, whatever else is true of it.

**Also rejected:** giving an orchestration a resting state so it could survive between scheduled
episodes. It reads as the obvious fix for the amnesia above, and it is the wrong layer — it would
put durable intent on a conversation record when the schedule already holds it durably, and it
would make `stop` mean two things. The system already has one place for "what this project must
keep being true", and after this milestone it is a schedule.

---

## 2026-08-21 — One json-record table, one connection per project

**Context:** extends 2026-07-23 ("SQLite is the sole run store, behind a layered repository"),
which this does not overturn — `services → repository → db` stays. What had drifted is what
filled those layers. `runs`, `milestones` and `orchestrations` are all `(id, data, created_at,
updated_at)` with the same upsert, the same `updated_at` trigger and the same legacy-timestamp
migration, yet they were three table classes; `MilestoneRepository` and `OrchestrationRepository`
were byte-identical modulo names; and `schemas/milestone.ts` and `schemas/orchestration.ts` were
the same `JSON.parse`-then-validate function twice. Each of the three repositories also opened
its **own** connection to the same `runs.db`.

**Decision:** one `JsonRecordsTable` parameterized by a `JsonTableSpec`, one generic
`JsonRecordRepository<T>` carrying the parse-and-warn boundary, one `parsePersistedRecord`, and a
`ProjectDatabases` registry that hands every repository for a project the same `Database`.

**Consequences worth knowing:**

- A table can now register its schema *after* the shared connection is open, so
  `Database.connection()` applies not-yet-run registrations on every call and `settle()` resets
  that cursor. Without this, whichever aggregate loaded second queried a table that was never
  created.
- The unified `CREATE TABLE` carries `CHECK (json_valid(data))`, which the `runs` table alone
  had lacked. `CREATE TABLE IF NOT EXISTS` never alters an existing database — but the legacy
  timestamp migration *rebuilds* the table, and that path does apply the new constraint. Because
  the old `runs` table accepted anything and `RunRepository` skipped unreadable rows on read, a
  database could hold a row the rebuild would reject, and the failed migration would repeat on
  every later `connection()`. The copy therefore selects `WHERE json_valid(data)` and warns with
  a count: a row that could not be read before the migration is not lost by being dropped in it.
- Closing moved off the repositories onto `ProjectDatabases.settleAll()`, which must run **last**
  in shutdown — after the services have flushed — or Windows fails the temp-directory delete
  with EBUSY.

**Rejected:** collapsing `repository/` into `db/`. The repositories carry the parse-and-warn
boundary, and pushing that into services would put decoding back in the layer A3 keeps thin.

---

## 2026-08-21 — The projection stays narrow; the hooks beside it collapse

**Context:** three interfaces in `workflow/types.ts` each had exactly one implementation —
`RunProjection` (34 methods, `RunService`), `OrchestrationHooks` (12, `OrchestrationService`)
and `ProductHooks` (2, `ProductProcessService`). An audit read all three as ceremony: a type
restating the public surface of the single class behind it, which A2 does not ask for.

**Decision:** `RunProjection` **stays**; the other two are replaced by the class types.

The difference is what the seam excludes. `RunService` also exposes `approveGate`,
`resolveLimit` and `postMessage`, which *send events into the running workflow*. Reaching one
from inside a durable task would re-enter the workflow that is currently executing it, and the
projection is what makes those methods unreachable from `workflow/` — interface segregation
doing real work, not a restatement. `bindOpenWorkflowRun` left the interface: `RunService` only
ever called it on itself.

`OrchestrationHooks` and `ProductHooks` excluded nothing their services would not; they existed
because both were registered *after* `RunService` was constructed. `ProductProcessService` is
built first, so it became a constructor parameter and its late-binding getter went. The
orchestration getter stays: `RunService` and `OrchestrationService` construct mutually, so the
late binding there is structural rather than incidental. Registration also collapsed from two
calls to one — `OrchestrationService` implements `StageOutputConsumer`, so the one
`registerOrchestration` now does both jobs.

**Consequence:** `workflow/types.ts` and `services/orchestration-service.ts` now reference each
other. The cycle is **type-only**, erased at emit, and `pnpm build` confirms it; there is no
runtime cycle and no `import/no-cycle` rule. Should a bundler ever object, `Pick<
OrchestrationService, …>` aliases would keep the collapse without the hand-maintained interface.

**Rejected:** collapsing all three (loses the reentrancy guard on the run's event API); keeping
all three (two of them cost maintenance and bought nothing).

---

## 2026-08-20 — Every role remembers this project, and a run has exactly one closeout

**Context:** two stores were wrong at once. A handoff dies with its run, so every role began each
run knowing nothing about a project it had already worked on three times. Meanwhile a settled run
kept *two* accounts of itself — a closeout written by the Product Manager and a `RunArtifacts`
report written by the Orchestrator's review — the second a strict subset of the first. (Keeping both
as two paths was the 2026-08-07 decision this replaces.)

**Each persona gets a private memory of the project**, stored beside its skill as
`<skills>/<id>.notes.md` and layered into that persona's prompt and no other. Merged, deduped,
capped at 40; a repeated note moves to the end, so the cap evicts what stopped being mentioned
rather than what was learned first. Facts about the **project**, not a summary of the run — the
handoff already carries that. *Rejected: one shared memory.* A QA Engineer's fact about flaky
selectors is noise in an Architect's context, and a shared blob cannot tell the Orchestrator *who
knows what* when it composes.

**The closeout belongs to the Orchestrator.** It consolidates the whole run; the Product Manager
only ever saw its own planning stage, so having it adjudicate asked one specialist to grade the
others. *Rejected: folding the closeout into the settle-time review.* The review only runs when an
orchestration exists and `routes/runs.ts` starts any pipeline directly, so a `full-delivery` run
launched from the run list would have silently stopped creating follow-up tasks. The closeout stays
a stage; only its persona changed.

**A stage is a closeout because of its step task.** `CloseoutConsumer` keyed on
`full-delivery`/`closeout`, so after `TASK-150` made teams composed per run, a composed team's
closeout was parsed by nobody — no follow-up tasks, no source tasks moved, no cleanup. It keys on
`closeout-feature` now, as `verify-feature` and `deploy-preview` already do, and only the
Orchestrator may take that step task. That guard is **structural**, not persona prose: the old
guarantee was an accident of the catalog (the Orchestrator was unlisted, so every pairing failed),
and trading it for an instruction would have been a real loss.

**A run has one closeout record.** `RunArtifacts`, `run.artifacts`, their renderer pair, their disk
directory and their UI panel are gone; a review of a run with no closeout stage writes a
`RunCloseoutRecord` with its task and cleanup fields empty. This is what removed the persona
instruction warning the Orchestrator not to contradict itself — two model-authored accounts can
disagree, one record cannot. `RUN_ARTIFACTS_SHAPE` survives as the base of `CLOSEOUT_SHAPE` and the
review block's wire format; the shape was never the problem, the second stored copy was. Runs
persisted earlier carry `artifacts`, read into `closeout` on load.

---

## 2026-08-20 — The rail groups an initiative's runs, and groups on the run's own claim

**Context:** `TASK-141`'s dogfood produced three runs of one initiative — the Orchestrator
conversation, a run that ended `needs_attention`, and the fix — and the rail rendered them as three
independent cards stacked by time. Nothing showed that run 3 existed *because* run 2 failed, or that
all three served one goal. The data was never missing: every run carries `orchestrationId` and every
orchestration keeps `runIds[]`.

**The surface was already decided.** The 2026-08-12 entry on the Orchestrator's dialog rejected a
sidebar panel and said where grouping would go if it were ever needed: *"If it does, the rail is the
place, not a panel."* This is that need arriving, and it is built where that entry said.

**Recorded because it changes how the evidence should be read:** `TASK-141` examined the flat rail at
three runs and found it adequate. The trigger here was the product owner asking for grouping on
2026-08-17, **not** the rail failing at that scale. Nobody should later cite this work as proof the
flat list broke — it did not. That is also why the scope stayed small: a header, nesting, a reason
line, and a chevron.

**Decision: group on `run.orchestrationId`, not on `orchestration.runIds`.** The two disagree for a
window, and the direction of the disagreement decides the rule. `useRunList` receives runs over SSE
the moment they exist; the initiative admits a run only when it is stored again, which
`useOrchestration` hears afterwards. A run therefore names its initiative before the initiative
admits the run. Grouping on `runIds` would
drop such a run out of its group — and, since it is no longer loose either, off the rail entirely
until the initiative's update arrived. Grouping on the run's own field cannot lose a run: one whose
orchestration has not loaded yet stays a top-level card for a frame, then joins its group. Showing a
run ungrouped is a smaller wrong than not showing it.

`runsForOrchestration` still reads `runIds` and is unchanged. It feeds the *thread*, which is a view
of one initiative the user already opened; there, `runIds` is the authority. The two functions answer
different questions and now say so.

**Ordering, both directions on purpose.** Items rank newest-first, so the rail reads as it always
has, and an initiative ranks on its most recent run rather than its oldest — an active initiative
should not sink because it started days ago. Runs *inside* an initiative run oldest-first, because
"which followed which" is a timeline and a timeline runs forward. This is the same split
`runsForOrchestration` already made for the thread.

**A run says why it exists, and the first one says nothing.** `startReasonFor` pairs a run with the
latest **launch-producing** turn at or before its `createdAt`. Since the standing team (2026-10-29)
that is `start_run` alone, the one decision that starts a team run. A turn that launches nothing — a
question, a verdict, a proposed team change — leaves the reason standing rather than blanking it.
`orchestration-service.ts` starts the composed run in the same handler that records the decision, so
the launching turn always precedes the run it produced. The run an initiative *began* as is the
Orchestrator conversation, which no decision started — it gets `undefined` and renders no reason
line. That is the honest answer rather than a gap to fill with the initiative's goal, which is
already on the header directly above it.

**Rejected: persisting which initiatives are collapsed.** Collapse state is local to `RunRail` and
resets on reload. Preferences would mean a settings key, a migration and a write on every chevron
click, for a rail that holds a handful of initiatives. Nobody has asked to keep a group shut. If
someone does, `SettingsStore` is where it goes.

**Rejected: putting the reason on `RunCard`.** "Why this run started" is a relationship between two
runs, not a property of one, and `RunCard` is also rendered for runs that belong to no initiative.
Giving it a second reason to change bought nothing, so the line renders in `InitiativeGroup` between
the cards instead.

---

## 2026-08-19 — Two harnesses need two skill paths; the body belongs in one of them

**Context:** `.claude/skills/` and `.agents/skills/` held parallel copies of the same skills, and
only one copy ever got updated — `run-app` had drifted ~85%, still describing a retired `one-box`
pipeline and an `engines/Codex.ts` that never existed. `TASK-103` recorded the cost of that during
the `TASK-094` dogfood and `TASK-146` recorded it again from `TASK-141`'s pre-flight.

**The first answer was wrong, and the way it was wrong is the lesson.** `TASK-151` originally
deleted `.agents/` on the grounds that nothing read it: no reference in any `*.ts`, `*.mjs`,
`*.json` or `*.yml`, no `.codex/` directory, and Claude Code never offered `qa-testing` — which
lives only there — as a skill. Every one of those observations was true and the conclusion was
still false. **Codex scans `.agents/skills` from the working directory up to the repository root,
by documented convention, with no configuration file.** Convention-based discovery leaves no trace
in a repository, so grepping the repository can never disprove it. Absence of a reference is not
absence of a reader.

**Decision: keep both registration paths, single-home the body.** Each harness only discovers its
own path and neither can be redirected, so `SKILL.md` must exist twice. But the part that rots —
ports, endpoints, procedure — now lives once, in `docs/running-the-app.md` and
`docs/planning-a-task.md`, and both `SKILL.md` files are ten-line shims that point at it. The two
shims are byte-identical, so there is nothing left for them to disagree about.

**Rejected: a symlink.** Codex follows symlinked skill folders, so one real directory would have
served both. It cannot work here: this repository has `core.symlinks=false`, so git checks a
committed link out as a plain text file containing the target path, and the MSYS shell silently
creates a *copy* rather than a link unless `MSYS=winsymlinks:nativestrict` is set. The failure is
invisible to whoever commits it and broken for everyone else.

**Rejected: generating or mirroring the second copy.** Both work, and both add machinery to keep two
copies equal. Once the body is single-homed there is no second copy of anything that changes, so
the machinery has nothing to police.

**The standing rule.** A skill's registration may be duplicated as far as harness conventions
require; its content may not. Before concluding that a path is unused, name the mechanism that
would read it — a convention needs no configuration, and so leaves nothing to grep for.

---

## 2026-08-18 — A gate is a project's decision, and the shipped one is only a default

**Context:** `Setup → Gates` listed gates and could not change one. It computed a module-level
constant from `DEMO_PIPELINES`, filtered to stages carrying `gateAfter`, deduped by stage id — so
because both gated stages are called `intake`, it rendered exactly one card — and stamped it
`ENABLED` as a string literal. Nothing it showed was stored or read back, and the runtime read
`gateAfter` off the shipped constant, so there was no seam to store anything into.

**Decision, with the user on 2026-08-18: gates are not hardcoded.** A gate may be configured after
**any** stage, not only the ones that happen to ship with one. Preferences hold sparse overrides
keyed `"<pipelineId>:<stageId>"`, and resolution is `override ?? stage.gateAfter ?? false` in a
single pure function both the runtime and the screen call, so the two cannot disagree. A project
nobody has configured behaves exactly as before.

**Keyed per pipeline, not per stage id.** A stage id is not unique across pipelines — `intake`
appears in two — so a stage-id key would silently couple them. The screen groups by pipeline and
shows the pipeline id rather than a friendly name, which is enough to tell the two apart.

**Applied in `startRun`, never in the shared path.** `startRun` resolves a catalog pipeline and
`startComposedRun` takes one already built; both then call the same `startRunWith`. Putting the
override there and nowhere else is what keeps Orchestrator-composed teams untouched — they keep
deciding `gateAfter` per role, which is the flow the dogfood validated.

**A configured run stores its own definition.** `isCatalogPipeline` tested by *id*, so a
gate-configured `pm-dev-test` would still have counted as catalog and not been persisted — and
`pipelineForRun` would have re-resolved the unmodified pipeline on restart, giving a resumed run
whatever the config says *now* rather than what it started with. It now tests identity
(`findPipeline(id) === pipeline`), and `applyGatePreferences` returns the very same object when
nothing is overridden, so unconfigured runs still store nothing.

**The Orchestrator is told, not commanded.** A composed team gets the project's gate preferences as
a section in its context, keyed `pipeline:stage` so the advice stays unambiguous when one pipeline
gates a stage the other does not, and phrased as a preference it may follow. Making it deterministic would have
turned the "approve the team, then let it run" model into a mid-run pause the user did not ask for,
and the team already owns `gateAfter` per role.

**Rejected: adding the gates the product brief promises** (after Design, Release, before Deploy).
The screen's fault was lying about being configurable, not lacking gates. Shipping four new mid-run
pauses nobody asked for would work against the model the dogfood validated; now that a gate can go
after any stage, a user who wants them can add them.

---

## 2026-08-18 — A decision turn's cost belongs to the initiative, not to the run that triggered it

**Context:** the Orchestrator reviews a run when it settles, and that review is an engine turn
that costs money. Its usage was booked against `run.stages.at(-1)`, so a Tester's stage was billed
for a decision the Tester did not make — and because `run.stages` includes stages that never ran,
on a run that stopped early the cost could land on a stage the user sees as skipped. The
`TASK-141` dogfood saw the other half of the same fault: the initiative reported `$0.35` after its
first turn and still `$0.35` after two more decisions, because an orchestration carried no usage
at all.

**Decision:** an orchestration carries its own `usage`, accumulated with the same `addUsage` a run
uses, and **every** Orchestrator turn books there rather than on whatever stage it happened inside —
both the settle-time review and the question-mediation turns that broker a specialist's question.
The turn is the Orchestrator's work; an initiative's cost is now the sum of its runs plus its own
decisions, which is what the user is being asked to read. Splitting the two would have left the
same wrong-actor accounting in the half nobody had looked at.

**The booking must not depend on the decision being recorded.** `recordReview` refuses when the
orchestration has already stopped, and its caller answers by logging a warning — so routing spend
through it would have reproduced the same silence in a new place. `recordDecisionUsage` is
separate and unconditional: a turn that was spent is spent whether or not its decision survived.

**Rejected: folding it into the Orchestrator's own conversation run.** It needs no new field and
reuses the per-run cost display, but it mutates a second, already-settled run from the settled
run's workflow step, and a review is not a turn of that conversation.

**Rejected: keeping it on the work run under its own label.** That fixes the mis-targeting and
nothing else. The initiative would still have no cost of its own, which is the question the
dogfood actually went looking for.

**The review's log lines stay on the run.** A run's log stream is the only place they can go, so a
row can still appear against a stage that never executed. That is cosmetic once the money is not
there too, and moving it would mean inventing an orchestration log for one line.

---

## 2026-08-17 — A run installs tooling into the project, never into the machine

**Context:** with no native browser capability, the QA persona fell back to Playwright
exactly as `TASK-138` told it to — and reached that fallback with `npm install playwright`
and `npx playwright install`. A browser installer prunes builds it believes nothing
references, so that deleted `chromium_headless_shell-1228` from the user-level
`ms-playwright` cache: the build this repository's own e2e suite is pinned to. `pnpm e2e`
was broken on the host machine until it was reinstalled by hand. The agent did nothing it
was told not to do; the product gave it nowhere else to put a browser.

**Decision:** Isotopy points relocatable tool caches at the project.
`PLAYWRIGHT_BROWSERS_PATH` is set to `<project>/.isotopy/cache/ms-playwright` on **every**
engine child process, at the single place `adapter.run` is constructed — not only on the
QA stage, because a Developer adding a browser test prunes the shared cache exactly as
readily as a Tester does. The persona and the step task carry the matching policy: prefer
the repository's own Playwright, and never override the variable.

**Per project, not per run, and not one shared Isotopy cache.** The variable is both the
download target and the lookup path, so a per-run directory would mean re-downloading a
browser on every run, with no reliable sweeper — `tmp/` is only cleared on cancellation, or
when a Product Manager happens to name it during a full-delivery closeout. A single
Isotopy-wide cache would avoid that but lets two projects on different Playwright versions
prune each other. Per project pays one download per project and keeps projects from
interfering. The requirement was never that runs be isolated from each other; it is that a
run cannot reach the machine.

**This does not reopen the `CURSOR_CONFIG_DIR` rejection** recorded on 2026-08-10. That
was refused because relocating a *credential* root risks relocating stored auth, which
could not be verified without the CLI installed, and because CLI config files are read and
never written. A browser download cache carries no auth, is idempotently re-downloadable,
and is relocated by a documented environment variable rather than by writing someone's
config file. The standing rule survives intact: Isotopy still reads CLI configuration and
never writes it.

**The field is required, not optional.** Every run has a project and therefore a cache, so
an optional `toolCacheDir` would only have let some future call site opt out of the
protection without anything failing — and a run whose tooling is unscoped is exactly the
bug. The guarantee belongs in the type rather than in a test that describes a state nobody
should be able to construct.

**A home run caches inside its own workspace, not beside it.** The home project inverts the
usual nesting: its workspace is `<dataDir>/runs/<id>/workspace`, so a cache at
`<dataDir>/cache` sits *above* the only directory Codex's `--sandbox workspace-write` lets
an agent write. The install would be refused, and a QA stage with no native browser would
be left with no working fallback — which contradicts the persona rule that Playwright must
still prove the behaviour. Protecting the machine is not worth a stage that cannot finish,
so the home project's cache goes under the workspace. It costs one download per home run,
against a scratch workspace that is disposable by design.

---

## 2026-08-17 — Pre-existing dirt is subtracted on content, not on a status code

**Context:** the change set's git path subtracted what was already dirty at baseline by
comparing *status codes*. A file already ` M` when the run started is still ` M` when it
ends, so a run that rewrote it reported nothing. The `TASK-141` dogfood is the evidence:
run 3 existed only to edit `src/main.ts`, did edit it, and reported "1 created" with no
edits at all. Every run after the first in an initiative starts against a dirty tree, so
`TASK-126`'s bar was under-met from run 2 onward — exactly when the user most needs to see
what a retry actually did.

**Decision:** a blob oid is recorded for each file dirty at baseline, and again at capture
for the ones still dirty, and the subtraction requires the content to match as well as the
kind. **Only the baseline-dirty set is hashed**, not the index: a *clean* file the run
edits becomes ` M` and was always reported correctly, so hashing everything would cost a
full-repo pass on every run start and catch nothing more. The cost is one extra
`git hash-object --stdin-paths` per side, sized by the dirt rather than by the repository.

**A missing hash subtracts, it does not claim.** Only two blobs that positively disagree
promote a file to the run's work. A blob absent on either side — a baseline written before
this shipped, a `deleted` entry with nothing on disk, a failed hash — falls back to the
status-code behaviour. The opposite default would have made the first run after an upgrade
attribute every file the user had dirty to the agent, which is the failure this subtraction
exists to prevent.

**One unhashable path must not take the others with it.** Because a missing blob subtracts,
an all-or-nothing hash step would have restored the original bug in full whenever a single
path could not be hashed — and a dirty submodule is exactly that path: it reports as ` M sub`
and `hash-object` answers `fatal: Unable to hash sub`. Two things keep the failure local. The
paths are filtered to regular files before hashing, so a gitlink, a directory or a broken
symlink never enters the batch; and the oids git did emit are paired positionally with the
paths it was given, so a batch that dies partway keeps what it produced instead of being
discarded with the process's exit code.

**`RUN_CHANGE_BASELINE_VERSION` deliberately stays at `1`.** The field is optional and
additive, so an in-flight run's baseline still parses. Bumping the literal would fail its
validation instead, and `readRunChangeBaseline` answers a validation failure with
`undefined` — the run would then report *no* changes at all, which is worse than the bug
being fixed.

**Rejected: reusing the snapshot stamps.** A second workspace walk at capture would let
`diffSnapshots`' `(mtimeMs, size)` comparison answer for the git path too, with no git
plumbing at all. It was rejected for costing a 20 000-entry walk where hashing costs one
process, and for reporting a false edit whenever a formatter or an install touches a file
without changing it.

---

## 2026-08-13 — Isotopy is the complete product name, not a backronym

**Context:** the old name expanded to *Artificial Development, Human Directed*. The rename
needed one stable product identity before visible copy, code contracts, protocols, and
filesystem paths could move in separate green changes. Forcing another expansion would make
the wording drive the product rather than describe it.

**Decision:** the product name is **Isotopy**, with no expanded form. Its tagline is **“The
last mile for your ideas — turning them into working businesses.”** The short description,
also the GitHub repository description since 2026-09-24, is *“The last mile for your ideas: an
open-source, local AI dev team that takes a product from idea to running, and keeps it running
through every change.”* Visible surfaces adopt that identity first; technical identifiers and
physical paths remain unchanged until their later Milestone G cutovers.

**Rejected:** inventing a replacement backronym. It would preserve a constraint that belongs
to the former name and make otherwise plain product copy harder to understand. Also rejected,
2026-09-24: describing Isotopy as an *app builder for the first version of a product*. A first
version is the narrow part; the product is aimed at everything after it.

---

## 2026-08-12 — A rejected decision informs the next attempt; a blocked one stops the loop

**Context:** two failures of the decision loop, observed the same day in the `dogfood`
project. An invented `executionPolicy` was rejected whole and the initiative died on one
string — `decisionError` was written and read by nobody but the status bar, and a restart
re-ran the stage against the frozen `run.task`, which never mentioned the rejection. And
runs `#10`–`#13` re-ran one composed pipeline four times, every one blocked because no
browser was available to QA, costing 3.44M input tokens: the Orchestrator was asking for a
verification-only re-run *in prose* each time, because `start_run` could not name a stage
and `launch` always began at the pipeline's first.

**Decision — the injection point is the workflow input, not the run record.**
`InputExtras.task` overrides `run.task` when `buildInput` assembles the workflow input, and
`OrchestrationHooks.restartTask` is what supplies it. `run.task` stays frozen: it is the
record of what the run began as, and rewriting it would make the stored history depend on
how many times a decision was rejected. The review context carries the same rejection, so a
re-reviewed run does not repeat the mistake either.

**Decision — a stage-targeted `start_run` starts a fresh run seeded from the settled one**,
rather than restarting the settled run in place. Restarting in place was the cheaper reach
(`restartRun` already seeds upstream outcomes and outputs) but it overwrites the very
evidence that justified the decision — the logs and outputs of the run that failed — and it
refuses a cleanly completed run, which is exactly the verification-only case. A fresh run
also gives the rail an honest second entry. The cost is that a carried stage would sit
`pending` forever, so `applySeededStage` marks a still-`pending` carried stage `skipped`
with a log line naming its source; the `pending` guard is what keeps a restart's real
upstream statuses untouched.

**Decision — the spin guard is derived, not persisted, and counts only blocked runs.**
`blockedLaunchRefusal` reads the tail of `Orchestration.turns` for consecutive `start_run`
decisions whose reviewed run ended `needs_attention` or `failed`. Three is the ceiling.
Counting *every* auto-launch would have capped a healthy initiative at three runs and broken
`continue_milestone` on an auto-running milestone at its fourth feature — the observed spin
was `start_run` against an unchanged environment, and that is what the rule names. The
prompts carry the primary fix (an unmet environment precondition is an `ask_user`, not a
verdict to re-run); the cap is the backstop for when the model does not follow them.

**Decision — a decision that cannot be acted on is refused before it is accepted.** The
first cut validated at launch time, inside the `act` catch that already recorded
`decisionError`. That is a dead end: `recordReview` has stored the decision as a turn by
then, so `hasTurnFor` discards the corrected decision of any re-review and `settledRuns`
declines to settle the run again — the initiative cannot recover from a refusal at all,
which is the failure this task exists to remove. `refusalFor` therefore runs at both
acceptance points, `consume` and `recordReview`, and a refusal records the reason with **no
turn**. Recovery is then the ordinary one: restart the run, and the rejection rides into the
next prompt.

**Decision — an initiative parked on the user gets its own answer channel.** Fix 3 tells the
Orchestrator to ask rather than re-run, which made an existing gap load-bearing: a question
raised by a lifecycle review reached the user as read-only text, because the run it reviewed
was terminal and `POST /runs/:id/messages` refuses a finished run. The only response
available was starting a new initiative, which supersedes the old one — the goal, the
approved team and every artifact discarded to answer a question. `POST
/orchestrations/:id/messages` answers the *initiative*: it routes to an `asking` stage when
one exists, and otherwise opens a fresh conversation turn carrying the goal context, the
approved team, prior run digests, the question and the answer. Rejected: keeping the
reviewed run alive in `asking` so the run-level channel could serve it — the run is over,
and holding a durable park open for a question about work that already finished puts the
lifecycle at odds with the record.

**Decision — a carried stage must exist in the settled run.** The run a decision is taken
against is not always of the composed pipeline: a conversation turn, a solo run, or a
milestone run can all be the settled run when a team is already approved. Seeding a stage
that run never had would mark a role `passed` with no output and let the roles after it
proceed as though the work were done, which is a worse failure than the one `fromStage`
exists to fix. Missing stages are named in the rejection.

**Rejected:** an automatic retry of a rejected decision — it spends a turn and hides a real
prompt bug behind it, and what it buys collapses once the next attempt is informed anyway.
A distinct stage outcome for "blocked on the environment" — it would touch `STAGE_OUTCOMES`,
the verdict parser, the UI and every step task that can be blocked, to express something the
review prompt can already state. Folding `interpretDecision` into `consume` — the two sites
are explained in the 2026-08-07 entry below; the rule kept is that no third site builds that
sentence. And loosening the decision schema: `.strict()` and the closed enums are what stop
an invented persona or a stage id that escapes the run directory. An invalid decision stays
invalid — it just stops being terminal.

**Amended 2026-10-05 (`TASK-182`): a refused review parks the initiative on its owner.** Keeping
the loop open had one gap. Status stayed `running` with nothing in flight, and the operator log was
silent, so `TASK-157`'s initiative looked like work in progress until someone read the status bar.
Now the initiative moves to `awaiting_user`, and the service logs it at `error`, in three cases:
a review leaves no decision for its run; a conversation turn's decision is refused (in `consume`,
including a turn opened by the owner's answer); or an accepted decision fails to launch. `parkedQuestion` turns the
rejection into the question, so the initiative's own answer channel opens a fresh Orchestrator turn
carrying the rejection and the owner's steer. Restarting the run still re-reviews it, as above.
**Rejected: stopping the initiative.** It would end the recovery this entry exists to keep, and
cost the goal, the approved team and their artifacts over one malformed block.

---

## 2026-08-12 — The Orchestrator is a conversation, not a tab

**Context:** an orchestration run opened on an `Orchestrator` tab — the 2026-08-05
placement this replaces — and put `Chat` beside it. The team proposal, the latest
decision and the child runs lived on one; the conversation those decisions were
about lived on the other. The product's own copy admitted the seam —
`LatestDecision` told the user to *"Answer in the Chat tab to continue."* A panel
that has to point at another tab to be usable is one panel too many.

**Decision:** an orchestration run has a single dialog. `runThread` merges the
orchestration's turns into the chat transcript on one timestamp ordering, the team
proposal becomes an inline card carrying its own **Approve & start**, and child runs
are linked where they were started. `RunTab` loses `"team"`; `OrchestratorPanel` is
deleted.

Two consequences worth stating, because both look like omissions:

- **A decision that already reached the chat gets no card.** `ask_user` arrives as a
  `run.messages` question answered by the composer directly beneath it. Rendering the
  decision as well would print the question twice — so the merge deliberately emits
  nothing for it, and nothing for `start_run`, whose child-run link already says it.
- **One Stop, not three.** `TeamController`'s `stop-initiative` already existed and is
  bound to the same handler the panel's button used. The inline card carries approval
  only. The task text asked for a Stop on the card; a second control in a scroll region,
  for an action that is always available in the bottom bar, is worse than the asymmetry.

**Rejected:** keeping a slimmer panel for the run timeline. The rail is a flat list
with no orchestration grouping, so it does not answer "what else is in this initiative"
— but an inline, chronological link answers it better than a sidebar ever did, and
`TASK-128`'s dogfood is where a real need for the overview would show up. If it does,
the rail is the place, not a panel.

**Interacts with `TASK-139`:** that task observed *"nothing reads `decisionError` but
`OrchestratorPanel`"* and plans to feed it back into the model. Its UI reader moved to
`RunStatusBar` rather than disappearing.

---

## 2026-08-12 — The harness and the model are asked, and default to the cheap end

**Context:** neither was ever put to the user. `HomeComposer` printed
`Engine: … — change in Setup` and posted whatever Setup held, so the two things a run
spends money with were decided somewhere the person starting it was not looking. The
user's report was that the Orchestrator changes harnesses; it does not — it proposes a
per-role `modelTier` and nothing else. The real gap was the missing question.

**Decision:** both are controls on the start screen, seeded from the project preference
and written back through it, so every start path keeps reading `preferredRunOptions`
unchanged. The default is per engine — `auto` for Cursor, whose own routing is the cheap
path, `fast` elsewhere — because a single global default cannot express "cheapest" when
a tier names different models per harness. Switching harness re-defaults the model for
the same reason, and either choice clears that engine's exact-model pin, since
`run.model` outranks a tier outright at execution and a stale pin would silently beat the
tier just chosen. A pin set in Setup is still honoured, and the composer now says so
rather than hiding it.

**Consequence:** the `orchestrate` stage is pinned to `deep`. It reasons about every
other stage, and an economical run default would otherwise put it on the weakest model.

**Rejected:** removing the Orchestrator's per-role tiers. It proposes over the user's
explicit choice now rather than over an invisible default, which is what `TASK-115`
wanted in the first place.

---

## 2026-08-12 — A stage names an action; the persona comes from its skill

**Context:** the stage box printed a persona from `agentForStage(stage.id)` — a table
keyed by **stage id** — and a label taken straight from the pipeline, where every
shipped label was itself a job title. The two agreed redundantly in static pipelines
("Software Architect / Software Architect") and disagreed outright whenever the
Orchestrator invented an id, which it does freely: it is given catalogs for `skill` and
`stepTask` and no list of legal ids. A role of `{id: "design", skill: "product-designer"}`
rendered as *Software Architect*, because `AGENTS["design"]` is one.

**Decision:** the persona is keyed off `skill`, which `team-composition.ts` already
validates against the catalog, so an invented id can no longer rename the person. The
label names the work — `Scoping`, `Architecting`, `Implementing`, `Verifying` — and
`orchestrate.md` says so with an action-phrased example, because the model copies the
example. Both directions are guarded: `bundled-skills.check.ts` fails if a shipped stage names
a persona that is not bundled or labels itself with an agent's title, and
`orchestrate-assignment.check.ts` fails if the assignment's example ever labels a role
after its worker again. Since 2026-10-11 the title comes from the agent's own file and is
recorded on the run's stage, not looked up in a table.

**Accepted cost:** `architecture` and `review` share a persona and so now share a glyph.
The action label distinguishes them, and `specColor` still keys on stage id, so they keep
distinct colours.

**Not migrated:** labels already written to disk. A run composed before this keeps the
job title the Orchestrator gave it; only its persona is corrected.

---

## 2026-08-11 — A model preset belongs to a role, not to a run

**Context:** a run picked one tier and every stage used it, so the Product Manager
restating approved scope reasoned as hard as the Architect choosing the design, and
dropping a run to `fast` to save money took the Architect down with it. `TASK-129`
made this fixable by replacing per-stage *model ids*, which turn over monthly, with
five presets a person and an agent can both reason about.

**Decision:** the preset lives on the **role** the Orchestrator proposes, travels
into the composed pipeline as `StageDefinition.modelTier`, and is seeded onto
`StageState` at run creation. A stage resolves `stage.modelTier ?? run.modelTier`,
so the run's tier remains the default and every existing pipeline behaves exactly as
before. The user sees and can change each role's preset in the team-review card
before approving, which is the only moment the whole team is visible at once.

**Rejected — a per-persona default table.** Mapping `software-architect → deep`,
`tester → fast` would make the feature work without the Orchestrator cooperating, and
would guess a cost trade-off on the user's behalf for personas they never configured.
An unset role follows the run, which is what it did yesterday.

**Rejected — presets on the static pipelines.** `pm-dev-test` and `full-delivery` are
shared constants; a tier authored into one applies to every run of it forever. The
field exists on `StageDefinition` so a static pipeline *could* carry one, but none
does.

**Consequence for limits:** a limit still parks the stage and waits for the reset,
and a tier only ever changes when the user asks for it in that dialog — nothing is
re-rung automatically once a run has started. But the user's choice has to reach the
stage they are unblocking: a blocked role pinned to `deep` would otherwise resume on
`deep` and hit the same limit again, because the fallback prefers the stage's own
preset over the run's. `resolveLimit` therefore writes the chosen tier to the blocked
stage as well as to the run. Later roles with their own preset keep it; later roles
without one follow the new default. For a pipeline where no stage carries a preset —
every static one — this is identical to the old behaviour.

**Amended 2026-10-05 (`TASK-191`): switching harness on a limit takes the owner's pin for the
new one.** The run's model id is dropped on a switch, because the new harness would not understand
it. Before this, nothing replaced it: a run switched from Claude Code to Cursor climbed Cursor's
tier ladder, even though Setup had pinned a Cursor model as the fallback. The pin is the only cost
cap, so `selectionAfterLimit` now takes the project's `engineModels` and uses the target harness's
pin as the run's model. With no pin it falls back to the ladder as before.

---

## 2026-08-11 — The product runs once per project, is shown in an iframe, and is driven by the agents' own browsers

**Context:** `TASK-138` had to show a user the thing a run built. The repo had no
embedding precedent — no iframe anywhere, no desktop shell — and dev servers
commonly refuse framing. The task's premise was that one surface could serve both
the user and an agent, since "showing the user and letting an agent look are the
same seam."

**Decision:** the shared seam is the **process and its URL**, not the rendering
surface. `ProductProcessService` owns one product process at a time, tagged with
its project, started only when asked. The UI frames its URL in an `<iframe>`; the
QA stage is handed the same URL through an `## Environment` block and drives it
with whatever browser capability its CLI has. This is what the established
harnesses converged on, recorded in [`embedded-preview.md`](./embedded-preview.md):
VS Code and Cursor frame localhost directly, while Cursor, Codex and Claude Code
all drive over CDP rather than through the frame.

**Rejected — a reverse proxy that strips framing headers.** It would make the
iframe work everywhere, and nobody ships it: VS Code's own guidance is that there
is no client-side workaround, and localhost dev servers do not set those headers
in the first place. It would also reverse the decision below that the server stays
a pure API. Instead the server preflights the ready URL once and reports the exact
header that refused, so the failure is legible rather than a blank rectangle.

**Rejected — Isotopy hosting a Playwright Chromium and streaming it to the UI.** This
is the one design where a single mechanism genuinely serves both consumers, and it
costs a server runtime dependency plus a browser download at install. Milestone F's
rule is to stop adding, and the agents already have browsers.

**Consequence for QA:** the persona no longer forbids agent-native browsers, and
`TASK-095` is answered rather than deferred — the half of it that survives is the
policy, now written into the persona: where no browser capability exists,
Playwright is the complete fallback and the CI authority. The step task also stops
telling QA to start servers and pick ports, which is the failure `TASK-117` hit
from the other side.

**Consequence for the lifecycle:** the product is **project**-scoped, not
run-scoped. This deliberately overrides `TASK-138`'s own wording, which asked for a
run switch to reach the kill: an initiative's child runs would then each kill the
preview the user was watching. They share one process instead, and a completed run
that changed files *restarts* it, so the preview is never the previous build. It
dies on explicit stop, on exiting by itself, on a start for another project, on
project switch, and on the `SIGINT`/`SIGTERM` hook this added to `index.ts` — which
had no shutdown path at all before.

**Project switch is enforced on the server, not in the browser.** `POST
/projects/:id/activate` stops a product belonging to any other project, and
`DELETE /projects/:id` stops one belonging to the project being removed. A client
that crashes, is closed, or never runs cannot leak a process this way, which a
cleanup living in a React effect could.

**Every lifecycle operation is serialized.** Start, stop, restart and the
post-run refresh run through one promise queue, because two of them interleaving
at any `await` can each conclude that nothing is running and launch a second
process that then holds the port invisibly. This is also what makes the
idempotent-start promise in the QA prompt true under concurrency rather than only
when the UI happens to disable its button.

---

## 2026-08-10 — Blast radius is delegated to each CLI's own reviewer, not brokered by the Orchestrator

**Context:** every engine ran effectively unrestricted, and the one alternative,
`acceptEdits`, degraded back to unrestricted on two of three engines. `TASK-138`
is about to start long-lived processes on a stranger's machine, so the system
needed an opinion about blast radius first.

**Decision:** a third permission tier, `autoReview`, asks each CLI to use **its own**
auto-review mode — Claude's `--permission-mode auto`, Codex's documented
`approvals_reviewer = "auto_review"` over a `workspace-write` sandbox — and falls
back to today's `skip` behaviour, with a stage-log notice, only where a CLI has no
such mode at all.

**How support is decided differs per engine, on purpose.** Claude's auto-review is
a *flag value*, and an unknown value is a hard CLI error, so it is probed from
`--help`. Codex's is *configuration* passed with `-c`, which has no help listing to
read and is tolerated when unrecognised — and its fallback is safe by construction,
because a build that ignores the key still runs sandboxed. Probing where a wrong
guess breaks the run, and relying on graceful config degradation where it cannot,
is the rule; a uniform mechanism would have meant either a needless subprocess or
an unsound guess.

**Rejected — gating Codex on a `--approve-for-me` flag**, which is what this change
originally shipped. The flag appears in third-party write-ups but is in neither the
CLI reference nor the 0.144.6 binary; the binary's own help text documents
`approvals_reviewer` and its `auto_review` subagent. Gating on it meant a requested
*safety* mode silently became `--dangerously-bypass-approvals-and-sandbox` — strictly
wider blast radius than the user asked for. Caught in review on PR #38.

**Rejected — routing approvals to the Orchestrator**, which is what the task
originally asked for. Only Claude offers a live channel (`--permission-prompt-tool`,
which requires bidirectional stream-json); `codex exec` has no approval channel at
all, and `runSubprocess` writes stdin once and closes it. Delivering it would mean
a new park/resume state and a rewritten subprocess seam inside the milestone whose
rule is *stop adding*. The channel remains buildable later; nothing here forecloses it.

**On degrading to `skip`:** it remains the fallback where a CLI genuinely has no
auto-review, because it is the mode the user would otherwise have chosen. It is
*not* used where a safer expressible option exists — the Codex correction above is
exactly that case, and the rule it settles is that a degradation must never widen
the blast radius beyond what was requested.

**Rejected — reaching Cursor's Auto-review.** It is real, but selected by the
`approvalMode` key in `~/.cursor/cli-config.json` rather than by a flag. Writing it
would break the standing rule that CLI config files are read, never written, and
would **persist past the run** — a crash mid-run leaves the user's global Cursor CLI
reconfigured by Isotopy. Relocating `CURSOR_CONFIG_DIR` instead risks relocating stored
auth, which cannot be verified without the CLI installed. Cursor reports
`unsupported` as a constant and says so.

---

## 2026-08-10 — What a run changed is measured, not reported by the agent

**Context:** a finished run said what it did in prose and left the files somewhere on
disk. Nothing in the system tracked file changes — no git integration, no watcher — and
the only file data was `listWorkspaceFiles`, a capped snapshot of *everything* in the
workspace, three clicks deep behind the Artifacts tab. `TASK-126`'s bar is that this works
for **every run, on every engine, with no project configuration**.

**Decision:** the change set is **measured by the server**. A snapshot of the project —
path, size and modification time — is taken when a run starts and again when it settles,
and the difference is what the run created, edited and deleted. When the project is a git
repository the snapshot baseline is kept but git answers instead, because it respects
`.gitignore` and, crucially, sees work the agent **committed**: a status-only reading of a
repository where the agent committed everything reports nothing at all. Both layers are
captured at baseline and the git one wins at read time — the same first-wins shape as the
model roster's `live → config → static`.

**Rejected: engine tool logs.** `StageActivity` already carries `Write`/`Edit` paths and
costs nothing to read, but only Claude's protocol adapter is known to emit them. "Every
engine" would have been a claim about Codex and Cursor that nobody had checked.

**Rejected: asking the agent to declare the files.** The `isotopy-run-artifacts` fence is
optional, is only produced for orchestration runs, and is prose. A run's own account of
itself is the thing being replaced, not the thing to build on.

**This does not reopen "the run view is derived from the log."** That rule governs the
*conversation* — prose, tool rows and notices all come from one derived ordering, and
nothing appends agent text to a second store. A change set is a run-level record like
`closeout`, `release` and `deployment`: measured once when the run settles, written where
those are written, and never re-derived from a log line.

**Consequence for the run lifecycle:** `runCompleted` became asynchronous and captures the
change set *before* it emits `run.completed`, because the UI stops the run's event stream
on that event. The client refetches the run once when it lands — a change set cannot arrive
through the event-sourced projection, and capturing after the emit would race the refetch.
Abort and interrupt keep their synchronous emit and capture during settle, so an aborted
run shows its changes when reopened rather than instantly.

**Revealing the folder is a server capability.** "One click away" is literal: `POST
/runs/:id/reveal` opens the run's workspace in Explorer, Finder or the freedesktop opener
through `runSubprocess` with an argument array. The endpoint takes **no path** — it
resolves the folder from the run it is scoped to, so no client-supplied path, absolute or
relative, ever reaches an OS shell.

## 2026-08-10 — Deploying a preview is Isotopy's job, not an agent's

**Context:** Full Delivery carried an SRE box whose step task told an agent to find the
project's deployment configuration, run it, verify it, and report. There was no such
configuration to find, so the box existed to end in `SKIP`. Milestone D had accepted that
deliberately — **ship the seam, not the automation**: keep the `release` and `deploy`
stages, let them report `VERDICT: SKIP` when nothing is configured so the pipeline
degrades honestly, and render no capability the product does not have (no deploy-URL panel
that is always empty). Removing the two stages until automation landed was rejected then;
this entry is where that seam was finally filled. Showing a user the product a run
built needs the same kind of fact — a start command, a readiness check, a port strategy —
which is why `TASK-138` will read the `ui` block rather than inventing its own.

**Decision:** project-owned commands live in `.isotopy/automation.json` — validation, UI
start, preview and production deployment — as executable-plus-argument arrays with
per-platform overrides, never shell strings. Isotopy executes the preview deployment itself:
any stage whose step task is `deploy-preview` runs deterministically from that
configuration, and no engine turn is spent. Keying on the **step task** rather than on
`pipelineId === "full-delivery"` is deliberate — an Orchestrator-composed team that gives
a role the same assignment gets the same deterministic behaviour, which is what makes the
step task the unit of meaning rather than the pipeline.

**Rejected:** letting the agent run the deploy command. It reads a configuration it did
not write, in a stage that costs money to reach, to do something with a blast radius —
and every failure mode becomes a prompt-engineering problem instead of a typed one.

**Rejected:** re-implementing a quality gate for deployment. The `delivery` execution
policy already suppresses `release` and `deploy` unless the run is whole; a second gate
would be a second thing to keep true.

**Production stays human-gated:** outside Full Delivery, outside milestone autorun, behind
a browser confirmation *and* a literal `DEPLOY PRODUCTION` string in the request body.
Preview automation is only safe to turn on because production cannot be reached this way.

## 2026-08-09 — A model choice is an intent, resolved per engine, not an id

**Context:** `TASK-117` lost a run to a model the account rejected — the shipped Codex
list offered `gpt-5-mini`, a ChatGPT-account login answered `400 — not supported`, and it
surfaced mid-stage after the user had waited. The first fix made rosters honest: resolve
live where the CLI allows it, mark bundled entries unverified, refuse an unoffered id
before a stage runs. Driving the app then showed the honest roster was still the wrong
surface — **Cursor's live list is 194 entries**, and every id in it turns over monthly.
Neither a first-time user nor an Orchestrator composing a team can track that; both can
say how much thinking a step needs.

**Decision:** what the system stores and reasons about is a **preset** on one effort
ladder — `auto · economy · fast · balanced · deep · max` (`economy` since 2026-08-23) —
resolved to a concrete `(model, effort)`
pair per engine at stage-execution time. The ladder borrows the CLIs' own
`low·medium·high·xhigh·max` vocabulary, which does not churn the way model names do, and
effort is a genuinely separate axis on two of three engines (`--effort` on Claude,
`-c model_reasoning_effort` on Codex; Cursor bakes it into the id). A preset that cannot
be satisfied *degrades* to Auto, which a raw id can never do — substituting is legitimate
precisely because the user asked for an intent. Setup always shows what the preset
resolved to, so the abstraction is never a black box. The three-layer roster
(`live → config → static`) stops being the UI surface and becomes what resolves and
validates a preset. A preset is engine-independent, so it survives switching harness; an
exact id stays available as a per-engine override behind a disclosure, and an override the
roster rejects is still refused at run start with a message naming Setup.

**Rejected:** *presets including a "coding" tier* — a real distinction on Cursor alone, and
on Codex and Claude it would be a label with the same model behind it, reintroducing the
per-engine divergence this task exists to remove. *A one-shot verification probe* to prove
an id works on the user's plan — it spends real tokens on every check, and Auto plus an
unverified badge covers the same ground for free. *Keeping the per-engine id bag as the
primary choice* — the stored value would go stale exactly as before, and per-step
assignment (`TASK-115`) would gain nothing to reason about.

**Known limits, stated rather than papered over:** the ladder is a maintained snapshot too,
just 3 engines × 4 rungs instead of 194 ids, and a wrong rung silently spends more than
intended — which is why the resolved model is always on screen. (Codex's efforts above
`high` were unconfirmed until 2026-10-21, when its own model cache listed them; since then
Max is GPT-6 Astra and no two presets resolve alike on any engine.) Cursor's config
file holds a CLI-managed object with a `"default"` sentinel, so hand-pinning an unlisted id
there is not a real escape hatch — it is unnecessary exactly where it does not work, since
Cursor is the one engine with a complete live roster.

---

## 2026-08-07 — The task board adapter caches where the board is, never what it holds

**Context:** every task-board operation re-probed `<root>/.tasks/config.json` and then
`<dataDir>/tasks/config.json` before doing anything, so a single closeout paid the
detection cost four times over.

**Decision:** `TaskBoardAdapter` is a class that resolves the board *location* once and
keeps it, while `config.json` and the state markdown are re-read on every call. The
split is deliberate: `.tasks/` is an external directory that a human, TaskPlanner, or
another agent edits between calls, so a cached `nextId` would hand out IDs that already
exist. Only a *positive* resolution is remembered — a project with no board is re-probed
next time, because a project can gain a `.tasks/` directory mid-session.

**Rejected:** caching the parsed `BoardConfig` alongside the location. It halves the
reads and reintroduces exactly the ID-collision bug that `nextTaskNumber`'s scan of the
board text exists to defend against.

---

## 2026-08-07 — A consumer that cannot use a stage's output is what fails the stage

**Context:** a `milestone-planning` run on Codex returned prose instead of a fenced
`isotopy-milestone-plan` block. `MilestonePlanConsumer` recorded `approvalError` correctly,
and the stage still passed — the run completed and the Orchestrator's review reported
work as delivered. `StageOutputConsumer.consume` returned `Promise<void>`, and consumers
ran *after* `interpretEngineResult` had already fixed the outcome, so a consumer could not
influence the status of the stage whose output it had just rejected. The same swallow was
live on `full-delivery`: its own test fixtures fed the closeout stage prose, and four
tests asserted a green run over an empty closeout.

**Decision:** `consume` returns `StageOutputRejection | undefined`, and
`settleStageOutput` turns a rejection into `NEEDS_ATTENTION` with the consumer's reason.
**Only a `PASSED` outcome is downgraded** — `interpretEngineResult` returns no output for
three different reasons, and widening past `PASSED` would run the closeout consumer on a
*crashed* stage and write a "Product Manager produced no closeout text" artifact for a run
where the agent never returned. Empty output reaches the consumers instead of
short-circuiting on length, so usability is judged by whoever claims the stage. The
closeout splits report errors from side-effect errors, and that split is deliberately
**not persisted** — `RunCloseoutRecord.validationErrors` keeps its exact current content.
A rejected stage keeps the verdict the agent claimed: the contradiction between a claimed
`PASS` and a rejected artifact is the evidence a reader wants.

`OrchestrationService.consume` returns a rejection that is unreachable today — a
`decision`-protocol stage can never arrive at `PASSED` with unparseable output, because
`interpretDecision` has already caught it. It exists so the seam is uniform; do not go
looking for the test that covers it.

**Rejected:** a `claims()` predicate on the seam — a second thing to keep in sync with the
guard already at the top of every `consume`. Persisting `sideEffectErrors` on
`RunCloseoutRecord` — a core schema change, a `CloseoutPanel` change and every historical
`closeout.json`, to express something no reader needs. Downgrading inside
`captureStageOutput` — that would make the run service decide stage outcomes, which is
`stage-execution`'s job. Failing on task-board or cleanup errors — those are the board's
problem, not the report's. Treating an omitted source task as fatal — `validateSourceTaskOutcome`
already repairs it into `unresolvedTaskIds` before recording it, so failing on it would
turn a complete, correctly-recorded closeout red: this bug with the sign flipped. And
downgrading `SKIPPED` — an explicit skip is stated intent, not a silent swallow.

---

## 2026-08-07 — Asking is a stage property; resuming is an engine one

**Context:** `canAsk` required `isConversational(engine)`, and only Claude Code and Codex
were declared conversational because only they can resume a CLI session. The consequence
was silent and bad: on Cursor an `ask_user` decision was *dropped* by
`interpretDecision` — the orchestrate stage passed, `orchestrationStatusFor` still moved
the initiative to `awaiting_user`, and the run that should have held the question was
already finished. The UI then offered "Answer in the Chat tab" against a terminal run.
An initiative could reach a state with no exit but Stop. TASK-117 found this before the
first Cursor run, not after.

**Decision:** whether an agent may stop and ask is a property of the **stage**
(`interactive`, bounded by `maxTurns`) — never of the engine. Session resume is an engine
capability and now affects only *how* the next turn is delivered: with a session id the
answer is sent bare, as before; without one the stage is re-prompted with
`buildContinuationPrompt`, which replays the assignment plus every question and answer so
far. The `conversational` flag and `isConversational` are deleted rather than left as a
field nothing branches on.

This refines 2026-07-27, when asking first shipped: an agent that asks resumes its CLI session,
through `resumeSessionId` on one `run()` rather than a second `resume()`, because re-running the
stage would pay for the investigation twice per question. Resuming stays the first choice
wherever the engine supports it. Two rules from that entry still hold:

- **Asking is its own run state,** not the gate state — reusing `awaiting` would make "Approve"
  mean two different things. A parked run keeps its project slot, exactly as a gate does.
- **Capabilities are verified against the installed CLI, never asserted from documentation** —
  a capability claimed from docs alone fails silently at runtime.

**Rejected:** refusing to start an orchestration on a non-conversational engine. It would
have made the dead end loud instead of silent, but it also concedes a third of the engine
roster for a limitation that costs one prompt-builder to work around — and it would have
kept "can resume" and "may ask" fused, which is the actual modelling error.

---

## 2026-08-06 — Stopping is two levels, and both live in the bottom bar

**Context:** the server has had both kill switches since the Orchestrator landed —
`POST /runs/:id/abort` and `POST /orchestrations/:id/stop`, the latter aborting the
orchestration's non-terminal runs. The UI exposed neither reliably. Abort rendered only
for `running | awaiting | blocked`, so the two states a user is most likely to walk away
from — `pending` and `asking` — offered no way out, and the initiative-level stop was
buried in the Orchestrator tab.

**Decision:** the bottom bar is the surface that answers "how do I stop this?", because it
is the only always-visible chrome. Abort is offered for **every** non-terminal run status,
derived from `isTerminalRunStatus` rather than a hand-listed set that a new status can
silently fall out of. Beside it, **Stop initiative** appears whenever the attached run
belongs to an orchestration that is not stopped — including after that run settles, since
a live Orchestrator will otherwise start the next one. Two controls, because aborting a
run inside an initiative is a legitimate act that leaves the supervisor running.

**Rejected:** a single stop button that guesses the level from context — it makes the
broader, irreversible action the accidental one.

---

## 2026-08-06 — RunService split, and stage logs live only in events

**Context:** `RunOrchestrator` had grown past 1700 lines and its name collided with
the Orchestrator product concept that now sits *above* it. Stage logs were also
written twice — into the persisted run snapshot and into the `events` table.
Measured on a full-delivery-sized blob (9 stages × 400 log lines): 467 KB per run
with logs inline, ~94 MB for 2001 runs, and **896 µs** to serialize+UPDATE the
whole run per log line versus 485 µs to append one event row. That cost is why a
150 ms debounce existed around every log.

**Decision:** rename to `RunService`, split into `RunStore` (cross-project read
model + persistence), `MilestoneService` (milestone CRUD and proposal store), and
`RunService` (run lifecycle + `RunProjection`). Persist snapshots without
`stage.logs`; rehydrate logs from `stage.log` events on load; flush immediately.
`utils/` is defined by the Isotopy-concept test — if the file would make sense in
another product it is a util; if it names a run/milestone/stage/persona/task board
it is `schemas/` (boundary parse), `domain/` (other pure), or `services/` (I/O).
Boundary parsers live at top-level `src/schemas/` (not `domain/codecs/`) — they
sit next to `routes/` as the ingress validation layer. Guard placement with
`packages/server/test/structure.spec.ts`.

**Rejected:** folding the global `runs` map into `RunRepository` — repositories are
per-project, while run ids are looked up without a project header for SSE. Also
rejected: defining `utils/` as "small files" — that invites domain-shaped helpers
to drift out of `domain/`.

---

## 2026-08-05 — Home leads with the Orchestrator

**Context:** Milestone E gives the product a top-level Orchestrator, but the UI had no
reference to it at all — the home screen offered only a fixed pipeline and a milestone
planning shortcut, and the `/orchestrations` endpoints were unreachable from the browser.

**Decision:** the home composer opens in Orchestrator mode; the fixed pipeline composer is
one click behind `choose-pipeline` and otherwise unchanged. Where the Orchestrator itself
shows was first an extra tab on its run, and is now the run's single conversation — see
2026-08-12.

---

## 2026-08-05 — Every settled run is reviewed by its Orchestrator, and the review is what routes the next phase

**Context:** a composed team run produced nothing durable. `CloseoutConsumer` is bound to the
`full-delivery` pipeline's `closeout` stage, so a `team-*` run ended with its outputs in memory
and no record a later run could read. Meanwhile the Orchestrator's `start_run` and
`delegate_milestone_planning` decisions were recorded and never acted on, and milestone chaining
picked the first `ready` feature without consulting anything the finished run had learned.

**Decision:** the Orchestrator reviews **every** run it owns, as a durable task of that run's own
workflow, immediately before the run is marked complete. The review turn returns two
independent fenced blocks — `isotopy-run-artifacts` and `isotopy-orchestrator-decision` —
each read on its own, so a malformed report never costs a sound decision. A review that fails
outright is never fatal: the run's work is already done, and only the review is lost.

**Launching happens after the admission claim is released, never inside the review.** The
per-project claim is held for the whole of a run, and the durable runtime gives each project one
worker, so acting on a decision from inside the run that produced it would deadlock against
both. `recordReview` therefore only persists; `settleCompletedRun` dispatches the decision after
`releaseRun`, in the ordering the previous `autoRunNext` chaining already depended on. This is
the same reason `consume()` records rather than launches: an Orchestrator conversation turn is
captured while its own run still holds the claim.

This is the run-completion seam that TASK-120 rejected. It was right to reject it then —
superseding already solved the problem it would have addressed — and it earns its place here,
because there is no other point at which the claim is free and the decision is known.

Milestone chaining now routes through the Orchestrator. `completeMilestoneRun` keeps the feature
bookkeeping and no longer starts anything; a new `continue_milestone` decision does, and
`milestone.autoRunNext` survives as the gate that decision must respect. A named `featureId`
lets the closeout's `nextRecommendation` influence *which* feature runs next — the first thing
in the system to read that field, which until now was parsed, persisted, rendered, and ignored.

**Rejected:** making the Orchestrator the sole closeout author by dropping the `full-delivery`
closeout stage — it is a behaviour change to a shipped pipeline for no gain, since a closeout
that already exists is cheaper to condense than to reproduce.

---

## 2026-08-05 — The Orchestrator is a persisted project supervisor, not a resident workflow

**Context:** specialists must route questions through the Orchestrator, but the Orchestrator
also supervises several runs and outlives each one. Keeping its original conversation workflow
resident would occupy the project's single durable worker, while a separate broker workflow or
admission lane would create another lifecycle without solving concurrency.

**Decision:** each project has at most one non-stopped Orchestrator aggregate. Every ordinary
run is attached to it, and a run that finds none creates it from its own task. The aggregate
persists goal, approved team, owned runs, lifecycle decisions, mediation turns, and stop
history, but no process stays resident between decisions. On legacy startup, the newest active
aggregate survives and older duplicates are retired before their owned work can resume.

Question mediation runs as durable tasks inside the asking specialist's existing
`PipelineWorkflow`. Each task uses the specialist run's engine configuration, limits,
cancellation, logging, and usage accounting while loading the Orchestrator persona and its
aggregate context. An escalation uses the existing `asking` state and event wait; the answer is
then routed in a second durable mediation task before the same specialist session resumes.
Broker decisions are a separate append-only part of the aggregate and never change its
lifecycle status or latest lifecycle decision.

Stopping retains the aggregate and artifacts but releases it as the active supervisor. An
explicit stop aborts its non-terminal owned runs; a typed `stop` lets the conversation turn that
issued it finish naturally.

**Rejected:** a message queue, a second OpenWorkflow worker, a long-lived supervisory
`PipelineWorkflow`, admission lanes, and direct-to-user fallback. They either duplicate durable
state, imply concurrency the per-project worker does not provide, or bypass the mandatory
mediation invariant.

---

## 2026-08-05 — Mandatory mediation bootstraps and supersedes; it never refuses

**Context:** the first cut of the invariant above enforced it as an admission gate — a run that
found no active Orchestrator was refused with `409`, and a second `POST /orchestrations` was
refused the same way. Both refusals were unreachable states in practice. The UI has no
orchestration surface at all, so the first gate meant every "Start run" in a fresh project
failed with an instruction the user had no way to follow. And because no orchestration status is
terminal — `activeFor` treats anything that is not `stopped` as active — the second refusal made
a project permanently single-goal once its first Orchestrator finished.

**Decision:** an invariant the user cannot satisfy is a deadlock, not an invariant. Ownership is
therefore established rather than demanded. `startRun` and `restartRun` call
`QuestionMediator.ensureActive`, which returns the active aggregate or creates one from the run's
own task; neither path can fail on ownership. `POST /orchestrations` terminates the active record
and starts the new one, so superseding is how a project moves to its next goal. A restart adopts
its run into the currently active Orchestrator instead of refusing a run whose supervisor
stopped.

Mediation itself is unchanged and still mandatory: every specialist question goes through the
Orchestrator. What changed is that nothing has to be set up first.

**Rejected:** building the orchestration UI as part of this change (larger, and the deadlock
needed closing regardless), and a terminal `completed` status with a run-completion consumer
seam (correct, but it adds a lifecycle hook to `RunOrchestrator` to solve what superseding
already solves).

---

## 2026-08-05 — A composed run carries its own pipeline definition

**Context:** `TASK-110` turns an approved team proposal into a runnable pipeline. Until now
every pipeline was a frozen constant: `getPipeline` resolved an id against `DEMO_PIPELINES`,
and `RunState` persisted only `pipelineId` and `pipelineName`. A composed team belongs to
one orchestration and exists nowhere in that constant, so a composed run had no way to
resume after a restart, and `restartRun` would have told the user its pipeline no longer
exists.

**Decision:** a run freezes its own definition when the catalog cannot resolve it —
`RunState.pipeline?: PipelineDefinition`, written by `createInitialRunState` only when
`findPipeline(pipeline.id)` returns nothing, and read back through `pipelineForRun()`. Built-in
runs are unchanged on disk. The definition types in `core/pipelines.ts` are now inferred from
a zod schema rather than hand-written, because the field is persisted and had to be validated
on load anyway.

**Rejected:** a registry on `OrchestrationService` that `RunOrchestrator` consults through a
resolver seam. It keeps `RunState` smaller, but it puts a cross-service lookup on the reload
path — where the orchestration may not have loaded yet — and it lets a later edit to a stored
team retroactively change what a finished run says it did. A run is a historical record; the
definition it executed belongs to it.

**Also rejected, and worth recording because it was planned and then removed:** giving
`active_runs` a `(project_id, lane)` key so an Orchestrator conversation could hold a claim
alongside a working run. The premise was that a parked conversation blocks the composed run,
and it is false — `propose_team` completes the conversation run, since only `ask_user` and
`escalate_to_user` park. Lanes would also not have produced concurrency on their own: the
durable runtime runs one worker per project, so a second admitted run queues rather than
executes. TASK-120 consequently keeps no resident Orchestrator workflow: only its on-demand
mediation turns execute inside the asking specialist's `PipelineWorkflow`.

---

## 2026-08-04 — The Orchestrator is a persona that brokers other personas' questions

**Context:** Milestone E adds a top-level entry point that talks to the user, composes a
team, and decides what runs next. Two things about it were open: whether it is a new kind
of thing, and what happens when one of its specialists needs to ask something. Today an
`interactive` stage's `QUESTION:` parks the run and goes **straight to the user** — nothing
sits in between — which means every clarification a Developer needs interrupts a human,
including ones already answered by the approved scope.

**Decision:** the Orchestrator is an ordinary persona — same markdown, same skill layering,
same engine adapter — with two extra abilities. Its turn ends in a typed decision the system
executes rather than a `VERDICT:` line, and it sits between the other personas and the user:
it answers a specialist's question itself when the answer follows from the goal, the approved
team, or an earlier run's artifacts, and escalates when it does not, when answering would
change agreed scope, or when only the user holds the preference. The reach is every
interactive stage in a project that has an Orchestrator, not only orchestrated runs.

A stage now declares its own output protocol (`verdict` | `decision`) instead of the
interpretation being keyed to a stage name, so the second ability needed no new machinery:
`ask_user` drives the same durable park `QUESTION:` already drove. TASK-109 ships the
contract for all eight actions; TASK-120 wires the three brokering ones.

**Rejected:** making the Orchestrator a new kind of actor above the persona catalog — it
would have needed its own loading, overriding, and engine path, all duplicating what
personas already have, to express a difference that is really about output. Also rejected:
keeping `QUESTION:` as the Orchestrator's way of asking and letting `ask_user` be an alias.
Two ways to ask means two things to keep in step, and the transcript could no longer
distinguish the Orchestrator's own question from one it passed on.

---

## 2026-08-04 — An orchestration is its own aggregate, and stage output reaches it through a seam

**Context:** the orchestration conversation needed somewhere to live. Parking the decision on
`RunState` was cheapest, and reusing `Milestone` was cheaper still, but `TASK-112` makes each
phase of an initiative a separate run with earlier runs kept as finished records — which is an
aggregate that owns runs, exactly as a milestone owns features. `Milestone` is the wrong home
because the Orchestrator can *delegate* milestone planning; it sits above it.

Separately, `RunOrchestrator.captureStageOutput` already branched on `pipelineId` twice — once
for the milestone plan, once for the closeout. A third branch would have made the pattern the
design.

**Decision:** `Orchestration` is its own aggregate with its own table, repository, and single
writer (`OrchestrationService`). Stage output reaches every aggregate through a
`StageOutputConsumer` seam: the orchestrator writes the run read model and the handoff, then
hands the output to registered consumers. `RunOrchestrator` stays the single writer of the
*run* read model and stops knowing which pipelines mean something to which aggregate.

**Rejected:** deferring the aggregate to `TASK-112` — the decision contract would have been
reshaped once it landed, and the reshape is the expensive part. Also rejected: growing
`RunOrchestrator` with orchestration state; at 1600 lines it already owns runs and milestones,
and a third responsibility keyed off pipeline ids is how a god class is built.

---

## 2026-08-04 — Generators and framework are shared; everything else is duplicated

**Context:** the first pass at the AAAAA sweep read "don't repeat yourself" as the
governing rule and invented a layer of small helpers — `textOf()`, `closeoutOutput()`,
`dashboardWithTwoFeatureRuns()` — to remove duplication between tests. That is the exact
instinct the article opens by warning against, and it produced tests a reader could not
understand without opening three other places in the file.

**Decision:** two things earn a shared home — **generators** (partial in, whole object
out) and the **framework for external interactions** (the fake engine, fake streams, route
seeding, app bootstrap, HTTP verbs, pollers, and drivers that walk a pipeline through the
real system). Everything else is written inline, duplication and all.

A one-line function lifted out of a test is worse than the duplication it removed. What
makes inlining affordable is the generator: `run({ status: "blocked" })` says what it
produces *at the call site*, so a test can be explicit without being long. That is why
deduplicating a generator is right — four had drifted into two copies and were collapsed —
while extracting a one-liner is not.

The same rule settles render wrappers. `renderThing(x)` hides the Act behind a name; a
props generator keeps `render()` in the test and puts the spies on the generated props.

**Rejected:** a `support/domain/<Type>.ts` layer holding accessors like
`findFirstFeatureId`. Once one-line accessors are inlined, what remained was generators —
and `run-fixtures.ts` / `milestone-fixtures.ts` already say that. A new folder would have
been one more layer to explain for no content.

**Consequence:** twelve helpers were deleted, ten of them added by the sweep this reverses.
`fixture()` in the closeout tests was split, because a setup that builds six unrelated
things is a symptom of tests that are not granular about what they need, not a thing to
tidy.

---

## 2026-08-04 — The testing standard is generated, and enforced by lint

**Context:** AAAAA was described in `docs/testing.md` but practised in 10 of ~60 test
files. A standard that lives only in a doc no agent reliably opens is a suggestion, and
the doc had drifted to carry two of the article's rules rather than its actual thesis —
that logic belongs in the application, not the test.

**Decision:** the transferable half of the standard is a `gen:` block in
[`testing.md`](./testing.md), emitted into both the `write-tests` Claude Code skill and
the shipped QA Engineer persona — the same generator, and the same drift check in CI,
that Architect already uses. The split is strict: `testing-shared` ships into arbitrary
repositories, so `FakeEngine`, `harness.ts` and `ISOTOPY_HOME` stay in `testing-skill`.

**"No logic in a test body" is an ESLint rule**, not a review note: `if`/`for`/`while`/
`try` inside a `test()` or `it()` callback is an error under `packages/*/test/**` and
`packages/ui/e2e/**`, with `**/support/**` exempt because that is where the loops belong.
Writing it as a lint rule found two violations in `e2e/` that a manual sweep had missed.

**Rejected:** hand-writing the skill beside the doc — two copies of a standard drift, and
the shipped persona (which said nothing about *how* to write a test) is exactly the second
consumer that makes generation worth its machinery.

---

## 2026-08-04 — `main` merges only on green CI, with admin bypass

**Context:** nothing stopped a red branch reaching `main`; CI reported, but did not gate.

**Decision:** a GitHub ruleset requires a pull request and four passing checks (`checks`,
`e2e`, `windows-latest core checks`, `macos-latest core checks`) before merge. The
settings are recorded in [`testing.md`](./testing.md#merge-protection) because they live
on GitHub, not in this repo, and an unrecorded server-side setting is one nobody can
review or restore.

**Repository admin keeps bypass.** A hard gate with no escape hatch puts a CI fix behind
its own broken CI. "Require branches to be up to date" stays off: with four jobs and a
single maintainer it forces a rebase-and-rerun on every merge for no real safety gain.

**Rejected:** requiring status checks without requiring a PR — it gates nothing that a
direct push does not simply skip.

---

## 2026-08-03 — Machinery is declared, not inferred from a log level

**Context:** the transcript decided a line was a tool call by testing
`level === "run" || level === "warn"`. Three unrelated things shared that level —
real tool calls, engine chatter like "Developer online", and the orchestrator's
own notices — so all three were classified as machinery and hidden from the chat.
A run parked four hours on a plan limit therefore said nothing in the
conversation, which contradicts treating a limit as a wait rather than a failure.

**Decision:** an adapter that knows a line is a tool call says so. `StageLogEntry`
carries an optional `StageActivity` — `tool`, `tool-error`, or `engine` — with the
tool's name and detail as data rather than only baked into the rendered message.
The transcript reads that structure; a `run` or `warn` line with no declared
activity is a notice and reaches the chat.

This is the same rule already recorded under "the run view is derived from the
log, never a second source": the chat/log split must be structural, never a proxy
like a log level, *because a proxy rots the day an adapter rewords a string*.

**Consequence:** the plan-limit wait, the resume line, and "no skill found" are
now visible in the chat, which is where a reader is looking when a run goes quiet.
The rendered message is kept alongside the structure, so persisted history stays
readable and `LogsPanel` is unchanged.

---

## 2026-08-03 — A shape and its codec are one definition

**Context:** `RunEvent` was declared in core as a flat interface with nine
optional fields while `run-persistence.ts` modelled the same event as a strict
15-arm discriminated union. Both were correct in isolation; neither could see the
other. The emitter and the UI therefore guarded against states the schema already
proved impossible, and closeout and the milestone proposal had each accumulated
three definitions of one shape.

**Decision:** zod is a dependency of `@isotopy/core`. A shape is defined once, as a
schema, and its TypeScript type is `z.infer` of that schema. This extends the
rule already in force for runtime value lists — exported `as const`, defining
their unions — from lists to shapes.

**Rejected:** keeping schemas server-side and annotating them `z.ZodType<T>`
against a hand-written type. That annotation is checked covariantly on the output
type, so a union missing an arm still satisfies it — which is precisely how
`RunEvent` drifted. It cannot catch the failure it appears to guard.

**Consequence:** core shapes must stay transform-free, because `z.infer` yields
the *output* type and a transform makes the derived type dishonest about what the
schema accepts. Normalisation that belongs to an agent boundary — deduping string
arrays, rewriting severity prose — stays in the server, which is the same line
drawn under "Strict for what Isotopy writes, salvaging for what an agent writes".

**Where this stops.** A schema earns its place where untrusted data crosses a
boundary at runtime — SQLite reads, HTTP request bodies, engine JSONL, agent
fenced blocks. Everywhere else a plain type is the whole contract, and deriving
one from a codec that validates nothing buys no safety while costing a runtime
object. `EngineLimit` is the worked example: produced by `detectEngineLimit` and
consumed in-process, so it is an interface, while `RunLimit` — persisted, and
carried on `stage.blocked` — keeps its schema.

Three `z.ZodType<T>` pairs survive on purpose, all of them request-input codecs
whose type the browser also imports: `projectPreferencesUpdateSchema` (whose
legacy-alias transform means input and output genuinely differ),
`engineConnectionUpdateSchema`, and `resolveLimitSchema`. Collapsing those means
core absorbing HTTP-input shapes and their trimming, which is a different
decision from this one and has not been taken.

---

## 2026-08-03 — A plan limit is a wait, not a failure

**Context:** every harness eventually says "you've hit your session limit · resets
4:30pm". Isotopy treated that as a dead run: three adapters pattern-matched it into a
friendlier string that still flowed to `stageFailed`, the reset time was logged and
discarded, and recovery meant a human being present to press Restart — which re-ran the
whole stage. The one thing the machine knew (*when* it could continue) was the one thing
it threw away.

**Decision:** a limit is its own outcome. Adapters return `limit` on `EngineRunResult`
instead of prose, `STAGE_OUTCOMES.LIMITED` carries it through `interpretEngineResult`,
and the workflow parks the stage on its `limit` event, waiting with a timeout of the
time to the reset. A timeout means the reset passed; an event means the user chose. The run survives a hard process kill parked, because the durable runtime
stores the wake time in its SQLite file rather than in a timer — the "durable sleep
(TASK-061)" case the runtime was chosen for.
Three consequences worth defending:

- **`blocked` is its own status**, in both `StageStatus` and `RunStatus`, never
  `awaiting`. Reusing the gate state would make one "Approve Gate" button mean two
  incompatible things, and the same mistake `asking` was split out to avoid.
- **No retry budget.** A stage parks as many times as it takes. A budget would fail an
  overnight run at 3am for the crime of spanning two reset windows, which is exactly the
  case this exists for. The attempt count is shown in the popup instead, so a
  mis-detected limit is visible rather than silent.
- **A parked run keeps its project's admission slot.** Admission is per project, and a
  limit is account-wide: a second run would hit the same wall immediately. Releasing and
  re-admitting also invents a failure mode where re-admission is refused after a
  four-hour wait and the run dies having waited for nothing.

Running out of prepaid credit is deliberately *not* a limit and still fails the run —
waiting never clears it. Switching connection mode is likewise not a resolve choice: the
connection is read from `SettingsStore` on every turn, so the modal writes settings and
then resumes with `retry-now`.

**Rejected:** a durable sleep for the wait. It wakes on time but cannot be interrupted, and
half the point is that the user may switch to a cheaper model rather than wait. An event
wait with a timeout is both.

---

## 2026-08-03 — Strict for what Isotopy writes, salvaging for what an agent writes

**Context:** rule **A7** says a codec rejects a malformed record whole rather than
repairing fields. Applied to LLM output that rule destroyed real work: the closeout
agent writes `"non-blocking"` where the enum demands `non_blocking`, and *any* schema
slip discarded an entire run's findings, task drafts and classification.

**Decision:** the boundary, not the shape, decides the strictness. An Isotopy-owned record
— persisted JSON, settings, the project registry — validates completely or is rejected
with path-aware issues. An **agent-authored or vendor protocol** is salvaged: known
spellings are normalized, a failing field or array element is dropped alone, unknown
keys are reported rather than fatal, and everything discarded is named in
`validationErrors` for the UI to show. The same shape can therefore have two codecs —
the closeout block is salvaged on the way in and strict on the way to disk, with a
round-trip test holding the invariant that salvage output still satisfies the strict
schema.

**Rejected:** retrying the agent on a schema failure. It costs a second call every time,
and still answers a second failure with nothing.

**Amended 2026-08-03:** two codecs never meant two definitions. The shape now lives once
in `@isotopy/core` as `CLOSEOUT_SHAPE`, transform-free, and the agent boundary overrides
only the fields whose input contract differs — trimming, deduping, severity prose. This
closed a real defect the duplication had hidden: the persisted-run codec was importing
the *agent-lenient* closeout schema, so Isotopy's own records were being validated against
rules written for an LLM, silently accepting and rewriting `"Non-Blocking"` on the way
out of SQLite.

---

## 2026-07-31 — A blocking quality finding is not a crash

**Context:** a quality stage reporting `VERDICT: FAIL` is recorded as a `failed` stage so
the run ends `needs_attention`, but the pipeline deliberately continues to closeout. A
review that found a real problem looked identical to an engine that died.

**Decision:** `needs_attention` is a first-class outcome, distinct from failure, all the
way to the UI — the pipeline continues, closeout still runs and still writes follow-up
tasks, release and deploy are suppressed, and the stage renders amber rather than red.
Resolving one is an explicit **acceptance** (`POST /milestones/:id/features/:id/accept`)
that stamps who accepted it over which open findings, not a status edit — so a finalized
milestone can be read back to distinguish what a run completed from what a human waved
through. Blocking findings do not block acceptance; the alternative strands a milestone
on a false positive with no way out.

**Rejected:** widening `StageStatus` in `@isotopy/core` so the colour could differ. The
persisted status is what the durable workflow branches on, and every runtime consumer
would have to handle a case that exists only for presentation.

---

## 2026-07-31 — Two testing rules the dogfood paid for

**Context:** Milestone D was closed on a live Full Delivery run rather than on tests
alone, and the run found what the suite could not.

**A restart test that does not confirm the run was non-terminal at the moment of the kill
is not a test.** Two durable-resume attempts verified nothing — the run had already
finished before the server was killed. Only a *timed* kill, with a stage mid-flight,
proves anything.

**Where an LLM fills a typed contract, a fixture-based test proves the parser and nothing
about what the model emits.** Every component test passed while the closeout defect
reproduced on 3 runs out of 3, because the fixtures were valid by construction.
Schema-shaped prompts need an example of *every* enum value.

---

## 2026-07-29 — Runtime schemas own every untrusted boundary

**Context:** routes asserted generic request bodies, persisted runs were trusted after a
single id check, adapters cast vendor JSONL before traversing it, and nested helpers
silently dropped invalid entries — so service code received plausible but incorrect data.

**Decision:** focused Zod codecs own every untrusted boundary — HTTP, settings, project
registry, TaskPlanner config, persisted records, AI output and engine JSONL. Domain and
service code receives validated types and never re-traverses `Record<string, unknown>`.
Engine codecs emit one shared normalized update shape so adapters never touch vendor
objects. Runtime value lists are exported `as const` and define their TypeScript unions.
ESLint enforces the boundary by rejecting typed `c.req.json<T>()` and casts around
`JSON.parse` in server source.

**Rejected:** one universal schema module — HTTP, persistence, TaskPlanner and each
vendor protocol change independently.

---

## 2026-07-29 — Absent and `undefined` are the same domain state

**Context:** `exactOptionalPropertyTypes` forced callers to distinguish a missing property
from a property explicitly set to `undefined`. Isotopy gives those no different meaning, so
the flag produced `T | undefined` fields and conditional assembly protecting no invariant.

**Decision:** the flag is **off**. A value that may be absent is `field?: T`; callers may
omit it or pass `undefined`. `null` is reserved for an explicit cleared state.
`noUncheckedIndexedAccess` stays **on**.

---

## 2026-07-29 — Pure logic lives in a domain layer, grouped by what it parses

**Context:** rule A3 wants pure logic out of services. `@isotopy/core` looked like the home,
and Markdown building was happening inline inside services that were also doing I/O.

**Decision:** `@isotopy/core` stays the *shared* contract imported by the browser UI —
prompt builders and persona text have no business in the client bundle — so server-only
pure logic lives in `packages/server/src/domain/`, with Markdown parsing and rendering
grouped by format under `domain/markdown/`. Services own I/O and orchestration;
repositories store already-rendered content and know nothing about its format.

**Rejected:** one universal Markdown builder — task-board grammar, agent prompts and
closeout artifacts change for different reasons.

---

## 2026-07-29 — Milestones begin as an approved Product Manager proposal

**Context:** a user can describe an outcome more easily than a delivery backlog. Creating
tasks during an unfinished conversation would turn guesses into durable project work.

**Decision:** milestone planning is a dedicated Product Manager conversation whose
validated proposal is persisted as a draft, revisable by chat or direct edit, and creates
or links tasks **only after explicit approval**. One feature is one Full Delivery run and
may group several tasks. Existing TaskPlanner work is reused; missing work is created
idempotently through TaskPlanner's own board API (2026-09-22).


---

## 2026-07-28 — Personas are identities; step tasks are assignments

**Context:** the Full Delivery preset needs conditional design and deployment, continued
QA after a blocking review, suppressed release work, and a closeout even after engine
failure. One human role also performs more than one assignment — Product Manager plans
and closes; Software Architect designs and independently reviews.

**Decision:** personas are stable identities while step-task Markdown defines each
assignment, so Full Delivery reuses Product Manager and Software Architect instead of
inventing Code Reviewer or Engineering Manager personas. Workflow control is **declared**
through `executionPolicy` — quality work may continue after `VERDICT: FAIL`, delivery work
is suppressed by any blocker, closeout is the only paid stage allowed after a runtime
failure — never by hardcoding stage ids, which would couple control semantics to today's
labels and make a renamed pipeline silently unsafe.

---

## 2026-07-28 — Persona and prompt text is Markdown, and ships as an asset

**Context:** persona text began as TypeScript template literals, which diff badly and let
a stray backtick break the build. The first fix generated one TS module, which still
duplicated every persona inside a literal.

**Decision:** the source of persona and step-task text is Markdown on disk, read directly
at runtime; the build copies it into `dist` with a platform-neutral script. The Architect
persona and its Claude Code skill are the one generated pair, emitted from named `gen:`
blocks in [`architecture.md`](./architecture.md), with `pnpm gen:skills --check` failing
the build on drift. Adding a persona is dropping in a file.

**Rejected:** a documented "edit both copies" rule — zero enforcement, drifts silently.

---

## 2026-07-28 — The run view is derived from the log, never a second source

**Context:** the obvious way to build a conversation is a `messages` table the agents
write to as they speak — which would duplicate what adapters already report through
`onLog(level, text)`, where the prose/tool distinction already exists.

**Decision:** one derived ordering feeds every view. `buildTranscript(run)` maps stage
logs onto agent prose, tool rows and notices and merges in `run.messages`, which holds
**only what the user typed**. Chat is that same ordering filtered **structurally** — on
`kind: "tool"`, never on matching prose, because prose matching rots the day an adapter
rewords a string. One writer, one ordering, and no way for two views to disagree.

**Numbers travel as data, not prose.** An adapter that knows a cost or token count hands
it up the seam as `StageUsage` rather than formatting it into a log line. Run totals are
derived by summing stages, never stored — a stored total drifts the moment a stage is
restarted, and money spent on a failed attempt was still spent. `formatUsage` is the one
place the engines' differences are expressed: dollars where an engine reports them,
tokens where it only counts those, nothing where it reports nothing, and nothing is not
an error state.

**Rejected:** a `messages` array the projection also appends agent text to — two copies of
the same sentences and a reconciliation problem the first time an adapter changes what it
logs.

---

## 2026-07-23 — SQLite is the sole run store, behind a layered repository

**Context:** a flat-file JSON store shipped first, with SQLite behind a selector. Run
state is a handful of rows, `node:sqlite` installs cleanly, and two storage formats plus
a selector is complexity with no live consumer.

**Decision:** SQLite is the **only** run store, with **no migration path** — pre-1.0 with
no active users, so the old format is dropped rather than imported. Persistence is
layered **services → repository → db**: one concrete `RunRepository` over a `Database`
and its tables. No interface, no factory, no barrel `index.ts`; folders are named for the
layer, never the backend.

**Rejected:** keeping the two-backend selector. It hedged against a `node:sqlite` problem
measurement had already ruled out, at the cost of two code paths nobody selected.

**Also rejected, and why (TASK-066, measured on Windows 11 + Node 24, not assumed):**

| Candidate | Why not |
| --- | --- |
| `better-sqlite3` | **Install fails outright here** — no prebuild for this Node, and the `node-gyp` fallback demands a Visual Studio C++ toolchain. This is what decided it: `node:sqlite` works where this does not. |
| `libsql` | Turso's SQLite fork; adds a native/remote story a local single-process app does not need |
| PGlite (Postgres in WASM) | Single user, single connection, alpha — cannot back an engine that pools connections |
| `embedded-postgres` | Tens of MB of binaries the upstream calls "intended for testing purposes", plus a data-directory lifecycle across app upgrades |
| A Postgres server | Disproportionate to a handful of rows per run, and pushes install/upgrade/backup onto every user — it breaks the "one install" story |

The cost of `node:sqlite` is an experimental-API warning and a Node version floor.
The storage choice also constrained the engine choice: most durable-execution
engines are Postgres-only, so "which embedded DB" and "which workflow runtime"
were the same question — see the 2026-10-06 runtime entry.

---

## 2026-07-23 — A project owns its folder, its data, and its settings

**Context:** every path the server wrote was anchored to the Isotopy source checkout, so a
user's project history lived inside the tool and every project shared one history and one
settings file. Separately, a run could be pointed at any directory the browser named.

**Decision:** a project is a directory that owns its own `.isotopy/`, like `.git`, so history
travels with the code it belongs to. Storage takes a `ProjectPath` value; a user-level
registry lists known projects and names the active one. The working directory is
**derived from the project and never sent by the client** — the answer to "I want to work
elsewhere" is to add another project. The fallback for "no project selected" is a home
project under `~/.isotopy/home`, *not* the repo, which keeps the zero-setup path without
recreating the bug.

**Non-secret preferences are project state, not browser state** — engine, model,
permission mode and pipeline live in the per-project section of user-level settings, so a
second browser or cleared site data no longer silently reverts a project. **Secrets are
user-level and write-only:** API keys live in `~/.isotopy/settings.json` (mode `0600`) as
`defaults` plus per-project overrides, and never leave the server. Each created `.isotopy/`
ships a `.gitignore` so run artifacts never appear in a user's `git status`. **It ignores what
Isotopy produces, not what the owner authors** (2026-10-11, `TASK-196`): `agents/` and `steps/` are
the project's own and travel with its repository, so a product records which
version of an agent it ran with. A file still holding the old ignore-everything `*` is upgraded in
place; one the owner edited is never rewritten.

**Rejected:** one global store filtered by a project column — it leaves history inside
the tool, so uninstalling or re-cloning loses or duplicates it. And validating a
client-supplied working directory against the project root: it keeps the second source of
truth for a knob nobody asked for.

---

## 2026-07-22 — Skills are layered, never seeded to disk

**Context:** the loader used to write the bundled persona into the project on first read.
Those copies then silently shadowed improved bundled text and had to be regenerated by
hand.

**Decision:** resolution is bundled default → user-level override → project addendum, and
**nothing is written to disk on read**. Composition is a pure function; the service only
reads. Appending an addendum is the default path. A full project replacement is
`<project>/.isotopy/agents/<id>/agent.md` since 2026-10-11 — the same file that adds a new
agent, so there is one way to bring a persona rather than two; `skills/<id>.md` is gone.

---