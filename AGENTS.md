# Repo contract — aemo-historical-prices

Read this before touching anything. It says how work in this repo is allowed to happen, for design
passes and logic/integrity passes alike: what is published, who writes what, which data shapes are
frozen, and how to prove a change works. The family conventions and shared AEMO facts below are
generated from the `agent-contracts` repo; where this file's repo-specific rules are stricter, they win.

<!-- BEGIN agent-contracts:family -->
<!-- source: family/AGENTS.family.md sha256:38f7d7ed6209 — edit in cutout-z/agent-contracts, not here -->
## Family conventions (every repo, every agent)

*Generated from `agent-contracts/family/AGENTS.family.md`. Edit it there, never here: a drift check
reports any local edit.* These apply to every agent (Hermes, Claude Code, Codex or any other),
whatever app drives it. Where this repo's own rules (above or below this block) are stricter, they
win. Machine-specific conventions (which checkout is which, the lane runtime, where memory lives)
are in the owner's private contract, which reaches agents through their user-level instructions
where a harness supports it.

### Branches, concurrency, cleanup

- Work in a working clone, on a branch, never in a live or serving checkout: a live checkout is what
  serves or publishes, so an edit there goes out unreviewed. Merge to `main` only if this repo's
  contract says the agent may; otherwise push the branch and hand back for review.
- Other agents may be working in this repo right now. Fetch before you act. If a branch moved
  unexpectedly, or files you didn't touch changed, stop and report rather than reconcile.
- Use a worktree for parallel work, not a second clone. The exception is a live checkout: use a
  separate clone, because adding a worktree writes into the live checkout's `.git`. At session end,
  remove the worktrees you created and leave each checkout on the branch it was on when you arrived:
  a leftover worktree pins its branch, and a checkout left on your branch changes what the next
  agent, or a server running from it, sees.
- Push every branch you want kept. An unpushed branch is one disk failure from gone.

### Instructions and automation

- **`AGENTS.md` is the only instruction file.** `CLAUDE.md`, or any other harness-specific file, holds
  just a comment line and `@AGENTS.md`. Other harnesses never read those files, so a rule or fact put
  there reaches only one agent.
- **Nothing you depend on lives only in one harness or app.** Hooks, slash commands, plugins, app
  quick actions and app-scheduled tasks may speed things up. The only copy of any automation or rule
  goes in this repo (scripts, `AGENTS.md`) or the owner's scheduler, because the harness or app may be
  swapped.
- **Name the tier, not the model.** Briefs, skills and procedures say a tier and an effort (tier 0
  mechanical, 1 routine, 2 standard, 3 hard or review, 4 vision); `agent-contracts/tiers.yaml` maps
  each tier to a model per harness. Models change often, so a name in a skill goes stale.
- **A fact other agents need goes where they load it**: this repo's `AGENTS.md` Facts, with source
  and date. If it applies across repos, propose it for the shared facts block in your handback. Your
  own memory or skills are invisible to the other agents.

### Standing permissions and the owner's decisions

The owner's instruction in the current session covers that action only, not similar later ones:
the yes was for what the owner saw, not for what follows. A repo contract may record a standing
permission (e.g. "the agent merges to `main` once `check.sh` is green"). It counts only for the
actions and the agents it names, only in the repo whose contract records it, and only as that text
stands on `origin/main` when you start. It never covers adding, widening or rewording a standing
permission, or any other change to `AGENTS.md` or this block: those need the owner's yes in the
current session, and so does any widening of a harness's permissions. One kind of change
needs no yes: outside the stamped blocks, correcting a statement of fact in `AGENTS.md`, a README or
any other doc (a count, a path, a name, a version, a file layout, a deploy trigger, what code does
today) to match what you checked by running or reading the code or the live state, with that check
in the commit message. A line describing an instrument (a gate, a test, a verify step) or a
scheduled job's timing stays outside this: it changes with the instrument or the job, the way that
kind of change lands. Make the correction whenever you find the mismatch, as part of your change or
a small one of its own; the owner ruled on 2026-12-06 that these fixes are always a yes, so they are
never a decision to raise. A sentence that says what an agent, a tool or a check does or may do is a
rule, even when it reads as a fact, and a rule needs the yes.

