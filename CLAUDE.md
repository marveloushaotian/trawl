# trawl rules

Scope: this repository. trawl is Haotian's daily literature feed for plasmid and
phage ecology: new papers are graded with the Claude API against
`config/profile.md`, and the keepers go to `README.md` (rolling two weeks) and
`archive/YYYY-MM.md` (permanent, by publication month). It runs entirely in
GitHub Actions; nothing runs on a laptop or on Puhti, so it does not inherit the
`/scratch/project_2018854` workspace rules and this file is the only home of its
rules.

The code lives in `marveloushaotian/trawl-engine` (cloned at
`~/GitHub/trawl-engine`); this repository is a feed that calls its reusable
workflows. Rules about fetching, dates, the commit sequence, paying once per
paper and when a run is due are in that repository's `CLAUDE.md`. Engine changes
reach this feed at its next run, because the workflows call `@main`.

## Layout

    config/profile.md        research profile and grading rules (Chinese) — the ONLY place
                             the selection criteria live
    config/language.yaml     the Chinese wording of the engine's instructions and column
                             headers; changing it changes grades, so evaluate it first
    config/sources.yaml      feed title, timezone (Europe/Helsinki) and language (zh);
                             windows, models, 101 journals in two tiers, bioRxiv categories,
                             keyword sets, the PubMed and local topic filters
    .github/workflows/       daily, backfill, evaluate: callers of the engine's workflows
    data/archive/months/     ONE FILE PER MONTH — the only thing a run writes
    data/archive/screened/   full audit, one TSV per month: every paper ever graded
    data/items.json          rolling 60-day working set for the README and dedupe
    data/runs.json           one record per run, with the UTC timestamp `at`
    data/screened.tsv        60-day hash ledger used by the daily dedupe
    data/zotero_dois.sha1    sha1[:16] of his Zotero DOIs, for the "in Zotero" mark
    eval/cases.tsv           300 scored cases in three arms (see below)
    archive/                 rendered month pages and their index
    docs/                    the web page GitHub Pages serves (main, /docs), rewritten with
                             archive/ on every run; never edit it by hand

## When runs land

- GitHub delays scheduled runs on this account by hours, so `daily.yml` fires
  hourly and the engine runs once per Helsinki day on whichever trigger comes
  first. `marveloushaotian/marveloushaotian` dispatches a backup twice a day
  using a fine-grained PAT in its `TRAWL_DISPATCH_TOKEN` secret, with
  `as_schedule: true` so the due-or-not rule still applies. Runs currently land
  shortly after midnight Helsinki.
- Before concluding the feed is broken, check that the date in `README.md` and
  the last entry of `data/runs.json` are today or yesterday: GitHub's delays
  look like failures.
- `daily.yml` has a `dry_run` input: a full run, fetch and grading included,
  that commits nothing. Use it to test an engine change against this feed.

## Changing the grading rules

- Edit `config/profile.md` and nothing else. Grades come from that file plus the
  paper; the engine only moves text.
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

## Running it locally

Run the engine from this directory (or set `TRAWL_HOME` to it), with the
engine's `requirements.txt` installed:

- `python ../trawl-engine/src/run.py --render-only` rebuilds `README.md` from
  `data/` and spends nothing. `export ANTHROPIC_API_KEY=...` (the value is in
  Notion under Keys & Tokens → "Anthropic API · trawl") and
  `python ../trawl-engine/src/run.py --window-days 3` does a real run.
- A local run commits nothing. Check `git status` and push deliberately, or
  `git checkout -- .` to throw the run away.
- `python ../trawl-engine/src/zotero.py --refresh` rewrites
  `data/zotero_dois.sha1` from `~/Zotero/zotero.sqlite`; `--overlap` prints how
  much of the library trawl selected, graded low, or never fetched, per work and
  not per DOI, matching by DOI and by title. It needs only the standard library
  and opens the database `immutable=1`, so Zotero can stay open.
- `python ../trawl-engine/src/make_cases.py` rebuilds the evaluation arms.
  Regenerating changes what a score means: do it in its own commit, never with a
  profile change, and re-run `evaluate.yml` afterwards so the reports match the
  new cases.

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
- `trawl-engine` and `trawl-feed-template`, and anything sent to colleagues about
  them, are English only: they are shared with international colleagues. Chinese
  belongs only in this feed.
- Controlled cohort data and participant-level records never enter this
  repository: it is public, and it holds only public metadata and DOI hashes.
