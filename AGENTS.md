# Repo contract — aemo-historical-prices

Read this before touching anything. It says how work in this repo is allowed to happen, for design
passes and logic/integrity passes alike: what is published, who writes what, which data shapes are
frozen, and how to prove a change works. The family conventions and shared AEMO facts below are
generated from the `agent-contracts` repo; where this file's repo-specific rules are stricter, they win.

<!-- BEGIN agent-contracts:family -->
<!-- source: family/AGENTS.family.md sha256:5e372e1b345a — edit in cutout-z/agent-contracts, not here -->
## Family conventions (every repo, every agent)

*Generated from `agent-contracts/family/AGENTS.family.md`; edit it there, never here (a drift check
reports local edits).* These apply to every agent, whatever app drives it. Where this repo's own rules
are stricter, they win. Machine-specific conventions are in the owner's private contract, which reaches
agents through their user-level instructions where a harness supports it.

### Branches, concurrency, cleanup

- Work in a working clone, on a branch, never in a live or serving checkout: an edit there goes out
  unreviewed. Merge to `main` only if this repo's contract says the agent may; otherwise push the branch
  and hand back for review.
- Other agents may be working here right now. Fetch before you act. If a branch moved unexpectedly, or
  files you didn't touch changed, stop and report rather than reconcile.
- Use a worktree for parallel work, except from a live checkout (a worktree writes into its `.git`): use a
  separate clone there. At session end, remove the worktrees you created and leave each checkout on the
  branch it was on when you arrived.
- Push every branch you want kept.

### Instructions and automation

- **`AGENTS.md` is the only instruction file.** `CLAUDE.md` and other harness files hold a comment line
  and `@AGENTS.md` (the drift check enforces it), so every harness reads the same rules.
- **Every automation and rule you depend on lives in this repo** (scripts, `AGENTS.md`) or the owner's
  scheduler. Hooks, slash commands, plugins and app-scheduled tasks may speed things up, but the harness or
  app may be swapped.
- **Name the tier, not the model.** Briefs, skills and procedures say a tier and an effort (0 mechanical,
  1 routine, 2 standard, 3 hard or review, 4 vision); `agent-contracts/tiers.yaml` maps tiers to models.
- **A job, script or scheduled task that uses a model asks for a tier through the shared route**
  (mac-ops `llm_backend` or `agent_runner`; off the Mac, the generated `models.json` loader), never a model
  id or provider SDK of its own, **and its registry entry (mac-ops `config/provider-consumers.json`) is live
  on mac-ops `main` before it lands** (a mac-ops change carries its own entry). Model ids live only in `agent-contracts/tiers.yaml`.
- **A fact other agents need goes where they load it**: this repo's `AGENTS.md` Facts, with source and
  date; one that applies across repos is proposed for the shared facts block in your handback.

### Standing permissions and the owner's decisions

The owner's instruction in a session covers that action only, not similar later ones. A standing
permission recorded in a repo contract (e.g. "the agent merges to `main` once `check.sh` is green")
counts only for the actions and agents it names, in that repo, as the text stands on `origin/main` when
you start. It never covers adding, widening or rewording a standing permission, any other change to
`AGENTS.md` or this block, or widening a harness's permissions: each needs the owner's yes in the current
session.