**Fix on sight.** A defect you notice while working that one small commit fixes (a stale fact, a
typo, a broken link) goes into the change you are making, before that change's review, and lands
the way its kind of change lands (below). When it needs the owner's yes, raise it in the same turn,
the way the owner's private contract says decisions reach them (with none, a question in your
reply). An instrument you find wrong is the exception: say so and leave it, as below. Being outside
the task or the approved edit is a reason to ask, never a disposition.

The owner wants to decide, not approve. Finish the work, land it and roll it out yourself where the
owner's private contract or the repo contract says you may, and bring the owner only a **decision**:
a choice between materially different outcomes, a matter of taste, or a scope change. Put each one
where the owner reads decisions (the private contract says where), with the options and your pick,
and carry on with everything that doesn't depend on it. Never choose a default for a decision you
raised: the work that depends on it waits. The owner's private contract names the landing and
rollout scripts; an agent without it pushes the branch and hands back, as "Branches" above says.

Some things keep a condition however the work is landed, and some stay the owner's. Name each one
you touch in the handback:

- **Publishing**: anything that changes what other people can see (`main` on a published repo,
  Pages, public data files) lands only through the landing script with a reviewer's verdict on
  record.
- **Data and ETL**: data files, pipeline code and data contracts (columns, keys, paths, schemas)
  land only with a reviewer's verdict on record (the landing script takes it, quoted from the review that ran, never written for the flag). Lanes, dashboards
  and other repos read them, and a change breaks them silently.
- **The instruments**: `check.sh`, guard tests, audit and verify scripts. They are how anyone,
  including you, knows a change works. Never weaken one to make something pass. If one is wrong,
  say so and leave it.
- **Another agent's state**: another agent's memory, config or notes, and the vault notes other
  agents are generated from. The owner says which of these any agent may change without asking; the
  rest wait for the owner's yes. The owning agent can't see your edit, so commit it where it's
  visible, and edit the source rather than a generated copy.
- **Backups and the owner's media**: never touched by any agent, and never a target of a cleanup,
  sync or delete.
- **Scheduled jobs and services** change through the rollout script where one covers them; a job the
  script doesn't know waits for the owner.

Never read, quote or commit secrets (`.env`, auth files, keys, tokens): repos, transcripts and
handback notes get copied and published.

### Verification standard

- A change is done when you have seen the evidence yourself, in this turn: name the command that
  proves it, run it, and read its full output and exit code (tests: exact counts, failures named,
  pre-existing failures shown to exist on `main`; UI: a real browser render, or a plain statement that
  it wasn't rendered and why). "Should work" is not a status (adapted from obra/superpowers
  `verification-before-completion`).
- For a fix, show its test fails with the fix reverted and passes with it applied; otherwise nothing
  shows the test exercises the fix. Run the reverted side in a scratch worktree at the base commit
  with only the new test copied in, and leave your working copy as it is: a file swapped behind the
  edit tool makes its next write fail with "File has been modified since read".
- Don't relay another agent's or subagent's numbers. Re-run or read the evidence yourself: a relayed
  number can't be traced, and you are the one signing the handback.
- A repo's **verify recipe** is the end-to-end check its `AGENTS.md` names: the steps that run the
  real app or pipeline and inspect the result. Run it before you call a change done. When a repo has
  none and you worked out how to run it, put those steps in the handback as a proposed recipe.
