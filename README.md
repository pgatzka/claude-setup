# Claude Code issue pipeline

A Claude Code agent setup that turns requirements into technical-task GitHub
issues through an eight-agent pipeline, triggered by slash commands.

## Installation

Copy the `.claude/` and `.github/` directories into the root of your
repository and commit them. Claude Code picks the agents, commands, and
settings up automatically (if the `.claude/agents/` directory did not exist
before your current session, restart Claude Code once; accept the workspace
trust dialog so project settings apply).

Prerequisites: GitHub CLI **≥ 2.94.0** (`gh --version`) — needed for native
sub-issue (`--parent`) and blocked-by/blocking relationship flags —
authenticated (`gh auth status`) with write access, and sub-issues /
dependencies enabled on the repository.

Optional: add `.claude/issue-drafts/` and `.claude/agent-memory-local/` to
your `.gitignore`. The requirements-analyst, architecture-reviewer, and
pr-reviewer use `memory: project` (`.claude/agent-memory/<agent>/`), intended
to be committed so their knowledge is shared with your team — switch to
`local` in the frontmatter to keep it private. Each of these agents follows
explicit memory-hygiene rules (curated `MEMORY.md` under ~150 lines, durable
facts only, dated entries, six-month expiry, never secrets or transient
state).

## Permissions (`.claude/settings.json`)

Read-only `gh` commands (list, view, diff, checks, label list, search) are
pre-approved. Every `gh` write command — `issue create/edit`, `label
create/edit`, `pr review`, `gh api`, and any unlisted `gh` subcommand — is
set to **ask**, so you confirm each GitHub mutation interactively.
Destructive commands (`pr merge`, `issue delete`, `label delete`,
`repo delete`, `auth logout/token`) are denied outright. Note: `gh api` sits
under ask even for reads, because the same command can write; expect a
confirmation prompt when the planner fetches milestones.

## GitHub issue templates (`.github/ISSUE_TEMPLATE/`)

The canonical issue patterns live as real GitHub issue templates, so humans
opening issues by hand and the pipeline produce identical structure:

- `technical-task.md` — Context, Technical scope, Out of scope,
  Dependencies, Test strategy, Acceptance criteria, Estimated size
- `epic.md` — Jira reference, Description, Acceptance criteria
- `config.yml` — blank issues disabled

The issue-author reads these templates before drafting and the
issue-reviewer validates drafts against them.

## Enforced invariants

Every GitHub issue created by this pipeline: is linked to a milestone, has at
least one label, is linked to related issues via native GitHub relationships
(sub-issue of its milestone's epic issue plus blocked-by/blocking edges
between tasks), and its body follows the technical-task template including a
description, a test strategy, and acceptance criteria. Every milestone maps
1:1 to a Jira issue, is titled `JIRA-KEY: Summary`, and its description
always contains a clear description plus acceptance criteria (the
milestone-creator refuses to create one without AC and asks you instead).
The issue-reviewer treats any invariant violation as a blocker, and the
issue-author refuses to publish an issue that would violate one.

### The "1 Jira issue = 1 GitHub milestone" model — rationale & limitations

**Rationale.** Jira is the planning system of record; GitHub is where the
work happens. Mapping each Jira issue to exactly one milestone gives a
single, unambiguous join key (the Jira key in the milestone title), makes
progress reporting trivial (milestone completion % = Jira issue progress),
and keeps every GitHub task traceable to a business requirement through
milestone → epic → task without any external sync tooling.

**Limitations to be aware of at scale.**
- GitHub allows one milestone per issue, so a task can never serve two Jira
  issues; genuinely shared work must be duplicated or assigned to the
  dominant Jira issue and cross-referenced.
- Milestones are flat: Jira hierarchies (initiative → epic → story) collapse
  into one level. If you decompose in Jira below the level you map here, the
  model double-books work.
- Many small Jira issues produce many near-empty milestones, which clutters
  milestone-based views; consider mapping at the Jira epic/story level, not
  sub-task level.
- Milestone titles don't auto-sync: a renamed Jira summary must be manually
  reflected (`gh api ... PATCH`), only the key is stable.
- Cross-repository Jira issues need one milestone per repo with the same
  key; completion then aggregates across repos, which GitHub won't show.

If these bite, the escape hatch is switching the mapping level (Jira epics
instead of stories) — the pipeline only cares that the key appears at the
start of the milestone title.

## Usage

`/create-issues <requirement>` runs the whole pipeline: codebase-grounded
requirements analysis, an interactive Q&A with you (tappable options), an
architecture review gate, issue drafting, dependency/epic/milestone
planning, label management, a QA review gate, then direct creation via `gh`
in dependency order — epic first, tasks as its sub-issues, blocked-by edges
wired and verified.

`/milestone-from-jira <pasted Jira issue>` creates the GitHub milestone that
maps 1:1 to a Jira issue. The main pipeline calls for this automatically when
it detects a missing milestone.

`/review-pr <number>` reviews implemented work: the pr-reviewer resolves the
exactly-one implementation issue linked to the PR (zero or multiple links
halt the review and come back to you; a referenced `type/epic` doesn't count
as a second issue), verifies every acceptance criterion against the diff
(running named tests where possible), reports every out-of-scope file change
explicitly, checks code quality, and posts the review on the pull request,
ending with `reviewed: approved` or `reviewed: requesting changes` followed
by bullet points of the requested changes. The gh review action always
matches that verdict line.

You can also invoke any agent solo by mentioning it, e.g. "use the
triage-labeler to audit our labels".

## The agents

| Agent | Role | Writes to GitHub? |
| --- | --- | --- |
| requirements-analyst | Grounds the requirement in the codebase, surfaces open questions for you | No (read-only) |
| architecture-reviewer | Gates the spec on architectural fit before any drafting | No (read-only) |
| issue-author | Drafts template-conform issues; publishes epics + tasks with native relationships | Yes — issues only, after review approval |
| dependency-planner | Dependency graph, publish order, epic & milestone assignment; proposes draft edits, never applies them | No (strictly read-only) |
| triage-labeler | Reuses or creates labels: full-word families (`priority/*`, `severity/*`, `technical-debt/*`, ...), unique color, one-line description | Yes — labels only |
| issue-reviewer | QA gate: blocks publishing on any invariant violation or blocker | No (read-only) |
| milestone-creator | One milestone per Jira issue, description + AC mandatory | Yes — milestones only |
| pr-reviewer | Reviews a PR against its single linked issue's acceptance criteria; reports out-of-scope changes | Yes — PR reviews only |

## Design notes

Subagents in Claude Code cannot ask you questions directly, so all dialogue
happens in the main conversation: agents return their open questions with
suggested options and the commands relay them to you as tappable choices.

The pipeline has two gates: the architecture-reviewer must return SOUND
before drafting begins, and the issue-reviewer must return APPROVED before
publishing (each gate allows max two revision cycles, otherwise the pipeline
stops and shows you the blockers). Publishing happens in topological
dependency order so `--blocked-by` targets always exist, and every created
link is verified afterwards via `gh issue view --json parent,blockedBy`.

Each agent's write access is scoped to exactly one GitHub object type — and
`.claude/settings.json` backstops that scoping at the permission layer, so
even a misfiring agent must get your confirmation before mutating GitHub.
Adjust models in the frontmatter to taste — the labeler and
milestone-creator run on Haiku since their jobs are mechanical; the
reasoning-heavy agents inherit your session model.
