# vmlpowers-frontend plugin — design

## Intent

VML's frontend skills live today as project skills in `claude-van-damme/.claude/skills/`
(`frontend-coding-conventions`, `frontend-design-workflow`, `frontend-e2e-testing`,
`frontend-evaluation`). They only load for people working inside that workspace, and more
frontend skills are on the way. We want a single, installable home for frontend skills that
plugs into the vmlpowers workflow (brainstorming → plans → TDD → review) instead of living
beside it.

## Goals

- A second plugin, `vmlpowers-frontend`, in the vmlpowers repo and marketplace, holding all
  four existing frontend skills plus room for future ones.
- The skills follow vmlpowers conventions (gerund names, description-driven triggering, plain
  file references).
- Core vmlpowers hands off to frontend skills at the right moments when the frontend plugin is
  installed (UI design during brainstorming, frontend review, Playwright test writing).
- Skills contain VML-wide rules only; app-specific facts live with the app.

## Non-goals

- Rewriting the substance of the conventions, rubric, design workflow or e2e patterns. This is
  a move + adaptation, not a content revision.
- Adding new frontend skills (they come later, into this plugin).

## Anti-goals

- Core vmlpowers must not degrade or emit dangling instructions for people who don't install
  the frontend plugin (backend/infra developers).
- Frontend rules must not fire for developers who only installed core.
- No duplicate copies drifting between claude-van-damme and vmlpowers.

## Approaches considered

1. **Flat in core `skills/`** — simplest, follows the `writing-secure-manifests` precedent.
   Rejected: these skills trigger on any `*.ts` file and would load for every core user; core
   would slowly become a frontend plugin.
2. **Separate `vmlpowers-frontend` plugin in the same repo/marketplace** — *chosen*. Opt-in for
   frontend developers, own skills/agents/version, shares the repo and review flow with core.
   Cost: two installs, cross-plugin references must be namespaced and conditional.
3. **Separate repo** — rejected: splits review/release of tightly coupled workflow changes
   (brainstorming hand-off) across two repos for no gain.

## Decided design

### Plugin layout

```
plugins/vmlpowers-frontend/
  .claude-plugin/plugin.json        # name: vmlpowers-frontend, own version
  skills/
    writing-frontend-code/          # was frontend-coding-conventions
    designing-frontend-ui/          # was frontend-design-workflow
    writing-e2e-tests/              # was frontend-e2e-testing
    evaluating-frontend-readiness/  # was frontend-evaluation
  agents/
    frontend-auditor.md             # new: scored readiness report
```

`.claude-plugin/marketplace.json` gets a second entry `vmlpowers-frontend` with
`source: "./plugins/vmlpowers-frontend"`. No SessionStart hook — skills trigger by description.

### Renames (gerund style, chosen by the user)

| Old | New | Supporting files (keep names) |
|---|---|---|
| `frontend-coding-conventions` | `writing-frontend-code` | ux-laws, feedback-patterns, table-design, typescript, state-management, forms |
| `frontend-design-workflow` | `designing-frontend-ui` | claude-design-workflow |
| `frontend-e2e-testing` | `writing-e2e-tests` | structure, mocking, locators, assertions, mui-quirks, cross-platform, app-adaptations |
| `frontend-evaluation` | `evaluating-frontend-readiness` | the nine topic files |

Every cross-reference between the skills (e.g. `frontend-coding-conventions/ux-laws.md`,
"see `frontend-design-workflow`") is updated to the new names, namespaced as
`vmlpowers-frontend:<skill>` where it means "invoke this skill".

### Format adaptation

- Activation keyword lists move into the `description` frontmatter; body "Activation" sections
  are removed (vmlpowers descriptions say *when* to use, not *what* the skill does).
- `user-invocable: true` dropped (default).
- `@file.md` references become plain filenames ("see `forms.md`"), matching vmlpowers'
  supporting-file style. Supporting files keep their own frontmatter-free or description
  headers as they are.
- The line in `frontend-evaluation` claiming "no coupling to vmlpowers / superpowers lifecycle
  stages" is removed — it is now deliberately coupled.

### Agent split for evaluation

- `evaluating-frontend-readiness` (skill) keeps Mode 1 (design completeness checklist) and
  Mode 2 (passive inline advisory, max one or two gaps per response).
- Modes 3 and 4 (full / targeted scored report, /166) move to a `frontend-auditor` agent in
  the frontend plugin. The skill, when the user asks to "evaluate / score / audit / is this
  prod-ready", dispatches `vmlpowers-frontend:frontend-auditor` with the scope. The agent
  reads the skill's topic files for bands and scoring rules (single source of truth — the
  rubric is not copied into the agent) and returns the report with file-path evidence.

### Stripping app-specific content (chosen: option a)

Keep in the skills: rules that hold for any VML frontend, including `vmlapis/gen/js` as the
API-type source (VML-wide), the Next.js-vs-SPA distinction as a *pattern*, the multi-layer
auth-seam pattern with build-env guard, and the security-suite pattern.

Remove from the skills and relocate to the owning app:

