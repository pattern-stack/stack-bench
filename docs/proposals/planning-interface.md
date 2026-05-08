# Proposal: Planning Interface — Idea → Epic → Issues → Kick Off

**Date:** 2026-05-08
**Author:** Dug + Claude
**Status:** ready-to-spec

> This is the PRD + Design Doc for the **Planning Interface**, the missing pre-execution surface
> in Stack Bench. It is intended to guide UI implementation. Implementation should be broken into
> per-issue specs under `docs/specs/` once approved.

---

## 1. Why this exists

Stack Bench today is strong on the **execution** side of AI-assisted development:

- A `Task` exists → an agent pipeline runs (architect → builder → validator) → code lands on a
  feature branch → stacked PR opens → reviewer signs off.
- This is surfaced in the web UI as: **Dashboard (kanban)** → **Workspace (task detail with agent
  chat + pipeline)** → **Stack detail (review)**.

What's missing is the **upstream** half of the loop: the conversation where you and an agent
turn an idea into a *well-scoped, project-aware, breakdown-ready plan* before the build pipeline
ever fires.

That work happens today only inside the CLI / `/develop` slash command, which spawns an architect
teammate that runs through `understand → plan → spec` modes. It produces good artifacts, but:

- It is invisible to anyone not driving the CLI.
- The artifacts (epic, issues) are written to `docs/` as a side-effect of agent reasoning — there
  is no UI for the human to *steer* the breakdown, edit issue scope, reorder dependencies, or
  branch the conversation.
- There is no durable, resumable "planning session" object. If the architect agent ends, the
  context is gone unless the user copies it forward by hand.
- A non-CLI user has no entry point at all — they cannot answer "where do I start a new piece of
  work?"

The Planning Interface fills that gap. It is a chat-first, artifact-rich web surface where a user
collaborates with the architect agent to:

1. **Understand** the relevant code, prior decisions, and constraints.
2. **Architect** an approach that respects the project's patterns (Atomic v2.1, Pattern Stack,
   the ADRs).
3. **Break down** the work into PR-sized issues grouped under an epic.
4. **Kick off** execution — committing the plan to `docs/epics/` and `docs/issues/`, creating
   tasks in the database, and handing the first issue to the existing `/develop` loop, which then
   feeds the existing stack reviewer.

It does not replace the build pipeline. It is the *front door* to it.

---

## 2. Where it sits in the product

```
┌────────────────────────────────────────────────────────────────────────────┐
│                        Persistent GlobalSidebar                            │
│  Dashboard │ Plans │ Workspaces │ Stacks                                   │
└────────────────────────────────────────────────────────────────────────────┘
                                   │
   ┌───────────────────────────────┼─────────────────────────────────────┐
   ▼                               ▼                                     ▼
[ /plans ]                 [ /plans/:sessionId ]                  [ /workspaces/:taskId ]
   │                               │                                     ▲
   │                               │  on commit, fan-out tasks ─────────┘
   │                               │                                     │
   ▼                               ▼                                     ▼
PlanningSessionsList        PlanningSessionPage                   WorkspaceDetailPage
(grid of in-flight          ── chat + artifacts ──                (existing)
 plans + recent             produces Epic + Issues
 committed plans)           commits → tasks
```

The Planning Interface adds **one new top-level area** (`/plans`) and **one new page**
(`/plans/:sessionId`). Everything downstream — `/workspaces/:taskId`, `/stacks/:stackId` — is
unchanged. Once a plan is committed, the user is dropped into the existing flow.

### Entry points

- **Sidebar**: a new "Plans" nav row, plus a `+ New Plan` button at the bottom of the sidebar
  next to the existing `+ New Task`.
- **Dashboard empty state**: today the dashboard says "No tasks yet". When `/plans` is shipped,
  this becomes "Start by planning something" → CTA to `/plans/new`.
- **From a Stack** (later): "Open follow-up plan" on a stack detail view, pre-filled with the
  stack's branch context as input.

---

## 3. Personas & Jobs To Be Done

**Persona A: Solo dev using Claude as a teammate.**
Writes code, but offloads research and breakdown to the agent. Wants to *converse*, not type
issue templates. Job-to-be-done: "Help me understand what I'm about to build, then turn it into
ready-to-execute issues without me writing them by hand."

**Persona B: Tech lead.**
Reviews and steers more than they implement. Job-to-be-done: "Make sure the plan respects our
ADRs, that the breakdown is shippable as stacked PRs, and that I can edit any issue before I
green-light the kick-off."