One kind of change needs no yes: outside the stamped blocks, correcting a statement of fact in
`AGENTS.md`, a README or any doc (a count, path, name, version, file layout, deploy trigger, what code does
today) to match what you checked by running or reading the code or live state, with that check in the
commit message. Make it whenever you find the mismatch (owner's ruling, 2026-12-06). It doesn't cover a
line describing an instrument (a gate, test or verify step) or a scheduled job's timing, which changes
with the instrument or job, nor a sentence saying what an agent, tool or check does or may do: that is a
rule, even when it reads as a fact.

**Fix on sight.** A defect you notice that one small commit fixes (a stale fact, a typo, a broken link)
goes into your change, before its review, and lands the way its kind of change lands. When it needs the
owner's yes, raise it in the same turn. Being outside the task is a reason to ask, never a disposition.
An instrument you find wrong is the exception: say so and leave it.

The owner wants to decide, not approve. Finish the work, and land and roll it out yourself where the
private contract or repo contract allows; bring the owner only a **decision** (materially different
outcomes, taste, or a scope change), with options and your pick, where the private contract says he reads
decisions (with none, a question in your reply). Carry on with what doesn't depend on it; never choose a
default for a decision you raised. Without the private contract, push the branch and hand back.

These keep a condition however the work lands; name each one you touch in the handback:

- **Publishing** (`main` on a published repo, Pages, public data files) lands only through the landing
  script with a reviewer's verdict on record.
- **Data and ETL** (data files, pipeline code, data contracts: columns, keys, paths, schemas) lands only
  with a reviewer's verdict on record, quoted from the review that ran. Other lanes and repos read them
  and break silently.
- **The instruments** (`check.sh`, guard tests, audit and verify scripts): never weaken one to make
  something pass. If one is wrong, say so and leave it.
- **Another agent's state** (its memory, config or notes, and the vault notes agents are generated from):
  the owner says which any agent may change without asking; the rest wait for his yes. Commit where the
  owning agent can see it, and edit the source, not a generated copy.
- **Backups and the owner's media**: never touched by any agent, nor a target of a cleanup, sync or delete.
- **Scheduled jobs and services** change through the rollout script where one covers them; any other
  waits for the owner.

Never read, quote or commit secrets (`.env`, auth files, keys, tokens).

### Verification standard

- A change is done when you have seen the evidence yourself, this turn: run the command that proves it and
  read its full output and exit code (tests: exact counts, failures named, pre-existing failures shown on
  `main`; UI: a real browser render, or a plain statement that it wasn't rendered and why). Adapted from
  obra/superpowers `verification-before-completion`.
- For a fix, show its test fails with the fix reverted and passes with it applied. Run the reverted side in
  a scratch worktree at the base commit with only the new test copied in, leaving your working copy as it is
  (a file swapped behind the edit tool fails its next write).
- Re-run or read evidence yourself rather than relaying another agent's numbers.
- Run the repo's **verify recipe** (the end-to-end check its `AGENTS.md` names) before calling a change
  done. With none, put the steps you used in the handback as a proposed recipe.
- Three fix attempts on the same failing check is the limit, unless a narrower one applies. (A diagnostic
  probe isn't an attempt.) Then stop and bring the owner a decision with options, your pick, the failing
  output and what each attempt changed.
- A flaky test is a defect to report: re-run it and report every run, green and red, on the base and on your
  change; one that flakes only with your change is your failure. Trace the cause: in the code under test,
  fix it; in the test, it is an instrument found wrong (say so, record it). A flake shown on the base doesn't
  block your change. Never add a retry, sleep or skip to hide it.

### Attribution and handback

- **Every commit names its agent** in a trailer: `Co-Authored-By: <Agent> <model> <email>`, e.g.
  `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`. `<Agent>` is one word (`Claude`, `Codex`, …),
  `<model>` has no provider prefix; the email is `noreply@anthropic.com` for Claude,
  `noreply@nousresearch.com` for Hermes, `<agent>@agents.invalid` for any other.
- **Commit with the repo's configured identity.** Never set `user.name` or `user.email` or pass `--author`:
  author fields are published.
- **End every piece of work with a handback note**, the durable record. Use the repo's own path and branch
  convention if it has one; otherwise `handbacks/<YYYY-MM-DD>-<topic>.md`. On a repo whose `main` is
  published (public, or deploys a site from `main`), commit the note on its own branch,
  `handback/<your-branch>`, push it and never merge or delete it; on a public repo keep it free of private
  details. Frontmatter, above any repo template:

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

  The drift scan flags a `noticed:` item without one of the four dispositions and an `outstanding:` item
  with no blocker. Then cover what changed, the evidence, what's left, and any decision the brief didn't
  cover.
- **A finished To-Do closes with the work.** Name its id (`GET /api/capture` lists the open ones) as a line
  `Closes To-Do: <id>` in the PR body and in `closes:`; the landing script closes it on merge. With no PR,
  close it yourself (`POST /api/capture/<id>/close` with an `X-Requested-With` header). A To-Do the work
  only mentions stays open.
<!-- END agent-contracts:family -->

<!-- BEGIN agent-contracts:aemo-facts -->
<!-- source: facts/AEMO-FACTS.md sha256:e81fc8610057 — edit in cutout-z/agent-contracts, not here -->
## AEMO shared facts — every agent, every repo

Cross-repo AEMO domain facts, stamped into each AEMO repo's `AGENTS.md` from
`agent-contracts/facts/AEMO-FACTS.md` (edit there only). A fact here overrides anything remembered or
re-derived: one repo's finding must reach the others (the battery-MLF lesson, 2026-10-05). Add a fact
with its date and source; supersede in place (`~~SUPERSEDED~~ <date> <reason>`).

**Read beside it** (in the `cutout-z/agent-contracts` checkout on `main`): for a logic pass,
`facts/aemo-logic-pass.md`; to pull NEMWEB, MMSDM or nemosis data, `facts/nem-market-data.md`; for an ETL
publish or health failure, `docs/data-pipeline-safety.md`.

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