- `writing-frontend-code`: "existing codebase uses `type` in `config/` and `services/`",
  "codebase is already compliant", "default exports are the established pattern in this
  codebase", the `AnnotationMetrics.tsx` / `AuthContext.tsx` call-outs in `typescript.md`.
  Rephrase as "follow the local pattern of the app you're in".
- `writing-e2e-tests`: portal file:line references (`middleware.ts:11-17`, `session.ts`,
  `AuthContext.tsx`, `.env.e2e:6`, `(secure)/layout.tsx`), "Grounded in
  `customer-portal-nextjs/...`" lines, annotation-tool spec/config line references and PR
  history (`#461`, `#173`, `#1083`). The generic rules stay; concrete examples become
  illustrative snippets without repo paths.
- `evaluating-frontend-readiness`: the "Per-App Context" section listing
  `customer-portal-nextjs`, `homepage`, `vml/js/annotation-tool` becomes a generic
  "identify whether the app is SSR (Next.js) or client-only SPA" instruction.

Relocated content goes into a follow-up PR in `vml-frontend` (portal `CLAUDE.md` or
`e2e/README.md`) and `vml` (annotation-tool), as each app's "reference implementation" notes.
That PR is tracked separately and is not a blocker for this one.

*(Claude's call)* So nothing is lost between PRs, the stripping step of the plan first copies
every removed passage, verbatim with its source file, into a handoff file in the scratchpad /
the follow-up PR branch, grouped by destination app (portal vs annotation-tool). The follow-up
PRs are the last tasks of the same plan, not a separate effort.

### Core vmlpowers changes

All are conditional: "if the `vmlpowers-frontend` plugin is installed (its skills are
listed)". Without it, core behaves exactly as today.

- **brainstorming** (`skills/brainstorming/SKILL.md:66` and line ~136): replace the blanket
  "Do NOT invoke frontend-design" with: when the design involves UI work and
  `vmlpowers-frontend:designing-frontend-ui` is available, run its gate *during the design
  phase*. Route A outputs (design manual, reference shots, Claude Design prompt/result) and
  Route B direction become inputs to the spec. The terminal state is still writing-plans.
  *(Claude's call)* In the same phase, when `vmlpowers-frontend:evaluating-frontend-readiness`
  is available, run its Mode 1 design completeness checklist; the spec records how each
  category is addressed or explicitly deferred (e.g. i18n for a single-locale internal app).
- **using-vmlpowers**: the implementation-skills example mentions the frontend plugin skills
  instead of the bare `frontend-design`.
- **code-reviewer agent / requesting-code-review / guiding-pr-review**: when the diff contains
  `.ts`/`.tsx`/`.jsx` frontend code, review against `vmlpowers-frontend:writing-frontend-code`
  (and `writing-e2e-tests` for `e2e/**` / `playwright.config.ts`).
- **test-writer agent**: for Playwright / e2e work, follow
  `vmlpowers-frontend:writing-e2e-tests`.

### Design gate during execution (chosen by the user: option a)

An approved spec that records the design-gate outcome — Route A artifacts (design manual,
reference shots, Claude Design result) or Route B direction — counts as the gate being
satisfied for the UI work that spec covers. `designing-frontend-ui` gets this as an explicit
exemption next to the existing "skip" bypass, and its rationalization table is not weakened
for anything else: UI work not covered by an approved spec still triggers the gate.
Implementer subagents (`subagent-driven-development/implementer-prompt.md`, `executing-plans`,
`test-writer`) never run the gate themselves; they follow the spec's design decisions, and if
a task needs UI design the spec doesn't cover, they stop and report back instead of designing.

### Dependency on `frontend-design` (external plugin)

`designing-frontend-ui` Route B and `ux-laws.md` invoke `frontend-design:frontend-design`.
It stays an external prerequisite, documented in the frontend plugin's description/README. If
it is not installed, Route B falls back to designing in-repo following `writing-frontend-code`
and says so to the user.

### Versioning

Frontend plugin starts at `0.1.0` and is versioned independently of core. Core gets a normal
version bump for its brainstorming/agent edits.

### Migration in claude-van-damme

After the plugin is merged and installed, delete the four `frontend-*` directories from
`claude-van-damme/.claude/skills/` and add a line to its README/CLAUDE.md that frontend skills
come from `vmlpowers-frontend`. Separate PR in that repo. *(Claude's call)* Also update every
other reference to the old skill names in claude-van-damme (e.g. `vml/CLAUDE.md`), found by
grepping for `frontend-coding-conventions|frontend-design-workflow|frontend-e2e-testing|frontend-evaluation`.

### Harness scope

*(Claude's call)* Claude Code is the target. The conditional wording in core ("if the
`vmlpowers-frontend` skills are available") is plain enough to be inert on other harnesses;
no per-harness verification beyond that.

## Left to the builder

- Exact description wording for each skill (must stay under the frontmatter length limit and
  start with "Use when …").
- Whether `scripts/bump-version.sh` / `.version-bump.json` learn about the second plugin or the
  frontend plugin is bumped by hand; at minimum the audit must not flag the frontend plugin's
  version strings.
- Whether a short `plugins/vmlpowers-frontend/README.md` is worth adding.
- Verifying the skills load and trigger after the move (install from the local marketplace,
  check the four skills and the agent appear, run a frontend prompt and a backend prompt).