**Persona C: Reviewer / observer.**
Sees a committed plan after the fact. Job-to-be-done: "Show me the conversation that led to this
epic, what files were referenced, and which decisions the agent made — so I can review the
*reasoning*, not just the code."

---

## 4. Product principles

1. **Conversation is the primary surface.** Forms come second. The user can produce a complete
   epic + issues without touching a form field — but every artifact the agent produces is
   *editable inline*.
2. **Project-aware by default.** The agent reads `.claude/sdlc.yml`, the ADRs, recent specs, the
   atomic structure, and the active stack(s). The user does not have to repeat any of this.
3. **Durable & resumable.** A planning session survives reload. You can leave it, come back the
   next day, and the conversation, artifacts, and proposed issues are still there — same as a
   conversation in the Workspace view.
4. **Editable until kick-off.** Proposed epics and issues are *drafts* until commit. Reorder,
   merge, split, delete. Once committed they become real `Epic` / `Issue` documents and `Task`
   rows; further edits go through the normal task UI.
5. **Hand-off, don't fork.** Kick-off does *not* introduce a new execution path. It creates the
   same kind of `Task` the dashboard already shows, and the existing `/develop` (per-issue) and
   `/orchestrate` (per-epic) loops drive execution from there.
6. **Visible reasoning.** Every claim the agent makes during planning ("we already have a
   service for this", "ADR-004 covers this case") is rendered as a clickable citation, not just
   prose.

---

## 5. The five planning phases

The Planning Interface mirrors the first half of `/develop` (`.claude/commands/develop.md`),
made interactive:

| # | Phase            | Goal                                              | Human gate? |
|---|------------------|---------------------------------------------------|-------------|
| 1 | **Frame**        | Capture the idea + answer clarifying questions    | implicit    |
| 2 | **Understand**   | Surface relevant code, ADRs, patterns, constraints| explicit    |
| 3 | **Architect**    | Propose an approach + trade-offs                  | explicit    |
| 4 | **Breakdown**    | Convert approach → epic + PR-sized issues         | explicit    |
| 5 | **Kick Off**     | Commit docs, create tasks, hand off to /develop   | explicit    |

A session can be in any phase at any time. Phases are *not* strictly linear — the user can pop
back to **Understand** from **Breakdown** if a missing piece surfaces. The phase chip is a
*current focus indicator*, not a wizard step.

### What "advancing" means

The user clicks "Advance to Architect" (or any next phase). This:

- Snapshots the artifacts produced in the current phase.
- Sends the architect agent a phase-transition prompt with that snapshot as input.
- Updates `PlanningSession.phase` for everyone watching.

Going *back* a phase does not delete the work — it re-opens that phase for editing.

---

## 6. Information architecture: the planning session page

`/plans/:sessionId` uses the existing **AppLayout** (persistent `GlobalSidebar` on the left).
The page itself is a three-region template:

```
┌─ AppLayout ───────────────────────────────────────────────────────────────┐
│ Sidebar │  ┌─ PlanningHeader (title, project, phase chips) ─────────────┐ │
│ (GS)    │  ├─ PlanningWorkspace (3-column body) ─────────────────────────┤ │
│         │  │                                                             │ │
│         │  │  ContextRail   │   PlanningChat    │   ArtifactsPanel       │ │
│         │  │  (260px)       │   (flex)          │   (420px, collapsible) │ │
│         │  │                │                   │                        │ │
│         │  │  - Project     │   conversation    │   tabs:                │ │
│         │  │  - Active      │   stream          │   • Research           │ │
│         │  │    branches    │   + slash cmds    │   • Architecture       │ │
│         │  │  - Linked      │   + phase         │   • Plan (epic+issues) │ │
│         │  │    ADRs/specs  │   dividers        │   • Files              │ │
│         │  │                │                   │                        │ │
│         │  │                │   ChatInput       │                        │ │
│         │  ├─────────────────────────────────────────────────────────────┤ │
│         │  │  PlanningActionBar (Save draft │ Advance Phase │ Kick Off) │ │
│         │  └─────────────────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────────────────────────┘
```

### 6.1 PlanningHeader

- Editable title (defaults to "Untitled plan" → first user message → user-rename).
- Project name (read-only, from `ProjectContext`).
- Phase chips: `Frame · Understand · Architect · Breakdown · Kick Off`.
  - Past phases: muted check.
  - Current phase: filled accent.
  - Future phases: dimmed.
  - Click a past chip to scroll the chat to that phase divider.
- Status indicator: `idle | architect thinking… | streaming` (reuses the chat presence atom).

### 6.2 ContextRail (left, in-page)

A compact, read-only rail showing what the agent is grounded against. Not the global sidebar.

- **Project**: name, repo, default branch.
- **Working branch** (if any): the branch the plan is being scoped against.
  Defaults to the project's default branch; user can switch.
- **Pinned references**: ADRs and specs the user dragged into the plan, or that the agent
  promoted to "high relevance" (top 5).
- **Recent commits** in the working branch (last 5, optional).

This rail exists so the user can answer "what does the agent think it's looking at?" without
opening another tab.

### 6.3 PlanningChat (center)

Reuses the existing chat stack (`ChatRoom`, `ChatMessageGroup`, `ChatMessageRow`,
`ChatToolCallBlock`, `ChatCodeBlock`, `ChatMarkdown`, `ChatInput`,
`SlashCommandAutocomplete`).

New message-part types specific to planning:

| Part type             | Renders as                                             |
|-----------------------|--------------------------------------------------------|
| `clarifying_question` | A list of inline questions with answer chips/inputs    |
| `file_ref`            | A clickable pill: `app/backend/src/features/jobs/...`  |
| `adr_ref`             | A pill: `ADR-004 · Stack/Branch Domain Model`          |
| `spec_ref`            | A pill linking to a spec doc                           |
| `architecture_diagram`| Mermaid block (graph/flowchart/sequence)               |
| `proposed_epic`       | Inline editable epic card                              |
| `proposed_issue`      | Inline editable issue row (collapses to title only)    |
| `phase_divider`       | `── PHASE: ARCHITECT ──`                               |

**Phase dividers** are rendered server-side when `PlanningSession.phase` advances (mirrors
how `WorkspaceDetailPage` already does pipeline dividers).

### 6.4 ArtifactsPanel (right)

Collapsible (default open at ≥1280px, closed below). Tabs:

1. **Research** — the agent's living context tree:
   - Files explored (grouped by atomic layer: atoms / molecules / organisms / features / etc.).
   - ADRs cited.
   - Existing specs referenced.
   - Open questions the agent has raised.
2. **Architecture** — proposed approach:
   - Decision log: each design decision as `Decision · Alternatives · Why`.
   - Mermaid diagram (sequence / component / data flow).
   - Risks & assumptions.
3. **Plan** — the breakdown:
   - One `ProposedEpicCard` at the top (title, summary, target).
   - Ordered list of `ProposedIssueRow`s with: id (draft, e.g. `SB-NEXT-1`), title, depends_on
     chips, size estimate (lines / PR), assignment hint (architect-only / builder-required).
   - Reorder via drag handle. Split via row menu. Merge via multi-select.
4. **Files** — list of files the agent expects to touch in the implementation, grouped by issue.
   This is the *input* for the eventual stack split: each issue → a stacked branch.

### 6.5 PlanningActionBar (bottom)

Three actions:

- **Save draft** (auto-saves on every message anyway; this is just an explicit user signal).
- **Advance phase** — primary CTA when the current phase has produced enough artifacts to move
  on. Greyed out with a tooltip explaining what's missing (e.g. "Architect needs at least one
  proposed approach").
- **Kick Off…** — opens the `KickOffDialog` (see §8). Disabled until phase is `Breakdown` and
  there is ≥1 proposed issue.

---

## 7. Slash commands

The chat input supports slash commands via the existing `SlashCommandAutocomplete` molecule.
Planning-specific commands:

| Command            | Effect                                                                    |
|--------------------|---------------------------------------------------------------------------|
| `/explore <path>`  | Ask the agent to read & summarize a file/dir; emits `file_ref` artifacts. |
| `/cite <ADR-NNN>`  | Pin an ADR to the ContextRail and inject into the agent's next prompt.    |
| `/diagram`         | Ask the agent to produce/update the architecture diagram.                 |
| `/draft-issue …`   | Draft a single issue inline; appears in the Plan tab.                     |
| `/draft-epic …`    | Draft / replace the proposed epic.                                        |
| `/split <issue>`   | Ask the agent to split an issue into smaller ones.                        |
| `/depends <a> <b>` | Add an `a depends_on b` edge in the breakdown.                            |
| `/scope-out …`     | Move a topic to "out of scope" for this plan.                             |
| `/advance`         | Advance to next phase (same as the action-bar button).                    |

Discoverability: the slash menu groups commands by phase relevance — when in **Frame** the most
prominent command is `/explore`; when in **Breakdown** it is `/draft-issue` and `/split`.

---

## 8. Kick Off

Opening **Kick Off…** opens a dialog (`KickOffDialog`) that summarizes what is about to happen
and lets the user gate it. This is the moment where drafts become real.

```
┌─ Kick off plan ────────────────────────────────────────────────────┐
│  About to commit:                                                  │
│    • 1 epic       → docs/epics/ep-018-...md          (new)         │
│    • 6 issues     → docs/issues/sb-080..sb-085-...md (new)         │
│    • 6 tasks      → created in project "Stack Bench"               │
│                                                                    │
│  Branching strategy:  ◉ Stack          ○ Independent branches      │
│  Stack name:          [ user/sb-planning-interface              ]  │
│                                                                    │
│  Execution:           ◉ Auto-run /develop on ready issues          │
│                       ○ Just create issues, I'll start them        │
│                                                                    │
│  ☑  Open the first task workspace after kick-off                   │
│                                                                    │
│                                       [ Cancel ]  [ Kick Off → ]   │
└────────────────────────────────────────────────────────────────────┘
```

Server-side, **Kick Off** is one transactional action:

1. Allocate next epic id (`EP-NNN`) and issue ids (`SB-NNN`).
2. Render epic + issue documents from templates (`docs/epics/_template.md`,
   `docs/issues/_template.md`).
3. Create rows: `Epic`, `Issue` (or `Task` per current backend), all linked to the
   `PlanningSession` via `planning_session_id` FK.
4. If "Stack" mode chosen: register a stack in the stack CLI domain (one branch per issue with
   `stack_index` matching breakdown order).
5. If "Auto-run" chosen: enqueue a `Job` with `kind="develop"` for each `ready` (no-deps) issue.
   The existing job/agent runtime takes over from here.
6. Mark `PlanningSession.state = committed`. Record commit metadata
   (`committed_at`, `committed_by`, `epic_id`, `issue_ids`).
7. Redirect to `/workspaces/:firstTaskId` (if checkbox set) or back to the dashboard.

After commit, the planning session becomes **read-only** but remains accessible at
`/plans/:sessionId` for "show me the conversation that led to this epic" — the Persona C job.

---

## 9. Domain model

New entities in `app/backend/src/features/`:

### `planning_sessions/`

```python
class PlanningSession(BasePattern):
    project_id: UUID                          # FK projects.id
    creator_id: UUID                          # FK users.id
    title: str                                # editable, defaults from first user msg
    phase: PlanningPhase                      # enum (see below)
    state: PlanningSessionState               # enum (see below)
    working_branch: str | None                # branch the plan is grounded against
    conversation_id: UUID                     # FK conversations.id (existing runtime)
    committed_epic_id: UUID | None            # FK epics.id (set on commit)
    committed_at: datetime | None
    summary: str | None                       # short blurb shown in plans list
```

```python
class PlanningPhase(str, Enum):
    frame = "frame"
    understand = "understand"
    architect = "architect"
    breakdown = "breakdown"
    kick_off = "kick_off"

class PlanningSessionState(str, Enum):
    active = "active"            # in any pre-commit phase
    committed = "committed"      # kick-off done, read-only
    abandoned = "abandoned"      # user closed without committing
```

### `planning_artifacts/`

A polymorphic record of agent-produced research and proposals. One row per artifact. This is how
the **ArtifactsPanel** is hydrated.

```python
class PlanningArtifact(BasePattern):
    session_id: UUID                         # FK planning_sessions.id
    kind: PlanningArtifactKind               # enum
    payload: JSON                            # shape depends on kind
    source_message_id: UUID | None           # which chat message produced it
    pinned: bool                             # user-pinned to ContextRail
    created_at: datetime

class PlanningArtifactKind(str, Enum):
    file_ref = "file_ref"                    # {path, summary, layer}
    adr_ref = "adr_ref"                      # {adr_id, title}
    spec_ref = "spec_ref"                    # {spec_path, title}
    decision = "decision"                    # {title, alternatives, chosen, rationale}
    diagram = "diagram"                      # {format: "mermaid", content: str}
    risk = "risk"                            # {title, severity, mitigation}
    open_question = "open_question"          # {question, blocking: bool}
```

### `proposed_epics/` and `proposed_issues/`

Drafts. Distinct from the real `Epic` / `Issue` so we can edit freely without polluting the
canonical doc tree.

```python
class ProposedEpic(BasePattern):
    session_id: UUID                         # FK planning_sessions.id (1:1)
    title: str
    objective: str                           # markdown
    target: str | None
    acceptance_criteria: list[str]

class ProposedIssue(BasePattern):
    session_id: UUID                         # FK
    order_index: int                         # for breakdown ordering
    title: str
    summary: str                             # markdown
    scope_in: list[str]
    scope_out: list[str]
    files: list[str]                         # paths the agent expects to touch
    depends_on: list[UUID]                   # other ProposedIssue ids
    size_estimate: SizeEstimate              # XS|S|M|L (≤100, ≤300, ≤500, >500 lines)
```

### Conversation reuse

We **do not** introduce a new chat runtime. `PlanningSession.conversation_id` points at the
existing `Conversation` (per ADR-005). All message streaming, slash commands, and tool calls go
through the same SSE pipe. The agent at the other end is the existing `architect` teammate, run
in a long-lived "planning" mode (new mode, see §11).

---

## 10. Backend API

All under `/api/v1/planning-sessions`. Follows the patterns in
`app/backend/src/organisms/api/routers/`.

| Method | Path                                                | Purpose                                       |
|--------|-----------------------------------------------------|-----------------------------------------------|
| POST   | `/planning-sessions/`                               | Create new session (kicks off conversation)   |
| GET    | `/planning-sessions/?project_id=`                   | List sessions for a project                   |
| GET    | `/planning-sessions/:id`                            | Hydrated detail (session + artifacts + epic + issues) |
| PATCH  | `/planning-sessions/:id`                            | Edit title, working_branch, phase             |
| POST   | `/planning-sessions/:id/messages`                   | Send a user message (proxy to conversation)   |
| POST   | `/planning-sessions/:id/advance`                    | Server-validated phase transition             |
| GET    | `/planning-sessions/:id/artifacts`                  | List artifacts (paginated)                    |
| PATCH  | `/planning-sessions/:id/artifacts/:artifact_id`     | Pin/unpin or edit                             |
| DELETE | `/planning-sessions/:id/artifacts/:artifact_id`     | Drop an artifact                              |
| PUT    | `/planning-sessions/:id/proposed-epic`              | Upsert epic draft                             |
| POST   | `/planning-sessions/:id/proposed-issues`            | Add a draft issue                             |
| PATCH  | `/planning-sessions/:id/proposed-issues/:issue_id`  | Edit / reorder / set deps                     |
| DELETE | `/planning-sessions/:id/proposed-issues/:issue_id`  | Drop                                          |
| POST   | `/planning-sessions/:id/commit`                     | Kick Off (transactional, returns task ids)    |
| POST   | `/planning-sessions/:id/abandon`                    | Mark abandoned                                |

### Streaming

Existing `/events/stream` SSE channel gains new event types (per ADR-005 conversation events
are already streamed; we add planning-specific ones):

```
planning.phase.advanced     { session_id, from, to }
planning.artifact.added     { session_id, artifact: PlanningArtifact }
planning.artifact.removed   { session_id, artifact_id }
planning.proposed_issue.upserted { session_id, issue: ProposedIssue }
planning.proposed_issue.removed  { session_id, issue_id }
planning.proposed_epic.upserted  { session_id, epic: ProposedEpic }
planning.committed          { session_id, epic_id, issue_ids[], task_ids[] }
```

Frontend subscribes per-session. React Query cache for `useSessionDetail` invalidates on
relevant events.

---

## 11. Agent integration

The architect agent (`.claude/agents/team/architect.md`) gains a new mode: **planning**.

In planning mode, the agent runs as a **long-lived assistant** scoped to one
`PlanningSession.id`. Its system prompt includes:

- The session's title and current phase.
- The project's `.claude/sdlc.yml`.
- All ADRs (titles + accepted summaries) — light context.
- The Atomic v2.1 / Pattern Stack skills.
- The Stack CLI conventions (so it can suggest the right `stack_index` when breaking down).
- Tools: `Read`, `Glob`, `Grep`, `WebFetch`, plus three new **planning tools**:

```
emit_artifact(kind, payload)         # writes a PlanningArtifact, streams to UI
upsert_proposed_issue(...)           # creates/edits a ProposedIssue
upsert_proposed_epic(...)            # creates/edits the ProposedEpic
```

These tool calls render in the chat as standard `ChatToolCallBlock`s, *and* their effects
appear in the `ArtifactsPanel` via SSE. The user sees both surfaces stay in sync.

The agent **does not** run builder/validator. Implementation is explicitly out of scope for the
planning session — the agent will refuse with "Let's commit this plan, then `/develop` will
build it." This keeps the loop honest and prevents the planning UI from becoming a second build
surface.

### Phase prompts

When the user advances a phase, the server prepends a phase-specific instruction to the next
agent turn. Roughly:

- `Frame → Understand`: "Identify the relevant code, ADRs, patterns, and constraints. Emit
  `file_ref` and `adr_ref` artifacts. Do not propose solutions."
- `Understand → Architect`: "Propose 1–3 approaches. For each, list trade-offs. Emit `decision`
  and `risk` artifacts. Optionally emit a `diagram`."
- `Architect → Breakdown`: "Convert the chosen approach into PR-sized issues (target XS/S size).
  Emit `upsert_proposed_epic` once and `upsert_proposed_issue` per issue. Set `depends_on`
  conservatively."
- `Breakdown → Kick Off`: "Sanity-check: every issue is XS or S, every leaf has acceptance
  criteria, no orphan deps. Summarize the plan in 3 sentences."

These mirror the gates in `/develop` so the artifacts produced here are *exactly* what
`/develop` (or `/orchestrate`) wants as input — that is what makes the hand-off seamless.

---

## 12. Component breakdown (atomic)

Following `app/frontend/src/components/`. Components in **bold** are net-new; the rest reuse
existing.

### Atoms

- **PhaseChip** — small phase pill with state (past / current / future).
- **ArtifactKindIcon** — icon per `PlanningArtifactKind`.
- **DependencyBadge** — `depends on SB-NEXT-2`.
- **SizeBadge** — `XS · S · M · L`.
- ChatInput, Badge, Icon, Button, Tab, Skeleton (existing).

### Molecules

- **PhaseProgressBar** — horizontal row of `PhaseChip`s with connectors. Click a chip → scroll
  to phase divider; click current to advance (with confirm on disabled state).
- **ProposedIssueRow** — compact row for the Plan tab; drag handle, title, deps, size, menu
  (split / delete / move up / down).
- **ProposedIssueCard** — expanded form for inline editing (title, summary, scope_in,
  scope_out, files, depends_on multi-select).
- **ProposedEpicCard** — same idea for the epic.
- **ResearchArtifactRow** — file_ref / adr_ref / spec_ref renderer in the Research tab.
- **DecisionBlock** — for `decision` artifacts: chosen | alternatives | rationale.
- **RiskBlock**.
- **MermaidBlock** — wraps the existing markdown renderer with mermaid support.
- **ClarifyingQuestionList** — render `clarifying_question` part with answer chips.
- **PinnedReferenceItem** — used in ContextRail.
- **PlanningSessionListItem** — for `/plans` list page.

### Organisms

- **PlanningHeader** — title + project + `PhaseProgressBar` + status indicator.
- **ContextRail** — left-side rail of the planning page.
- **PlanningChat** — extends `ChatRoom` to dispatch the new planning message-part types via the
  existing `MessagePartDispatcher`. Adds planning-specific slash commands.
- **ArtifactsPanel** — tabbed right rail (Research / Architecture / Plan / Files).
- **BreakdownEditor** — the Plan tab's editable list view (drag-and-drop reorder via
  `@dnd-kit/core`, dependency editor).
