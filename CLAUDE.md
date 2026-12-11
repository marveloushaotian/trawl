# trawl rules

Scope: this repository. trawl is a daily literature feed for plasmid and phage
ecology: it fetches new papers, grades them with the Claude API against
`config/profile.md`, and writes the keepers to `README.md` (rolling two weeks)
and `archive/YYYY-MM.md` (permanent, by publication month). It runs entirely in
GitHub Actions; nothing runs on a laptop or on Puhti, so it does not inherit the
`/scratch/project_2018854` workspace rules and this file is the only home of its
rules.

## Layout

    config/profile.md        research profile and grading rules (Chinese) — the ONLY place
                             the selection criteria live; nothing in src/ hard-codes them
    config/sources.yaml      windows, models, 101 journals in two tiers, bioRxiv categories,
                             keyword sets, the PubMed and local microbial filters
    src/fetch.py             bioRxiv/medRxiv, Crossref and PubMed E-utilities
    src/screen.py            two-stage grading: haiku grades in batches of 20, sonnet
                             sets the final grade and writes the Chinese takeaway
    src/run.py               daily entry point; owns should_run(), the due-or-not rule
    src/backfill.py          screen one past calendar month: --month YYYY-MM
    src/archive.py           the per-month store, coverage, audit, and rendering
    src/render.py            README table rows and the Zotero mark
    src/evaluate.py          re-score a fixed case set against any profile version
    src/months.py            expand "2025-11..2026-08" into a month list
    src/zotero.py            read his Zotero library: refresh the marks, or measure
                             what trawl missed (runs on his Mac, not on the runner)
    src/make_cases.py        rebuild eval/cases.tsv, the three evaluation arms
    data/archive/months/     ONE FILE PER MONTH — the only thing a run writes
    data/archive/screened/   full audit, one TSV per month: every paper ever graded
    data/items.json          rolling 60-day working set for the README and dedupe
    data/runs.json           one record per run, with the UTC timestamp `at`
    data/screened.tsv        60-day hash ledger used by the daily dedupe
    data/zotero_dois.sha1    sha1[:16] of his Zotero DOIs, for the "in Zotero" mark
    eval/cases.tsv           300 scored cases in three arms (see Evaluation)
    archive/                 rendered month pages and their index

## Writes and commits

- A run writes **only** its own month files under `data/archive/months/` and
  `data/archive/screened/`. Everything else — `picks`, `coverage`, the rendered
  `archive/*.md` and its index — is derived from those by `archive.rebuild()`.
- Two runs can therefore never touch the same file, which is what makes the
  commit sequence safe. Every workflow commits in this order: stage only the
  per-month files, commit, `git checkout -- .` to drop rendered files, fetch,
  rebase (cannot conflict), re-run `python src/archive.py --rebuild`, `git add
  archive/`, amend, push; on failure `git rebase --abort` and retry up to three
  times. Do not replace this with `git pull --rebase` — a conflict there leaves
  unmerged files and every later retry fails with "Pulling is not possible".
- `actions/checkout` must pass `ref: main`. The default checks out the SHA at
  dispatch time, so a matrix of months would all start from one stale snapshot
  and every commit after the first would conflict.

## Never pay to grade a paper twice

- `data/archive/coverage.json` is derived from the months' `covered` ranges.
  `backfill.py --month` screens only the days inside the month that no run has
  covered, so re-running a finished month costs nothing and is safe.
- `archive.screened_index()` reads the per-month audit TSVs and gives
  paper-level protection, which the 60-day `data/screened.tsv` cannot. Keep
  both: the ledger catches same-week repeats, the index catches everything else.
- `--replace` fetches a whole month again, ignoring coverage, but still skips
  every paper in `screened_index()`: it pays only for papers no run has graded,
  which makes it the way to recover what a fetch bug dropped. Grading a paper a
  second time on purpose means removing its audit row first.

## Dates

- A paper's `date` decides which month it is filed under, and `backfill.py`
  drops any candidate dated outside the month it is screening. Crossref is
  queried by DOI registration (`created`), so its records are dated the earlier
  of `published-online` and `created`, never the print or issue date: ASM
  journals deposit no online date, and their issue date falls a month or two
  later, outside the window the paper was fetched in. The issue date wins only
  when it is more than 180 days earlier than that: ASM deposited its whole
  back catalogue again on 2020-01-01, and those DOIs are old papers.

## When a run is due

- `run.py::should_run()` is the only place the rule lives. Once per Helsinki
  day, at whatever hour a trigger arrives, never within `MIN_GAP_HOURS` (6) of
  the previous run. The gap stops a late-evening run and one just after midnight
  from splitting a day's papers across two near-empty lists.
