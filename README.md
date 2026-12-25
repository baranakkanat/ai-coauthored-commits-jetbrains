# AI-co-authored commits in JetBrains repositories

Replication materials for the paper *AI-Co-Authored Commits in JetBrains
Open-Source Repositories: A Within-Developer Comparison* (Baran Akkanat,
University of Groningen). The paper is in preparation and is not included
here yet. The numbers below are those of the current draft.

The study uses commit trailers such as `Co-authored-by: Claude ...` to find
commits that declare AI assistance, in a random sample of 199 public
repositories of the JetBrains and JetBrains-Research GitHub organisations.

## Questions

* **RQ1** How do a developer's AI-co-authored commits differ from their own
  unlabelled commits in size, comments and complexity?
* **RQ2** Do AI-co-authored commits attract more follow-up fixes or reverts?
* **RQ3** Does a developer's unlabelled work change after they start labelling
  assistant use?
* **RQ4** How do these results compare with a date-based before/after design?

RQ1 to RQ3 use a within-developer comparison: 4,646 production commits by 19
developers in kotlin, intellij-scala and ideavim, 1,204 of them AI-co-authored,
with developer and repository-month fixed effects. RQ4 compares monthly
metrics before (2019 to mid 2021) and after (2023 to 2025) the release of LLM
coding assistants in all 199 repositories.

## Main results

* **Commit size.** AI-co-authored commits are about 1.66 times larger than the
  same developer's unlabelled commits (log size +0.51, 95% CI 0.25 to 0.76).
  This holds in all four robustness variants of the analysis plan.
* **Follow-up fixes and reverts: inconclusive.** The estimate for follow-up
  fixes within 30 days is +0.9 percentage points (95% CI -7.4 to 9.2). The
  interval is wide and the fix measure is a noisy proxy. Reverts are rare
  (14 of 4,646 commits). These results do not show a difference, and they do
  not show that there is none.
* **Comments and complexity.** Comment share and complexity differ in the base
  model, but the differences are not distinguishable from zero when only
  commits to the same file are compared.
* **After adoption.** A developer's unlabelled commits become smaller than the
  common trend predicts (log size -0.175, Benjamini-Hochberg-adjusted
  p = 0.025). This test was
  designed to detect spillover; the reading that developers give larger tasks
  to the assistant was formed after the result.
* **Date-based design.** No consistent degradation: on three maintainability
  proxies, 12 of 190 active repositories (6.3%) changed towards degradation
  and 9 (4.7%) towards improvement after correction for multiple testing. The
  first AI-co-authored commit in the sample is from July 2025, so most of the
  "post-LLM" window comes before any visible AI label.

These are associations, not causal effects: developers choose which work to
give to an assistant, and unlabelled commits can also involve AI.

## Analysis plan

The confirmatory tests (follow-up fixes, reverts and two spillover tests) and
the robustness rule for RQ1 are defined in `within_developer/ANALYSIS_PLAN.md`.
The plan was written and hashed (SHA-256, in `ANALYSIS_PLAN.sha256`) before the
confirmatory tests were run. Differences between the plan and the analysis
script were recorded before the analysis ran; they are listed in
`within_developer/REPORT.md`.

The plan was committed to the study's original git repository. That repository
is kept private because its files and history contain real developer names,
and this repository starts without its history. The order of events can
therefore not be checked from this repository alone. The original commit
timestamps are available on request; note that git timestamps are set by the
author's machine. The plan was not lodged with a registry, so it is an
analysis plan, not a formal pre-registration. The RQ1 differences were first
seen in an exploratory run, so RQ1 reports robustness checks, not
confirmatory tests.

## Privacy

All data come from public git history. Because the study compares individual
developers, the data in this repository are pseudonymised:

* Every person's name (commit authors and human co-authors) is replaced by a
  stable ID such as `dev_0001`. The same person has the same ID in every file.
  The IDs are ordered by a keyed hash, so they cannot be computed from a
  guessed name. The key and the name-to-ID table are not in this repository.
* AI and automation accounts keep their names, for example `claude[bot]`,
  `jetbrains-junie[bot]` and `TeamCity`.
* Commit hashes are replaced by keyed codes such as `c_699c801c317a807b`. The
  same commit has the same code in every file, so all analyses run unchanged.
* Commit messages are not included. Subject lines are replaced by the commit
  type that the analysis derives from them (`fix`, `test`, `refactor`, `docs`,
  `build`, `feature: add`, `revert`, `other`). E-mail addresses and co-author
  lines are removed.