- **KickOffDialog** — modal summarizing the commit and asking for branching/execution choices.
- **PlanningActionBar** — bottom bar.

### Templates

- **PlanningWorkspace** — the three-column layout. Sits inside the existing `AppLayout`
  (which provides the global sidebar). Mirrors how `AppShell` is composed.

### Pages

- **PlanningSessionsListPage** (`/plans`) — grid of in-flight + recent committed plans.
- **PlanningSessionPage** (`/plans/:sessionId`) — composes `PlanningWorkspace`.

### Hooks

- `useSessionList(projectId)`
- `useSessionDetail(sessionId)` — React Query, invalidated by SSE.
- `usePlanningArtifacts(sessionId)` — derived from session detail.
- `useProposedBreakdown(sessionId)` — derived; provides reorder/edit mutations.
- `usePlanningStream(sessionId)` — wraps `useEventSource` for the planning event types above.
- `useKickOff(sessionId)` — mutation, returns task ids.

---

## 13. User journey: golden path

1. User clicks **+ New Plan** in the sidebar.
2. Modal: "What do you want to plan?" → free text, ENTER. Backend creates `PlanningSession` in
   phase `frame` with a fresh `Conversation`. Navigates to `/plans/:id`.
3. The architect agent's first reply is a short framing summary + 2–3 clarifying questions
   (`clarifying_question` parts). User answers via chips/inline.