- Three fix attempts on the same failing check is the limit, unless a narrower one applies (a
  review's round cap). An attempt is a change made as the fix; a diagnostic probe is not one. When the
  third still fails, the cause isn't understood: stop fixing and bring the owner a decision, with
  options and your pick, the failing output and what each attempt changed (the private contract says
  where; with none, a question in your reply).
- A flaky test is a defect to report. Re-run it to show the flake and report every run, green and
  red, on the base as well as on your change: a test that flakes only with your change is your
  change's failure. Then trace the cause. In the code under test, it is a defect to fix like any
  other; in the test itself, it is an instrument found wrong: say so and record it where it will be
  picked up. A failure shown flaky on the base doesn't block your change. A retry, sleep or skip added
  to the code or config hides the failure from every later run.

### Attribution and handback

- **Every commit names its agent** in a trailer, so audits and the owner's digest can tell which agent
  made each change, whatever app drove it: `Co-Authored-By: <Agent> <model> <email>`, e.g.
  `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`. `<Agent>` is one word (`Claude`,
  `Codex`, `Hermes`, …); `<model>` is the model name without a provider prefix (e.g. `Opus 5.5`,
  `deepseek-v4.1-flash`). The email goes in angle brackets: Claude `noreply@anthropic.com`, Hermes
  `noreply@nousresearch.com` (as in existing commits), any other agent `<agent>@agents.invalid`.
  Audits match the key case-insensitively and the first word of the value.
- **Commit with the repo's configured identity.** Never set or override `user.name` or `user.email`,
  and never pass `--author`: on a public repo, author fields are published.
- **End every piece of work with a handback note.** It is the durable record; app session lists and
  an agent's memory are not, and both may be swapped. Use the repo's own path and branch convention
  if it has one; it wins, including whether notes merge. Otherwise use
  `handbacks/<YYYY-MM-DD>-<topic>.md`. On a repo whose `main` is published (a public repo, or one that
  deploys or builds a site from `main`), commit the note on its own branch, `handback/<your-branch>`:
  push it, and never merge or delete it, so the record survives the work branch's merge without
  landing on `main`. On a public repo every pushed branch is public too, so keep notes there free of
  private details. The frontmatter goes above the first line of any repo template:

  ```yaml
  ---
  project: <project name as on the owner's dashboard>
  agent: <the trailer's Agent, lowercase: claude, codex, hermes, …>
  branch: <branch>
  pr: <owner/repo#number, one per PR; or none>
  status: <one line>
  closes: []                      # dashboard To-Do ids (c + 16 hex) this work finishes
  noticed:                        # everything seen and not finished; [] when nothing was
    - "<item> -> done: <evidence>"
    - "<item> -> tracked: <where it will be picked up>"
    - "<item> -> decision: <the card>"          # `-> card:` means the same
    - "<item> -> blocked: <what blocks it>"
  outstanding:                    # only decisions and items blocked outside the session
    - "decision: <the choice, where the card is>"
    - "to-do [mac-local] <item>; blocked on: <what>"   # the words `blocked on:` literally; [mac-local] = the owner's hands or login
  ---
  ```

  **A finished To-Do closes with the work.** When your work finishes a To-Do on the owner's dashboard,
  name its id (`GET /api/capture` lists the open ones): a line `Closes To-Do: <id>` in the PR body, and
  the id in `closes:`. The landing script closes each one when the PR merges; with no PR to land, close
  it yourself (`POST /api/capture/<id>/close` with an `X-Requested-With` header). A To-Do the work only mentions stays open.

  Then cover what changed, the evidence, what's left, and any decision the brief didn't cover. A
  `noticed:` item without one of the four dispositions, or an `outstanding:` item that names no
  blocker, is the mistake the drift scan flags on every note that has no `merged:` line (the field
  this schema replaced).
<!-- END agent-contracts:family -->

<!-- BEGIN agent-contracts:aemo-facts -->
<!-- source: facts/AEMO-FACTS.md sha256:b1d367751e0f — edit in cutout-z/agent-contracts, not here -->
## AEMO shared facts — every agent, every repo

One canonical home for cross-repo AEMO domain facts, so a fact established in one repo is never
invisible to an agent working in another (the battery-MLF lesson, 2026-10-05: the TLF orientation
was established inside one repo's rollout doc while other agents recomputed with the wrong factor).

**Who reads this:** any agent (Hermes, Claude Code, Codex) working in an AEMO repo. It is stamped
into each AEMO repo's `AGENTS.md` between `agent-contracts:aemo-facts` markers, and the logic-pass procedure
points here instead of duplicating facts. A fact here overrides anything remembered or re-derived.

**Read beside it (2026-10-21; paths in the `cutout-z/agent-contracts` checkout on `main`):** for a logic pass,
`agent-contracts/facts/aemo-logic-pass.md`; to pull NEMWEB, MMSDM or nemosis data, `agent-contracts/facts/nem-market-data.md`;
for an ETL publish or health failure, `agent-contracts/docs/data-pipeline-safety.md`.

**Maintenance:** append with date + source; supersede in place (`~~SUPERSEDED~~ <date> <reason>`).
Location: `agent-contracts/facts/AEMO-FACTS.md` (git, `cutout-z/agent-contracts`). Edit here only; `scripts/stamp.py` copies it into each AEMO repo's AGENTS.md.

| Fact | Detail | Verified | Source |
|---|---|---|---|
| TLF orientation | `TRANSMISSIONLOSSFACTOR` = **Import** MLF; `SECONDARY_TLF` = **Export** MLF for BIDIRECTIONAL (battery) units. A battery's export MLF comes from `SECONDARY_TLF`, never `TRANSMISSIONLOSSFACTOR`. Confirmed 51/51 differing batteries against AEMO's 2026-27 workbook. The MLF Tracker used the import factor for FY24-25/FY25-26 battery export values until fix `dbaf6f7` (2026-10-05); downstream battery revenue was restated (~−$13.1M across 26 batteries' months) after the fix. | 2026-10-05 | AEMO 2026-27 MLF workbook; `cutout-z/aemo-generator-credit-dashboard`: `audits/Logic Pass Rollout 2026-10-05.md` |
| FCAS regime | FCAS causer-pays contribution factors are DEAD — replaced by the Frequency Performance Payment (FPP) on 8 June 2025 (5-minute contribution factors on NEMWEB). Never recommend or resurrect causer-pays factor tracking; FPP cost-allocation factors per DUID are the future extension. | 2026-09-01 | AEMO/NEMWEB; credit repo `docs/FUTURE_DATA_SOURCES.md` |
<!-- END agent-contracts:aemo-facts -->

## The hard rules

1. **`main` is the public site.** GitHub Pages builds from a workflow that uploads the *whole repo root*
   (`.github/workflows/deploy-pages.yml`, `path: .`; repo and Pages are public). Anything committed to
   `main` is published: no screenshots, scratch, audit evidence or half-done work there. Work on a branch.
2. **`outputs/**` belongs to the data lane.** Never hand-edit, regenerate-and-commit, or "fix" a file in
   `outputs/`. The one exception is an audited history rewrite (`python -m src.main --full-refresh`)
   that the owner has said yes to, landed as code + outputs in **one** commit (`docs/peak-window-refresh-plan.md`).
3. **Don't run the pipeline or the lane.** `python -m src.main` downloads from AEMO/RBA and rewrites
   `outputs/`; `deploy/run-update.sh` checks out `main`, may `git reset --hard origin/main`, commits and
   pushes. `deploy/**` and `.github/**` change what gets published: only with the owner's yes.
4. **Never invent data.** Every figure on the page comes from `outputs/summary.csv` / `outputs/status.json`,
   which come from AEMO and the RBA G1 table. No mock rows, no placeholder numbers.
5. **Keep the gates green.** Tests and the output validator (below). A failing gate means the change or
   the test is wrong; say which.

## Facts

| | |
|---|---|
| What it is | NEM monthly spot prices (mean and peak RRP, nominal + CPI-real) for NSW1/QLD1/VIC1/SA1/TAS1, Jul 2003 → latest complete month (README) |
| Served by | `https://cutout-z.github.io/aemo-historical-prices/`; Pages `build_type: workflow` from `main` (GitHub API, 2026-10-08) |
| Deploy trigger | push to `main` touching `outputs/**`, `index.html`, `README.md` or the workflow (`deploy-pages.yml` `paths:`), or a manual run of `deploy-pages.yml` or `monthly-update.yml` (`workflow_dispatch`) |
| Page | `index.html` (482 lines, inline script), PapaParse 5.4.1 from jsDelivr, `assets/css/app.css` (committed, minified) |
| Shared sidebar | `index.html` loads `https://cutout-z.github.io/aemo-dashboards/nav.js` (repo `cutout-z/aemo-dashboards`, added 2026-10-10): the sidebar and phone top bar every AEMO dashboard shares. It changes there, not here, and a change there reaches this page with no PR here. It pads `body` by 232px at 1024px and wider, so check layout changes at that width. Keep the tag plain (not `defer`) at the end of `<head>` |
| CSS source | `assets/css/tailwind.src.css` (family tokens) + `tailwind.config.js` (Tailwind v3.4.17 standalone, `content: index.html, design/**`) |
| Pipeline | Python 3.11 (`monthly-update.yml`), pandas ≥ 2.0, openpyxl ≥ 3.1, requests (`requirements.txt`); `src/main.py` orchestrates |
| Data lane | NAS `ai-wif-runner` container, `nas-job aemo-historical-prices` → `deploy/run-update.sh` with `--months-back 2`, commits as `aemo-nas-bot` to `main`, writes `outputs/` only (`deploy/README.md`) |
| Lane commits | `summary.csv` changed → all `outputs/` as "Update historical price analysis YYYY-MM"; else only `status.json` as "Status check YYYY-MM-DD (no data change)" (`deploy/run-update.sh`) |
| Lane schedule | Daily (`README.md`, `deploy/README.md`). The current cron line `38 8 * * *` (08:38 AWST) is from the owner's host crontab, checked 2026-10-08, and is not in this repo. Bot commit history: data commits at 00:38 UTC (= 08:38 AWST) on the 1st of each month 2026-06 to 2026-10, then 2026-10-08; the date daily runs began is unverified (not in this repo) |
| Fallback runner | `monthly-update.yml`, manual `workflow_dispatch` only, commits as `github-actions[bot]` |
| Raw cache | `data/*.csv`, gitignored; empty on a laptop; NAS prunes after 120 days (`deploy/env.example`) |
| Theme | dark default; `localStorage` key `aemo-historical-prices:theme`; `?theme=light|dark` forces one (`index.html`) |
| Downloads | six xlsx links point at `github.com/cutout-z/aemo-historical-prices/raw/main/outputs/…` (`index.html`) |

## Data contracts (no change without the owner's yes)

- **`outputs/summary.csv`**: key `(region, year_month)`; columns `region, year_month, rrp_nominal,
  peak_rrp_nominal, total_intervals, peak_intervals, carbon_flag, cpi_estimated, rrp_real, peak_rrp_real,
  cpi_base`; booleans written `True`/`False`. 1,372 rows at `8987e57`.
- **Settled history**: outside the mutable window the guard freezes `rrp_nominal, peak_rrp_nominal,
  total_intervals, peak_intervals, carbon_flag` (`src/main.py` `_assert_settled_history_unchanged`).
  A code change that moves any of these for old months cannot merge alone (see *Pitfalls*).
- **`outputs/status.json`** keys `last_checked_utc/_awst, aemo_latest_month, cpi_latest_quarter,
  cpi_g1_publication_date, cpi_g1_last_modified_utc, sources.{aemo,rba_g1_cpi}`; the footer reads it.
- **Workbooks**: `{NSW,QLD,VIC,SA,TAS}_historical_prices.xlsx` (sheets Summary, Monthly Data, Heatmap)
  and `All_States_historical_prices.xlsx` (one sheet per region) — names pinned by the validator and the page.
- **Method decisions already taken**: peak = Mon–Fri 07:00–22:00 AEST by interval *end* stamp, public
  holidays included (audit M1, left by decision); CPI quarter-end anchoring, real = nominal for months
  past the newest quarter (README "Known limitations"); TAS starts Jun 2005; complete months only
  (exact interval counts); rolling periods 1/2/3/5/10/15/20 in workbooks, 1/3/5/10 on the page.

## Local preview and verify

```bash
cd <worktree> && python3 -m http.server 9382 --bind 127.0.0.1
# open http://127.0.0.1:9382/index.html   (needs internet for PapaParse; data is read from outputs/)
```

Port 9382 is this repo's: the design gates hard-code it (tag `design-2026-10-evidence`,
`scripts/verify-design.py`, `scripts/verify-interactions.py`). Sibling AEMO repos use 9360 (Negative Prices
preview, `AGENTS.md` on its `main`), 9370 (Renewable preview, `AGENTS.md` on its `main`), 9380 (MLF Tracker, `AGENTS.md` on its
`main` and its `design/2026-10` gates) and 9381 (Renewable gates, `scripts/verify-*.py` on its `design/2026-10`).
Negative Prices' gates on its `design/2026-10` branch also hard-code 9382, so don't run this repo's gates and
Negative Prices' gates at the same time; moving either is an instruments change that needs the owner's yes.
Reserved elsewhere, never use: 8050, 9250–9259, 9300, 9330, 9350, 9351 (unverified: not in this repo).
Pages serves the repo root, so serve the root.

```bash
python3 -m pytest -q -p no:cacheprovider tests   # baseline 2026-11-17 at aa7ad4d: 54 passed, 0 failed, 0 skipped
python3 tests/validate_outputs.py                # exit 0; reads outputs/ only
python3 scripts/compare-summaries.py OLD.csv NEW.csv   # rewrite gate: only peak columns may move
```

The validator fails if `status.json` is more than 12 h old (`STATUS_MAX_AGE_HOURS`): off the lane that
is environmental, not a regression. Verify page changes in a real browser (Playwright): table rows present, KPI tiles non-empty, footer shows "Data to … · CPI … ·
last checked …", both themes, phone width.

## Pitfalls that have bitten here

- **AEMO stamps the interval END.** The peak filter was one interval off (audit H1, fixed
  `1ea371f`, history restated `23f7575`). `tests/test_peak_window.py` pins the 07:00/22:00 edges.
- **Partial months.** TAS May 2005 (741 of 1,488 intervals) was published as a month (M4). Completeness
  is an exact interval count in NEM time, never a calendar test.
- **Code and outputs must land together.** Merging a definition change without restated outputs gives
  the lane a seam in the series or trips the settled-history guard and wedges it
  (`docs/peak-window-refresh-plan.md`).
- **`main` moves under you.** The lane commits on its own schedule and resets its clone onto
  `origin/main` if it cannot fast-forward (`d1bc992`). Expect your branch to be behind; never rewrite `main`.
- **CSS-only commits do not deploy.** `assets/**` and `tailwind.config.js` are not in the Pages
  `paths:` filter; a page change must ship `index.html` and `assets/css/app.css` together.
- **The CSS build and design gates are not on `main`.** `scripts/build-css.sh`, `verify-design.py` and
  `verify-interactions.py` exist only on tag `design-2026-10-evidence` (a `.gitignore` comment
  refers to `build-css.sh`). Restore them on your branch if you need them; whether they pass on current `main` is unverified.

## Working alongside other agents

The other writer to `main` is `aemo-nas-bot` (the lane). Any agent inspects or triggers the lane over the bridge (`nas-lane-ops` skill; the lane row is
`agent-contracts/ARCHITECTURE.md` §8.5). A logic pass is read-only on the pipeline. Its findings note
follows the format of `docs/logic-pass-2026-10-05.md` (filed on `main` before this rule; new notes don't
go there) and goes on `handback/<pass-branch>` per the family block, never on `main` (rule 1). Fixes go
on their own branch; merges to `main` have been the owner's (git log).

## Handback checklist

- [ ] Nothing committed to `main`; `git diff --stat origin/main` shows no `outputs/**`, `deploy/**`,
      `.github/**` (unless the owner said yes to that exact change).
- [ ] `pytest` counts stated (baseline 54 passed at aa7ad4d, 2026-11-17) and `tests/validate_outputs.py` exit code stated.
- [ ] Page changes: browser-verified at desktop and phone, both themes; `app.css` rebuilt and committed.
- [ ] Logic changes: which published columns would move, by how much, and whether an audited rewrite is needed.
- [ ] No design evidence or scratch files anywhere Pages would publish them.