* File paths in the data are replaced by a stable hash that keeps the file
  extension. The analysis only compares paths for equality.
* In the documents, the few quoted commit subjects and source-file paths are
  replaced by placeholders such as `<commit subject removed>`.

Pseudonyms reduce exposure, but they do not make the data anonymous. Every row
describes a commit in a public repository, and its date, repository and size
are enough to find it again in the public history. Please do not try to
re-identify developers, and report results only in aggregate.

## Layout

| Path | Content |
|---|---|
| `within_developer/` | RQ1 to RQ3: mining and analysis scripts, pseudonymised data, `ANALYSIS_PLAN.md`, `REPORT.md` |
| `within_developer/results_overnight/` | the confirmatory and robustness results reported in the paper draft |
| `within_developer/results_sensitivity/` | rerun with the mining defects fixed |
| `within_developer/results_exploratory/` | intellij-community extension and signal rescan |
| `within_developer/results_2025-06/` | an earlier, exploratory run on a shorter window |
| `within_developer/verification/` | separate implementation of three checks |
| `within_developer/mining_as_run/` | the mining code exactly as it produced `results_overnight/` |
| `cache_monthly/`, `before_after.py`, `before_after_table.csv`, `figures/` | RQ4: monthly data per repository, analysis, published table and figures |
| `ai_authorship_*.csv`, `ai_authorship.png`, `llm_signal*.csv` | AI-co-authored and agent commits per repository |
| `CHECKS.md` | the checks run before publication |
| `MANIFEST.txt` | SHA-256 of every file |
| `LICENSE`, `LICENSE-CC-BY-4.0.txt` | licences, see below |

## Rerunning the analyses

Python 3.12 or later:

```bash
python3 -m pip install -r requirements.txt
```

RQ1 to RQ3, from the included data:

```bash
cd within_developer
python3 analyze_overnight.py ideavim intellij-scala kotlin   # writes overnight_*.csv
python3 plan_conformance.py                                  # plan-exact H2 and H4 check
(cd results_overnight && python3 ../exploratory.py)          # exploratory analyses
python3 coef_plot.py                                         # figure
```

RQ4, from the included monthly data:

```bash
mv before_after_table.csv before_after_table.published.csv   # keep the published table
python3 before_after.py                                       # writes before_after_table.csv
python3 make_charts.py                                        # writes figures/
```

A rerun reproduces the paper draft with two small exceptions, explained in
`CHECKS.md`:

* The confirmatory tests (Table III) and the RQ1 base model and variants (a),
  (c) and (d) are reproduced to floating-point precision. Variant (b), the same-file comparison,
  gives slightly different estimates (for example log size 0.35 instead of
  0.37), because the file-level history of kotlin had to be regenerated and
  differs from the original by 35 of about 387,600 rows. No verdict changes.
  The published results are in `results_overnight/`.
* For RQ4, one repository-metric pair whose monthly values are all equal now
  gets p = 1 instead of no p-value, so 331 instead of 330 tests are corrected
  together. Every mean is the same, the adjusted p-values move slightly, and
  no test changes significance.

The verification scripts and the mining scripts read the public repositories
with git and expect real commit hashes, so they cannot be rerun against the
coded data.

## Mining from scratch

The mining scripts clone the public repositories, so their output contains the
real names and commit hashes of the public git history.

* RQ1 to RQ3: `within_developer/run_mining.sh` (kotlin, intellij-scala and
  ideavim since 2025-01-01). The current `file_history.py` and
  `mine_commits.py` contain later fixes; the versions that produced
  `results_overnight/` are in `within_developer/mining_as_run/`.
* RQ4: `python3 mine_fast.py` (about an hour), then `python3 before_after.py`.
* AI-authorship counts: `python3 ai_authorship_counts.py`, then
  `python3 ai_authorship_chart.py`.

## Licence

Copyright (c) 2026 Baran Akkanat.

* **Code** (`*.py` and `*.sh` files): MIT licence, see `LICENSE`.
* **Data, report and figures** (all other files, including the `*.csv`,
  `*.json`, `*.txt`, `*.md` and `*.png` files): Creative Commons Attribution
  4.0 International (CC BY 4.0), see `LICENSE-CC-BY-4.0.txt`. You may share
  and adapt them if you give credit, for example by citing this repository.

The data are derived from public JetBrains repositories. The licences above
cover the material created for this study; the mined repositories keep their
own licences.

## Citation

See `CITATION.cff`.