4. User clicks **Advance → Understand**. Architect explores the repo, emits `file_ref`,
   `adr_ref`, and `open_question` artifacts. The Research tab fills in real time. User pins
   ADR-004.
5. User clicks **Advance → Architect**. Architect proposes 2 approaches, emits `decision`
   artifacts, draws a sequence diagram (`diagram` artifact in Architecture tab). User comments
   inline ("let's go with option B"). Architect updates the chosen decision.
6. User clicks **Advance → Breakdown**. Architect emits a `proposed_epic` and 5 `proposed_issue`
   rows. User reorders one, splits another into two via the `/split` command, edits a title.
7. User clicks **Kick Off…**. Dialog shows: 1 epic + 6 issues. User picks "Stack" + "Auto-run".
   Confirm.
8. Server commits: writes `docs/epics/ep-018-...md`, `docs/issues/sb-080..sb-085-...md`, creates
   tasks, registers stack, enqueues `develop` jobs for the 2 ready (no-dep) issues.
9. UI redirects to `/workspaces/:firstTaskId`, where the existing pipeline takes over.

Total user time: ~10–20 minutes, mostly answering questions and reading artifacts. The user
wrote *zero* issue templates by hand.

---

## 14. Edge cases & failure modes

- **Agent stalls / errors mid-phase.** Surface as a chat error block (existing
  `ChatErrorBlock`), with a "Retry from last good message" action. Session state is unaffected.
