# US case law: the United States Court of Appeals for the District of Columbia Circuit

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is the case law of the United States Court of Appeals for the District of Columbia Circuit, United States, which global-law reads at `united-states/federal/cadc/caselaw/`.

Every published opinion of the United States Court of Appeals for the District of Columbia Circuit in the Caselaw Access Project, as a git history: one file per decision, one commit
per decision, dated the day it was decided. 25,267 decisions from 1919-05-05 to the end of the source.

## Questions as git commands

| Question | Command |
|---|---|
| A decision by its citation | `grep -P '^410 U.S. 113\t' decision-index.tsv` then `cat <path>` |
| Decisions given in a window | `git log --format='%(trailers:key=In-force,valueonly,separator=) %an' \| awk '$1 >= "1973-01-01" && $1 <= "1973-01-31"'`: read the `In-force:` trailer, not the commit date (see Corrections), or use the global-law tools |
| Decisions citing 11 U.S.C. § 1182 | `cat judgments/united-states/federal/usc/title-11/1182.jsonl` |
| The section as the court applied it | each overlay row's `law_commit` is the section's own version in the US Code record on the day decided (or `law_record_from` when the decision is older than the record) |
| Who wrote a line? | `git blame decisions/...`: each line is credited to the decision (court and citation) |

## Dates and authors
The commit date is the day the decision was given, at noon US Eastern (`In-force:` and `Decided:`). Git cannot hold dates
before 1970, so earlier decisions are committed on 1970-01-01, a second apart, and `In-force:` holds the real day. The
author is the court and the official citation, at an address that cannot exist. These are court rulings, not laws: every
commit is `Kind: court`.

## Source
The Caselaw Access Project's bulk data (Harvard Law School Library), dedicated to the public domain under CC0; court
opinions are not copyrightable (17 U.S.C. § 105; Georgia v. Public.Resource.Org, 2020). Each file keeps its source URL.
Text is CAP's OCR, unchanged.

## What it does not show
Opinions after the end of CAP's coverage (added from CourtListener where noted), unpublished decisions not in the
reporters, and statute citations to US Code titles the record does not hold.

## Added from the CAP bulk data (2026-11-08)
2,433 decisions this repo did not hold, from the Caselaw Access Project's bulk files (F.2d, U.S. App. D.C., F.3d, F. App'x, F. Supp. 3d, F., F. Supp. 2d, F. Supp., Hay. & Haz., F.R.D., B.R., App. D.C. and 7 more): every decision of
its courts in CAP that was not here by its CAP id, nor as the same case (day and name) read from another reporter. Each
was appended as its own commit, dated the day decided, after the decisions already here (the history is append-only, so
they are not in date order; the tools read each decision's own date). Their head matter, the publisher's text, is left
out. Now 31,609 decisions.

## Corrections (2026-11-09)
An independent check of the CAP case-law repos found data defects; they are fixed here by new commits on top of the
history (nothing is rewritten). Now 31,624 decisions.

- 15 decisions added, each as its own commit dated the day decided, in date order: decisions with text the first build missed (volumes whose extract was lost, decisions merged with a different decision of the same day, docket and name, decisions CAP files under no court name or under another place's jurisdiction).
- 3 files had no text: CAP holds no opinion text for them, only head matter. Each now gives the head matter under `## CAP head matter` (`text_source` in the front matter), in a `Kind: correction` commit on the same file (`Corrected:`, `Corrects:` the commit that added it).
- decision-index.tsv: 23,020 rows added (the citations and CAP ids of decisions held here under another reporter, and of the new decisions), 15 rows that gave a citation to a different decision removed.
- `decision-relations.tsv` lists 897 files as `same-decision-as` another file here: decisions the CAP append added although the same decision (same day, docket or name, and text) was already here. Both files are kept; the tools read the relation.
- `decision-dates.tsv` lists the 5 decisions whose CAP date gives only the month or the year (precision `month` or `year`); they are committed on the first day of it, and In-force says that day.

Dates in the commit history: git cannot hold dates before 1970, so a decision before 1970 is committed from 1970-01-01 noon UTC-5, a second apart.
Here 10,512 decisions are before 1970, so 303 of their commits are dated 1970-01-02 or later, 303 of them in or after April 1970 (an append continued an earlier count). The commit date is not the day decided: `git log --since/--until` over 1970 mixes them with the decisions of 1970. Read the `In-force:` trailer (as the window recipe above now does) or use the global-law tools.

Head matter differs by when a decision came in: this repo's first build, from the Caselaw Access Project, includes each decision's head matter (syllabus, headnotes, counsel) in its file; the decisions appended later from the CAP bulk data leave it out (the publisher's text, not the court's), except where CAP has no opinion text, where the file gives the head matter under `## CAP head matter`. A text search over head-matter words therefore finds them only in the first build's decisions.

## DC Circuit decisions from the District of Columbia repo (2026-11-09)
CAP files 326 DC Circuit decisions of 2017-2019 (F.3d) under the name "Court of Appeals of the District of Columbia", so the first build put them in united-states-district-of-columbia-caselaw (the local courts). 316 of them were already here (the same day, citation or docket, and text). The other 10 are added here, each as its own `Kind: court` commit dated the day decided, with the court as `United States Court of Appeals for the District of Columbia Circuit` and `cap_court` keeping CAP's name. decision-index.tsv gives the CAP ids and citations of the decisions already here to the files that hold them. One of the added decisions was here only as a CourtListener file whose text is unreadable (a font-encoded PDF layer); that file is listed in decision-relations.tsv as `same-decision-as` the CAP copy. The District of Columbia repo removes all of them and lists each as `moved-to cadc/<path>` in its decision-relations.tsv. Now 31,634 decisions.

## Parallel-reporter copies (2026-11-09)
49 files here are the same decision as another file here, and are now listed in `decision-relations.tsv` as `same-decision-as` the file kept: one decision printed in two reporters (an official and a regional reporter, such as 604 Pa. 242 and 985 A.2d 955), each a CAP case with its own CAP id (35), or two CAP records of one case under one citation (14). Both files are kept; the kept file is the one other rows already keep, else the official reporter's, else the earlier added; decision-index.tsv now gives the other file's citations, docket and CAP id to the kept file. A pair is matched by the same day decided, a citation, docket or name in common, and the same opinion text (head matter left out): similarity of at least 0.8 over the first 4,000 characters, or one text inside the other; orders shorter than 300 characters only with the same docket on both, and never where both give dockets with no number in common.
