# vmlpowers-frontend Plugin Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Move the four claude-van-damme frontend skills into a new opt-in `vmlpowers-frontend` plugin (renamed, adapted to vmlpowers format, app specifics stripped), add a `frontend-auditor` agent, and wire core vmlpowers to hand off to them when installed.

**Architecture:** A second plugin at `plugins/vmlpowers-frontend/`, registered in the existing `.claude-plugin/marketplace.json`. Skills are markdown; the "test" is a bash checker (`scripts/check-frontend-plugin.sh`) that asserts structure, naming, format and absence of stale/app-specific strings, plus `claude plugin validate`. App-specific passages removed from the skills are preserved verbatim in a handoff file and land in the owning repos in the final tasks.

**Tech Stack:** Claude Code plugin format (SKILL.md / agents/*.md / plugin.json / marketplace.json), bash, `claude plugin validate`, git.

**Spec:** `docs/superpowers/specs/2026-12-04-vmlpowers-frontend-design.md`

## Global Constraints

- Source skills (read, copy from; never edit until Task 9): `/Users/marek.tomko/Documents/projects/claude-van-damme/.claude/skills/{frontend-coding-conventions,frontend-design-workflow,frontend-e2e-testing,frontend-evaluation}/`. Abbreviated `$SRC` below.
- Renames: `frontend-coding-conventions` → `writing-frontend-code`; `frontend-design-workflow` → `designing-frontend-ui`; `frontend-e2e-testing` → `writing-e2e-tests`; `frontend-evaluation` → `evaluating-frontend-readiness`. Supporting file names stay the same.
- "Invoke this skill" references are namespaced `vmlpowers-frontend:<skill>`; path references to supporting files use `<skill>/<file>.md` with the new skill names.
- SKILL.md frontmatter: only `name` and `description`. `description` starts with `Use when`, says *when* only (absorbs the old body "Activation" keyword lists), ≤ 1024 chars. No `user-invocable`. No body "Activation" sections.
- Supporting-file references are plain filenames in backticks (`` `forms.md` ``), never `@forms.md`.
- Content substance is not revised (move + adapt only), except the explicit strip list, the design-gate exemption (Task 4), the `frontend-design` fallback (Task 4) and the evaluation mode split (Task 6).
- Keep: `vmlapis/gen/js` as API-type source; Next.js-vs-SPA as a pattern; multi-layer auth seam + `NODE_ENV !== "production"` build guard; security-suite pattern.
- Core changes are conditional: wording "If the `vmlpowers-frontend` plugin is installed (its skills appear in your skill list)…". Without it core behaves as today.
- Versions: frontend plugin `0.1.0`; core bumped `0.0.4` → `0.0.5` with `scripts/bump-version.sh`.
- Target: Claude Code only.
- Commit trailer on every commit: `Co-Authored-By: Claude Opus 5.5 (1M context) <noreply@anthropic.com>`.
- Pushing branches / opening PRs in any repo requires the user's go-ahead.

## Review Focus

1. **Backend-only user with core installed, no frontend plugin** — brainstorming, reviewer and test-writer must read naturally and never instruct invoking a missing skill. Pinned by `--core` checks in Task 7 (every new core mention of `vmlpowers-frontend:` sits in a sentence containing "installed").
2. **A broken cross-reference after rename** — e.g. `frontend-coding-conventions/forms.md` left in `evaluating-frontend-readiness/data-and-state.md`, or a referenced supporting file that doesn't exist. Pinned by the stale-name and referenced-file checks in Task 1.
3. **App-specific text surviving the strip** (portal file:line refs, annotation-tool PR numbers, "this codebase"). Pinned by the forbidden-strings check in Task 1.
4. **Implementer subagent asked to restyle UI not covered by the spec** — must stop and report, not design or run the gate. Pinned by a `grep` assertion on `implementer-prompt.md` in Task 7.
5. **`frontend-design` plugin not installed and the user picks Route B** — skill must fall back to in-repo design under `writing-frontend-code` and say so. Pinned by a `grep` assertion in Task 4.

---

### Task 1: Plugin scaffold and checker

**Files:**
- Create: `plugins/vmlpowers-frontend/.claude-plugin/plugin.json`
- Create: `plugins/vmlpowers-frontend/README.md`
- Create: `scripts/check-frontend-plugin.sh`
- Modify: `.claude-plugin/marketplace.json` (add second plugin entry)
- Modify: `.version-bump.json` (add `plugins/vmlpowers-frontend` to `audit.exclude`)

**Interfaces:**
- Produces: `scripts/check-frontend-plugin.sh [<skill-name>|--core|--all]` — exit 0 on pass, non-zero with one `FAIL: <reason>` line per problem. Later tasks run it with their skill name.

- [ ] **Step 1: Write the checker** `scripts/check-frontend-plugin.sh` (bash, `set -uo pipefail`, collects failures then exits 1 if any). `P=plugins/vmlpowers-frontend`. Checks per skill `S` in `writing-frontend-code designing-frontend-ui writing-e2e-tests evaluating-frontend-readiness`:
  - `$P/skills/$S/SKILL.md` exists; frontmatter `name:` equals `$S`; `description:` starts with `Use when`; no `user-invocable` line; no line matching `^## Activation`.
  - No `@[A-Za-z0-9_-]+\.md` anywhere in `$P/skills/$S/`.
  - No old names anywhere in `$P/`: `frontend-coding-conventions|frontend-design-workflow|frontend-e2e-testing|frontend-evaluation`.
  - Forbidden app-specific strings anywhere in `$P/skills/` (case-sensitive `grep -E`): `customer-portal|annotation-tool|AnnotationMetrics|AuthContext\.tsx|middleware\.ts:|session\.ts|request-user\.ts|\(secure\)/layout|\.env\.e2e:[0-9]|#461|#173|#1083|this codebase|existing codebase|codebase is already|vml/js/|homepage`.
  - Every backticked `*.md` filename mentioned in `SKILL.md` without a `/` exists in `$P/skills/$S/`; every `` `<skill>/<file>.md` `` mention anywhere in `$P/` resolves to `$P/skills/<skill>/<file>.md`.
  - Plugin-level (always): `$P/.claude-plugin/plugin.json` has `"name": "vmlpowers-frontend"` and `"version": "0.1.0"`; marketplace has an entry with `"source": "./plugins/vmlpowers-frontend"`; `claude plugin validate $P` exits 0.
  - `--core` mode: listed in Task 7.
  - `--all` = plugin-level + every skill + `$P/agents/frontend-auditor.md` exists + `--core`.

- [ ] **Step 2: Run it to see it fail**

Run: `bash scripts/check-frontend-plugin.sh writing-frontend-code`
Expected: FAIL lines (missing plugin.json, missing SKILL.md).

- [ ] **Step 3: Create the scaffold**
  - `plugin.json`: same shape as `.claude-plugin/plugin.json`, with `name` `vmlpowers-frontend`, `version` `0.1.0`, description "Frontend skills for vmlpowers: VML coding conventions, UI design gate, Playwright e2e tests, readiness evaluation", same author/homepage/repository/license, keywords `frontend, react, nextjs, playwright, design`.
  - Marketplace: append to `plugins` `{ "name": "vmlpowers-frontend", "description": <same>, "version": "0.1.0", "source": "./plugins/vmlpowers-frontend", "author": { "name": "VML" } }`. Keep core as `plugins.0` (`.version-bump.json` relies on that index).
  - `README.md`: what the plugin holds (four skills + agent), install alongside core, prerequisite: the external `frontend-design` plugin is recommended for the design gate's Route B (fallback exists).
  - `.version-bump.json`: add `"plugins/vmlpowers-frontend"` to `audit.exclude`.

- [ ] **Step 4: Run plugin-level checks**

Run: `bash scripts/check-frontend-plugin.sh writing-frontend-code 2>&1 | grep -v 'skills/writing-frontend-code'` — Expected: no plugin-level FAIL lines (skill FAILs remain until Task 2). Run: `bash scripts/bump-version.sh --check` — Expected: "All declared files are in sync at 0.0.4".

- [ ] **Step 5: Commit** — `git add plugins scripts/check-frontend-plugin.sh .claude-plugin/marketplace.json .version-bump.json && git commit -m "Scaffold vmlpowers-frontend plugin and structure checker"`

---

### Task 2: Handoff file for stripped app-specific content

**Files:**
- Create: `docs/superpowers/handoff/2026-12-04-frontend-app-notes.md`

**Interfaces:**
- Produces: a file with two top-level sections, `## customer-portal-nextjs (vml-frontend)` and `## annotation-tool (vml)`, plus `## Workspace-specific` for anything else. Each entry: `### <source file>:<line range>` followed by the passage verbatim in a fenced block. Tasks 3–6 strip exactly these passages; Task 8 consumes the file; Task 10 deletes it.

- [ ] **Step 1: Copy every passage the strip list removes, verbatim, before any skill is moved.** Sources (grep `$SRC` with the Task 1 forbidden-strings regex to find them all):
  - `frontend-coding-conventions/SKILL.md` lines with "existing codebase uses `type`", "(codebase is already compliant)", "default exports are the established pattern in this codebase".
  - `frontend-coding-conventions/typescript.md`: line 2 description ("for this codebase"), line 63 comment, line 168 `AnnotationMetrics.tsx`/`AuthContext.tsx` call-out, line 194 default-exports paragraph.
  - `frontend-e2e-testing/structure.md` lines 57, 110–127 portal grounding; `app-adaptations.md` portal SSR reference (lines 13–38) and Vite/annotation-tool specifics (40–55, 106); `cross-platform.md` annotation-tool refs (lines 21, 28, 43–50, 66, 74, 80–88); `SKILL.md` line 75 portal/Vite seam names.
  - `frontend-evaluation/SKILL.md` "Per-App Context" section (lines 136–139).

- [ ] **Step 2: Verify coverage** — Run: `grep -rnE '<Task 1 forbidden regex>' $SRC/frontend-* | wc -l` and confirm each hit's file:line falls inside some `###` range in the handoff file (check by eye; list any miss and add it).

- [ ] **Step 3: Commit** — `git commit -m "Preserve app-specific frontend skill content for relocation"`

---

### Task 3: `writing-frontend-code`

**Files:**
- Create: `plugins/vmlpowers-frontend/skills/writing-frontend-code/{SKILL.md,ux-laws.md,feedback-patterns.md,table-design.md,typescript.md,state-management.md,forms.md}` (copied from `$SRC/frontend-coding-conventions/`)

**Interfaces:**
- Consumes: checker (Task 1), handoff file (Task 2).
- Produces: skill `vmlpowers-frontend:writing-frontend-code`; files referenced by later tasks as `writing-frontend-code/<file>.md`.

- [ ] **Step 1: Run the checker to see it fail** — `bash scripts/check-frontend-plugin.sh writing-frontend-code` → FAIL (SKILL.md missing).
- [ ] **Step 2: Copy the files, then adapt:**
  - Frontmatter: `name: writing-frontend-code`; description built from the old description + the "Activation" keyword list (frontend keywords, `*.ts/*.tsx/*.jsx`, "what's the convention for …"); drop `user-invocable`.
  - Remove the "## Activation" section; keep the "Design-Intent Trigger" rule as a short "## Design work" section pointing to `vmlpowers-frontend:designing-frontend-ui`.
  - Replace every stripped passage (Task 2) with "follow the local pattern of the app you're in" phrasing, keeping the rule itself (e.g. "`type` for domain models where the app already does so").
  - `ux-laws.md` line 8: replace the hard "Always invoke `frontend-design:frontend-design`" with "For new UI, the design gate in `vmlpowers-frontend:designing-frontend-ui` decides whether `frontend-design:frontend-design` is used."
  - `@file.md` → `` `file.md` ``.
- [ ] **Step 3: Run the checker** — `bash scripts/check-frontend-plugin.sh writing-frontend-code` → exit 0.
- [ ] **Step 4: Commit** — `git commit -m "Add writing-frontend-code skill (from frontend-coding-conventions)"`

---

### Task 4: `designing-frontend-ui`

**Files:**
- Create: `plugins/vmlpowers-frontend/skills/designing-frontend-ui/{SKILL.md,claude-design-workflow.md}`

**Interfaces:**
- Consumes: `writing-frontend-code/*` paths (Task 3).
- Produces: skill `vmlpowers-frontend:designing-frontend-ui` with a "Gate already satisfied" exemption that Task 7 references by that heading.

- [ ] **Step 1: Add the Review Focus #5 and gate-exemption assertions to the checker** under the `designing-frontend-ui` branch: `grep -q '^### Gate already satisfied' SKILL.md`; `grep -qi 'not installed' SKILL.md` and that line mentions `writing-frontend-code`. Run → FAIL.
- [ ] **Step 2: Copy and adapt** (same format rules as Task 3; description absorbs the trigger verbs/nouns/files list). Rename all `frontend-coding-conventions` → `writing-frontend-code` / `vmlpowers-frontend:writing-frontend-code`.
- [ ] **Step 3: Add `### Gate already satisfied`** next to the Bypass in "The Gate": an approved spec that records the gate outcome (Route A artifacts — design manual, reference shots, Claude Design result — or Route B direction) satisfies the gate for the UI work that spec covers. Subagents executing a plan never run the gate; if their task needs UI design the spec doesn't cover, they stop and report. UI work outside any approved spec still triggers the gate. Add one row to the Rationalization Table: "There's a spec, so anything UI goes" → "The spec covers only what it describes. Uncovered UI work runs the gate."
- [ ] **Step 4: Add the Route B fallback:** "If `frontend-design:frontend-design` is not installed, say so and design the change in-repo following `vmlpowers-frontend:writing-frontend-code`."
- [ ] **Step 5: Run the checker** → exit 0 for `designing-frontend-ui`.
- [ ] **Step 6: Commit** — `git commit -m "Add designing-frontend-ui skill with spec-satisfied gate exemption"`

---

### Task 5: `writing-e2e-tests`

**Files:**
- Create: `plugins/vmlpowers-frontend/skills/writing-e2e-tests/{SKILL.md,structure.md,mocking.md,locators.md,assertions.md,mui-quirks.md,cross-platform.md,app-adaptations.md}`

**Interfaces:**
- Consumes: `evaluating-frontend-readiness/testing.md` path (exists after Task 6; the checker's resolve check is re-run in Task 6).
- Produces: skill `vmlpowers-frontend:writing-e2e-tests`.

- [ ] **Step 1: Run checker** → FAIL.
- [ ] **Step 2: Copy and adapt** (format rules as Task 3). Description absorbs the Playwright triggers (`e2e/**/*.spec.ts`, `*-helpers.ts`, `*-fixtures.ts`, `playwright.config.ts`, "e2e", "playwright", "page.route").
- [ ] **Step 3: Strip** per handoff: portal/annotation-tool file:line grounding becomes illustrative snippets with neutral names (`APP_E2E` flag for the seam, `src/...` placeholders). `app-adaptations.md` keeps the pattern: Next.js SSR-auth seam in every gate layer (middleware, server session read, protected layout, client provider) + build-env guard + security suite with seam OFF; Vite SPA seam via `import.meta.env` + `MODE !== "production"` guard; canvas-view screenshot exception. Add one line: "Each app documents its concrete seam in its own `CLAUDE.md` / `e2e/README.md`."
- [ ] **Step 4: Run checker** for `writing-e2e-tests` → only allowed FAIL is the unresolved `evaluating-frontend-readiness/testing.md` reference.
- [ ] **Step 5: Commit** — `git commit -m "Add writing-e2e-tests skill (from frontend-e2e-testing)"`

---

### Task 6: `evaluating-frontend-readiness` + `frontend-auditor` agent

**Files:**
- Create: `plugins/vmlpowers-frontend/skills/evaluating-frontend-readiness/{SKILL.md,accessibility.md,presentation-layer.md,data-and-state.md,user-flows.md,architecture-and-quality.md,performance.md,security-and-privacy.md,testing.md,observability.md}`
- Create: `plugins/vmlpowers-frontend/agents/frontend-auditor.md`

**Interfaces:**
- Consumes: `writing-frontend-code/*` paths.
- Produces: agent type `vmlpowers-frontend:frontend-auditor`; skill dispatches it for Modes 3/4.

- [ ] **Step 1: Add checker assertions** for this skill: `frontend-auditor.md` exists with frontmatter `name: frontend-auditor` and `model: inherit`; SKILL.md contains `vmlpowers-frontend:frontend-auditor`; SKILL.md does **not** contain `Total / 166` scoring procedure headings (`^## How to Score a Category`) — those move to the agent. Run → FAIL.
- [ ] **Step 2: Copy and adapt the skill** (format rules as Task 3; description absorbs both activation paths). Remove the "no coupling to vmlpowers / superpowers lifecycle stages" sentence. Replace "Per-App Context" with: "Identify whether the app is SSR (Next.js App Router) or a client-only SPA; categories §12, §15, §16, §18 score differently per kind (see topic files)." Rename all cross-refs to `writing-frontend-code/...`.
- [ ] **Step 3: Split modes.** SKILL.md keeps Mode 1 (design completeness checklist) and Mode 2 (passive advisory). Modes 3/4 become: "When the user asks to evaluate / score / audit / 'is this prod-ready', dispatch `vmlpowers-frontend:frontend-auditor` with the scope (repo, path, or named categories) and relay its report." The category table and topic files stay in the skill (single source of truth).
- [ ] **Step 4: Write `frontend-auditor.md`** in the shape of `agents/code-analyzer.md` (frontmatter `name`, multi-line `description` with two `<example>` blocks — full eval and targeted eval — and `model: inherit`). Body: read `evaluating-frontend-readiness/SKILL.md` and the topic files for the categories in scope (located next to this agent's plugin, under `skills/evaluating-frontend-readiness/`); the moved "How to Score a Category" rules; output format from old Mode 3 (per-category band 0/Low/Mid/High with `file:line` evidence, score, total / 166 and %, top 3 recommendations; scoped subsets mark the rest N/A and compute % over assessed only); never modify code.
- [ ] **Step 5: Run checker** for `evaluating-frontend-readiness` and re-run for `writing-e2e-tests` → both exit 0.
- [ ] **Step 6: Commit** — `git commit -m "Add evaluating-frontend-readiness skill and frontend-auditor agent"`

---

### Task 7: Core vmlpowers hand-offs

**Files:**
- Modify: `skills/brainstorming/SKILL.md:29` (checklist step 5), `:66`, `:135-136`
- Modify: `skills/using-vmlpowers/SKILL.md:102`
- Modify: `agents/code-reviewer.md` (section 2 "Code Quality Assessment")
- Modify: `skills/requesting-code-review/code-reviewer.md` (Review Checklist, after "Code Quality")
- Modify: `agents/test-writer.md` (section 1 "Understand the Implementation")
- Modify: `skills/subagent-driven-development/implementer-prompt.md` ("Your Job" area)
- Modify: `skills/executing-plans/SKILL.md` (Step 2 "Execute Tasks")
- Modify (via script): `package.json`, `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` → `0.0.5`

**Interfaces:**
- Consumes: skill names from Tasks 3–6; heading `### Gate already satisfied` (Task 4).

Spec deviation, flagged: `guiding-pr-review` is **not** modified — its Hard Constraints forbid critiquing code quality, so conventions don't belong there.

- [ ] **Step 1: Add `--core` checks** to the checker:
  - `grep -c 'vmlpowers-frontend:' <file>` ≥ 1 in each modified core file above.
  - Every line in `skills/` and `agents/` (outside `plugins/`) containing `vmlpowers-frontend:` also contains `installed` (Review Focus #1).
  - `skills/brainstorming/SKILL.md` no longer contains `Do NOT invoke frontend-design`; contains `designing-frontend-ui` and `evaluating-frontend-readiness`.
  - `implementer-prompt.md` contains `Gate already satisfied` and the phrase `stop and report` (Review Focus #4).
  - `bump-version.sh --check` reports `0.0.5`.
  Run `bash scripts/check-frontend-plugin.sh --core` → FAIL.
- [ ] **Step 2: brainstorming.** Replace line 66's blanket ban with: terminal state is still writing-plans; the one exception — if the `vmlpowers-frontend` plugin is installed and the design involves UI work, run `vmlpowers-frontend:designing-frontend-ui`'s gate during "Present design" and run `vmlpowers-frontend:evaluating-frontend-readiness` Mode 1 checklist; record the route outcome and every checklist category as addressed or explicitly deferred in the spec. Mirror in the checklist (step 5) and in the "Implementation" bullets at 135–136 ("Do NOT invoke any other skill" gets "after the spec is approved").
- [ ] **Step 3: using-vmlpowers line 102** → "**Implementation skills second** (e.g. `vmlpowers-frontend:writing-frontend-code` when that plugin is installed, mcp-builder)".
- [ ] **Step 4: Reviewers.** One bullet each in `agents/code-reviewer.md` §2 and `requesting-code-review/code-reviewer.md` checklist: "If the `vmlpowers-frontend` plugin is installed and the diff touches `.ts/.tsx/.jsx` frontend code, review against `vmlpowers-frontend:writing-frontend-code`; for `e2e/**` or `playwright.config.ts`, also `vmlpowers-frontend:writing-e2e-tests`."
- [ ] **Step 5: test-writer** §1 bullet: "If the `vmlpowers-frontend` plugin is installed and the tests are Playwright / e2e, follow `vmlpowers-frontend:writing-e2e-tests`."
- [ ] **Step 6: Implementers.** `implementer-prompt.md` and `executing-plans` Step 2, one paragraph each: "If the `vmlpowers-frontend` plugin is installed: UI design decisions come from the approved spec (the design gate's *Gate already satisfied* case) — do not run the design gate. If your task needs UI design the spec doesn't cover, stop and report instead of designing."
- [ ] **Step 7: Bump core** — `bash scripts/bump-version.sh 0.0.5 && bash scripts/bump-version.sh --audit` → no UNDECLARED files.
- [ ] **Step 8: Run** `bash scripts/check-frontend-plugin.sh --all` → exit 0.
- [ ] **Step 9: Commit** — `git commit -m "Hand off to vmlpowers-frontend skills from core when installed; bump to 0.0.5"`

---

### Task 8: Load verification (manual, reported to the user)

**Files:** none changed (fixes, if any, go back into the owning task's files).

- [ ] **Step 1:** `claude plugin validate plugins/vmlpowers-frontend` and `claude plugin validate .` → both pass.
- [ ] **Step 2:** `claude plugin marketplace add $(pwd)` then `claude plugin install vmlpowers-frontend@vmlpowers-dev` (ask the user before installing into their environment). `claude plugin details vmlpowers-frontend` → lists 4 skills and 1 agent.
- [ ] **Step 3: Smoke prompts** in a fresh session (`claude -p`), report the skill loaded for each:
  - "Add an empty state to the invoices table component in src/components/InvoicesTable.tsx" → `designing-frontend-ui` gate asks the route question.
  - "Write a Playwright spec for the login redirect" → `writing-e2e-tests`.
  - "Is this frontend prod-ready? Score it." → `frontend-auditor` dispatched.
  - "Add a retry to the Go Pub/Sub consumer" → no frontend skill loads.
- [ ] **Step 4:** Report results to the user; no commit.

---

### Task 9: Relocate app notes and retire old skills (other repos)

**Files:**
- Modify: `/Users/marek.tomko/Documents/projects/vml-frontend/customer-portal-nextjs/CLAUDE.md` (new "## E2E auth seam (reference implementation)" section) — branch `frontend-skills-app-notes`
- Create: `/Users/marek.tomko/Documents/projects/vml/js/annotation-tool/CLAUDE.md` (e2e seam + cross-platform notes) — branch `frontend-skills-app-notes`
- Delete: `/Users/marek.tomko/Documents/projects/claude-van-damme/.claude/skills/{frontend-coding-conventions,frontend-design-workflow,frontend-e2e-testing,frontend-evaluation}/`; Modify: `claude-van-damme/README.md` (one line: frontend skills come from `vmlpowers-frontend`) — branch `move-frontend-skills-to-vmlpowers`

**Interfaces:**
- Consumes: handoff file (Task 2).

- [ ] **Step 1:** In each repo, `git checkout -b <branch>` off an up-to-date default branch (both currently on `main`; leave untracked files alone).
- [ ] **Step 2:** Write the handoff sections into the app files, adapted to read as that app's own docs (file:line refs kept — they're correct in the owning repo). Verify each file:line reference still exists in the app repo (`sed -n '<range>p'`); fix stale ones.
- [ ] **Step 3:** In claude-van-damme, delete the four directories and add the README line. Verify: `grep -rnE 'frontend-coding-conventions|frontend-design-workflow|frontend-e2e-testing|frontend-evaluation' . --exclude-dir=.git --exclude-dir=node_modules` → no hits outside submodules.
- [ ] **Step 4:** Commit in each repo (trailer per Global Constraints). Do not push; report branches to the user and ask before opening PRs.

---

### Task 10: Clean up handoff

**Files:**
- Delete: `docs/superpowers/handoff/2026-12-04-frontend-app-notes.md`

- [ ] **Step 1:** Confirm every `###` entry of the handoff file landed in a Task 9 commit (`git -C <repo> show --stat`).
- [ ] **Step 2:** `git rm` the handoff file; `bash scripts/check-frontend-plugin.sh --all` → exit 0.
- [ ] **Step 3: Commit** — `git commit -m "Remove frontend app-notes handoff after relocation"`