- **Concurrent editors on the same session.** Optimistic locking on `ProposedIssue.updated_at`.
  Conflict → show "Another tab edited this issue, refresh" toast.
- **Working branch deleted/renamed during planning.** ContextRail shows a warning row; user can
  pick a new branch. Artifacts referencing files that no longer exist remain (with a "stale"
  marker).
- **Kick-off partial failure** (e.g. one issue file fails to write). The whole transaction
  rolls back; nothing is created. UI shows the underlying error and keeps the session active.
- **User abandons mid-flow.** Sessions auto-mark `abandoned` after 14 days of inactivity (cron).
  Visible in `/plans` under "Archived" filter; resumable.
- **Plan committed, but agent later realizes a missed issue.** Out of scope for v1 — user
  starts a new plan or files an issue manually. v2 may add "amend committed plan".

---

## 15. Out of scope (v1)

- **Multi-user real-time collaboration on the same session.** Two users can both view, but
  simultaneous editing is best-effort, not OT/CRDT.
- **Cross-project planning.** A session is bound to one project.
- **Estimation by token cost / time.** Size is XS/S/M/L; no fancier predictor.
- **Automatic ADR drafting.** The agent can *cite* ADRs but won't propose new ones from inside
  a planning session in v1. v2 may add an "ADR draft" artifact kind.
