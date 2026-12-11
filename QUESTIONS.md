# Open questions

What is unresolved in trawl. One entry per question; close it by deleting the
entry in the same commit that resolves it.

## Pulling a specific topic out of what has already been screened

He wants to ask for a topic on demand ("every Hi-C paper that links MGEs to
hosts") rather than only reading the daily list. Two routes, and the choice is
per topic:

- From the pool. 418k audit rows cover 2020-01 to now, but they hold only
  `stage1 / final / source / date / title / url` — **no abstracts**, so
  re-grading from the pool is title-only and weaker than the original pass. The
  fix is to keyword-filter titles down to a few hundred candidates and re-fetch
  their abstracts, which is cheap.
- A fresh search. The pool was already narrowed to 101 journals, ten bioRxiv
  categories and the configured keyword sets. A topic inside that scope is well
  served by the pool; one outside it (T1D epidemiology in Diabetes Care, say) is
  barely represented and needs its own queries.

Not designed yet. Decide whether this becomes `src/topic.py` with `--from-pool`
and `--fresh-search`, or stays an ad-hoc run.

## The same work appearing twice in the archive

15 groups, 30 entries: a preprint and its journal version, in different months,
with different DOIs and titles too different for `norm_title` to match. Correct
for an archive keyed by publication date, wrong if a work should appear once.
Needs a decision, then a cross-month fuzzy-title merge at render time that marks
the journal version as the preprint's successor.
