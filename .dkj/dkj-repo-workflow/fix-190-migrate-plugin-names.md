## fix/190-migrate-plugin-names

> **How this file is read.** A step is `- [ ]` until it is resolved -- `- [x]` done, or
> `- [~]` dropped with the reason, which exists so nobody ticks a box for work they did not do.
> open-pr and ship-pr both refuse while one is still open, and there is no `-Force`.
>
> **FOUR `###` HEADINGS, AND NEVER A FIFTH** -- PLAN, CREATE, TEST, DEPLOY are the whole top
> level. A section needing its own heading goes in as a `####` UNDER whichever of the four owns
> it. No gate in YOUR repo reads a heading, so this half is on you -- only the repo that authors
> this workflow refuses a fifth (Dave, August 26, 2026).
>
> **AND NOTHING BRANCH-SPECIFIC ABOVE THE FIRST OF THOSE FOUR HEADINGS** -- everything between the
> title and it is this guidance, which is identical in every branch document. A status line, a note about
> THIS branch or an instruction to a session belongs under one of the four, normally as a `####`
> in PLAN. THIS half open-pr refuses, in every repo, before the push -- it reads the shape, so a
> guidance block in your own language passes and your own paragraph here does not (Dave,
> August 26, 2026; refused since #1650).
>
> **DEPLOY takes no steps of its own, and it is WRITTEN LAST** -- it is what the branch DID, once
> TEST says so. Written while steps above it are still open it states an INTENTION, and no gate
> holds it against what landed: the step gate splits this file at that heading and counts only
> above it. The PR title is the one exception -- new-branch -Title writes it at creation, because
> open-pr composes the PR title from it. It is the one part of this file that travels verbatim
> into `CHANGELOG.md` at the merge. In each tier, write the reason
> ABOVE the Score line -- anything below it is discarded.
>
> Relative links in that text resolve FROM THIS DIRECTORY -- `CHANGELOG.md` sits here too, so
> write each path exactly as it reads in this file.
>
> For tier 1 audiences: management and the employer/commissioner -- this repo is a means of selling or delivering something else. That reader and nobody else -- what matters only
> inside this repo belongs under the first `**Score:**`. If the change reaches that reader
> not at all, N/A is a complete answer and the common one. **One hop and no further:** where that
> reader is itself a business, ITS own customers sit one hop past this repo and are never the reader
> here -- they take nothing this repo ships. Name the party that runs the upgrade, and score
> against them.
>
> The phase arc, the marks and the whole form: `DEVELOPMENT-portable.md`, which ships
> with this workflow.

### PLAN

- [x] Move to the plugin names of dkj-marketplace v7.0.0 (`dkj-policy` -> `dkj-repo-workflow`, `dkj-solutions` -> `dkj-repo-workflow-dkj`) and v8.0.0 (`dkj-subagents-alpha` -> `dkj-specialists-alpha`), the last consumer on the old names (DKJ-Solutions/dkj-marketplace#4618, step 4). Measured on `main` (e566a3f): both constitution imports in `CLAUDE.md` resolved to nothing, so every session here ran without the workflow's rules, silently. Settles #189 too.

### CREATE

- [x] `adopt-workflow-folder.ps1 -Apply` (v8.0.0): `.dkj/dkj-policy/` -> `.dkj/dkj-repo-workflow/` in one `git mv`; `scripts/repo-config.ps1` (4 paths), the PR template and both `CLAUDE.md` imports repointed.
- [x] `migrate-team-family.ps1 -Apply` (v8.0.0): the seam `.claude/specialists/` (only `always-on-baseline.json` since the clean slate) -> `.dkj/dkj-specialists/`, `Get-RosterPath` repointed, the `enabledPlugins` key renamed.
- [x] `.claude/settings.json`: `dkj-policy@` -> `dkj-repo-workflow@`, `dkj-solutions@` -> `dkj-repo-workflow-dkj@` (no permission pattern named either).
- [x] `Get-MojibakePaths` scans `.dkj/dkj-repo-workflow` first; the two older folder names stay scanned.
- [x] Statusline shim deleted and re-placed by `adopt-statusline.ps1 -Apply`, so it looks for `dkj-repo-workflow@` (dkj-marketplace#4252).
- [~] `branch-entry.yml` and `always-on-budget.yml` stay at `@main`: their own header says that is deliberate here.

### TEST

- [x] `migrate-team-family.ps1` ends with `[OK] every '@'-import in CLAUDE.md and the roster resolves`.
- [x] `check-always-on-budget.ps1`: 15,265 B against 100,000 B, `[OK]` (the path grew because the imports resolve again).

### DEPLOY: fix/190-migrate-plugin-names

This repo now uses the plugin names of dkj-marketplace v8.0.0: `dkj-repo-workflow`, `dkj-repo-workflow-dkj` and `dkj-specialists-alpha`, with the workflow folder at `.dkj/dkj-repo-workflow/` and the specialists seam at `.dkj/dkj-specialists/`. Before this, both `@`-imports in `CLAUDE.md` pointed at a plugin folder that no longer exists, so sessions here ran without the workflow's rules. On each machine, after the merge: `claude plugin install dkj-repo-workflow@dkj-marketplace --scope project`, the same for `dkj-repo-workflow-dkj` and `dkj-specialists-alpha`.

**Score:** 2

#### What makes this deploy extra special

N/A -- workflow tooling only; the website does not change.

**Score:** N/A

#### Pull Request

Migrate to the v7/v8 plugin names