- **Re-running a committed plan.** Committed = read-only.

---

## 16. Acceptance criteria (PRD-level)

A user with a fresh Stack Bench install and one project can:

- [ ] Create a new planning session from the sidebar in ≤2 clicks.
- [ ] Have a chat-driven conversation with the architect agent that streams without UI lag.
- [ ] See file references, ADR citations, and a Mermaid diagram render inline in the chat and
      collect in the right rail's Research/Architecture tabs.
- [ ] Edit, reorder, split, and delete proposed issues from the Plan tab without writing
      markdown.
- [ ] Kick off the plan, producing real `docs/epics/...md`, `docs/issues/...md`, and `Task`
      rows that show up in the existing dashboard.
- [ ] Be redirected into the existing Workspace view for the first task, with the existing
      pipeline running.
- [ ] Open a committed plan later and read the full conversation + artifacts in read-only mode.

A reviewer can:

- [ ] Open `/plans/:id` for a committed plan and trace from any committed issue back to the
      conversation turn that proposed it.

---

## 17. Phased rollout (suggested epic split — for the spec phase to refine)

This is *one* possible breakdown; the actual one will be produced by running this proposal
through the existing `/plan_w_team` flow.

| # | Stack-able issue                                              | Size |
|---|---------------------------------------------------------------|------|
| 1 | Backend: `PlanningSession` + `PlanningArtifact` models + migrations | S    |
| 2 | Backend: `ProposedEpic` + `ProposedIssue` + breakdown service | S    |
| 3 | Backend: planning-sessions REST router (CRUD + advance)       | S    |
| 4 | Backend: architect agent "planning" mode + `emit_artifact` / `upsert_*` tools | M    |
| 5 | Backend: `commit` action — render docs, create Epic/Issues/Tasks, enqueue jobs | M    |
| 6 | Backend: SSE event types for planning                         | XS   |
| 7 | Frontend: routes, `PlanningSessionsListPage`, sidebar entry   | XS   |
| 8 | Frontend: atoms (`PhaseChip`, `ArtifactKindIcon`, `SizeBadge`, `DependencyBadge`) | XS   |
| 9 | Frontend: molecules (`PhaseProgressBar`, `ProposedIssueRow/Card`, `ProposedEpicCard`, `MermaidBlock`, `DecisionBlock`, `RiskBlock`, `ResearchArtifactRow`, `ClarifyingQuestionList`) | M    |
| 10| Frontend: `PlanningChat` extends `ChatRoom` with new part types | S    |
| 11| Frontend: `ContextRail` + `ArtifactsPanel` (Research, Architecture, Files tabs) | M    |
| 12| Frontend: `BreakdownEditor` (Plan tab, drag-reorder, deps editor) | M    |
| 13| Frontend: `PlanningHeader` + `PlanningActionBar` + `PlanningWorkspace` template | S    |
| 14| Frontend: `KickOffDialog` + commit flow + redirect            | S    |
| 15| Frontend: SSE wiring (`usePlanningStream`) + React Query invalidation | S    |
| 16| Read-only mode for committed sessions                         | XS   |
| 17| Empty states + error states (Persona-C view, `ChatErrorBlock` integration) | XS   |

