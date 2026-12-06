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

## 34 saved papers the fetchers never saw

Measured 2026-11-29 against his Zotero: of 367 works published 2020 or later,
235 are in the archive, 98 were graded low, and 34 were never fetched at all.
All of their journals (mBio, Plasmid, AEM, NAR, Annu Rev Microbiol, Nat Commun)
are in `journals_all`, so it is not a journal-list gap. At least three turned
out to have been screened as bioRxiv preprints under a different DOI. The rest
is unexplained; the likely cause is a mismatch between the publication date
Crossref or PubMed reports and the year Zotero holds, which would put the paper
outside the month being screened. Diagnose case by case before changing fetch
windows.

## The same work appearing twice in the archive

15 groups, 30 entries: a preprint and its journal version, in different months,
with different DOIs and titles too different for `norm_title` to match. Correct
for an archive keyed by publication date, wrong if a work should appear once.
Needs a decision, then a cross-month fuzzy-title merge at render time that marks
the journal version as the preprint's successor.

## The Zotero mark is a frozen snapshot

`data/zotero_dois.sha1` was generated from `zotero.sqlite` on 2026-11-22 and has
no refresh path. Anything he has saved since does not get the mark, and the
recall figures above drift. Regenerating needs his laptop, since the library is
local.