- The rule was once duplicated in the workflow's gate step. It drifted, the
  workflow passed and `run.py` refused, and two days of lists were silently
  skipped. The gate step is gone; do not reintroduce it.
- GitHub delays scheduled runs on this account by hours and drops most of a
  high-frequency cron: an hourly cron fired twice in 26 hours. `daily.yml`
  therefore asks for `17 * * * *` and lets whichever trigger arrives first do
  the work. `marveloushaotian/marveloushaotian` dispatches a backup twice a day
  using a fine-grained PAT in its `TRAWL_DISPATCH_TOKEN` secret, with
  `as_schedule: true` so the due-or-not rule still applies. Runs currently land
  shortly after midnight Helsinki.

## Changing the grading rules

- Edit `config/profile.md` and nothing else. Grades come from that file plus the
  paper; `src/screen.py` only moves text.
- Never A/B a profile change by eye. Dispatch `evaluate.yml` with `baseline` set
  to the commit before the change: it scores `eval/cases.tsv` against both
  profiles in one job, same abstracts, same pipeline, and commits
  `eval/report.md` and `eval/report-baseline.md`. One run is about 10 minutes
  and $0.06, and touches nothing under `data/` or `archive/`.
- The three arms answer different questions. `in-zotero-but-dropped`: papers he
  saved that trawl graded low — recall. `previously-selected`: precision.
  `rejected-and-not-saved`: 100 papers drawn from the 413k the screener has
  rejected — **this is the one that catches a loosened rule inflating the daily
  list**, and the arms above cannot see it. A rule that moves it above a few
  percent is too loose whatever the other two say.
- Screening is not deterministic. The same cases and the same profile score
  within about ±3 of each other, so a difference of three papers is noise.
- Judge a paper by its finding, not its sample. The profile says so; the mainlines
  name infant gut because that is the cohort he has, not because other samples are
  out of scope.

## First session on this machine

The clone at `~/GitHub/trawl` was placed there by the handover, not by him. Do
these yourself at the start of the first session; none of them is his to do.

- `rm -f .git/stale-*` and then `git pull`. The handover put this clone here
  from an environment that could not delete files in the folder, so git's own
  lock files were renamed aside rather than removed, and the clone stopped one
  commit short. Nothing reads the renamed files; git itself is in working order.
- `gh auth status` needs the `workflow` scope before `gh workflow run` works. If
  it is missing, either run the workflows from the repository's Actions tab,
  which needs no scope, or run `gh auth refresh -s workflow` — that one opens a
  browser page he has to approve, so say why before starting it.
- `ANTHROPIC_API_KEY` is only needed to screen papers locally. Every scheduled
  run uses the repository secret instead. The value is in Notion under
  Keys & Tokens → "Anthropic API · trawl".
- Confirm the feed is still current before anything else: the date on the first
  line of `README.md` and the last entry of `data/runs.json` should both be
  today or yesterday. If they are not, read the "When a run is due" section
  before concluding anything is broken — GitHub's delays look like failures.

## Running it locally

- Everything but the Anthropic calls works offline of the runner. `export
  ANTHROPIC_API_KEY=...` (the value is in Notion under Keys & Tokens) and
  `python src/run.py --window-days 3` does a real run; `--render-only` rebuilds
  `README.md` from `data/` and spends nothing.
- A local run commits nothing. Check `git status` and push deliberately, or
  `git checkout -- .` to throw the run away.
- `python src/zotero.py --refresh` rewrites `data/zotero_dois.sha1` from
  `~/Zotero/zotero.sqlite`; `--overlap` prints how much of the library trawl
  selected, graded low, or never fetched, per work and not per DOI. It opens the
  database `immutable=1`, so Zotero can stay open.
- `python src/make_cases.py` rebuilds the evaluation arms. Regenerating changes
  what a score means: do it in its own commit, never with a profile change, and
  re-run `evaluate.yml` afterwards so the reports match the new cases.

## Costs and limits

- About $0.0002 a paper: a daily run is a few cents, a backfilled month about $1.
- The key is the `ANTHROPIC_API_KEY` secret, Console workspace `trawl`. Both the
  organisation limit and that workspace's limit are $100 a month; a long backfill
  will reach them and pause the API until the 1st. Only he can raise them, in the
  Console under Spending & usage → Spend limits, and the workspace limit is a
  separate control from the organisation one.

## Conventions

- Single `main` branch, no feature branches, no pull requests. Commit and push
  straight to `main`, author "Haotian Zheng", never a `Co-Authored-By` trailer.
- Controlled cohort data and participant-level records never enter this
  repository: it is public, and it holds only public metadata and DOI hashes.