Recommended dependency shape: 1 → 2 → 3 → {4, 6}; 3 → 7 → {8, 9}; 9 → {10, 11, 12} → 13 → 14;
15 parallel to 13–14.

---

## 18. Open questions

1. **Conversation runtime ownership.** A planning session may be long-lived (days). Do we
   keep the same `Conversation` row across phase transitions, or fork per phase? Recommend:
   **same conversation, phase dividers in transcript** — easier to read end-to-end, matches
   how `/develop` already operates.
2. **Where do `ProposedIssue.files` come from?** The agent can guess based on the proposed
   approach, but it may be wrong. Do we treat them as authoritative or advisory? Recommend:
   **advisory** in v1; the builder agent re-derives the real file list during implementation.
3. **`/orchestrate` vs `/develop` after kick-off.** With ≥3 issues, do we auto-pick
   orchestrate? Recommend: **threshold rule** — if epic has >2 ready issues at commit time,
   spawn a coordinator; otherwise per-issue `/develop`.
4. **Branching strategy default.** Stack vs. independent branches. Recommend: **default to
   Stack** — that's the project's whole identity.
5. **How does this interact with the existing `OnboardingPage`?** First-run users should land
   in `/plans/new` with a tutorial overlay rather than an empty dashboard. Decide as part of
   the empty-states epic (`EP-011`).
6. **Per-session permissions.** v1 assumes the project owner does all planning. Multi-user
   ACLs deferred to a later epic.

---

## 19. Related

- **ADR-001** CLI framework (Bubble Tea) — the CLI's existing chat will likely grow a parallel
  `/plan` slash command that drives the same backend.
- **ADR-002** Backend language (Python / Pattern Stack).
- **ADR-005** Conversation association model — `PlanningSession.conversation_id` follows this
  pattern.
- **EP-016** Dashboard redesign — the Planning Interface assumes the `AppLayout` + `GlobalSidebar`
  delivered there.
- **EP-017** Agentic-TUI standalone — the architect agent's "planning" mode lives in the same
  package; this proposal does not change that boundary.
- `.claude/commands/plan.md`, `.claude/commands/develop.md`, `.claude/commands/orchestrate.md` —
  the slash-command equivalents this UI surfaces.
- `docs/specs/2026-04-05-dashboard-redesign.md` — for layout and component conventions.
- `docs/specs/2026-04-05-conversation-associations.md` — for conversation linking patterns.
