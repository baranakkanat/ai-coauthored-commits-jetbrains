# Checks run before publication

Run on 25 December 2026 with Python 3.13, pandas 3.0.3, numpy 2.4.6,
scipy 1.17.1, statsmodels 0.15.0, lizard 1.24.3 and git 2.43.

## 1. Identifying information

Two separate scans of every file in this repository (code, data, documents,
figures and the file names):

* **Scan used when the pseudonymised data were built.** Whole-word search for
  the 1,162 people in the private name-to-ID table (1,141 commit authors and
  21 people named only as human co-authors), substring search for 1,149 author
  and co-author e-mail addresses, and a search for any e-mail address. Result:
  no hits.
* **Second, separate scan.** Whole-word search for 1,288 names: the 1,162
  above, human co-authors named anywhere in the original repository's files
  and history, and every author and committer name in the four clones the
  data were mined from. Substring search for 1,241 e-mail addresses (the
  clones' authors and committers, and every address in the original
  repository's files and history) and for GitHub logins. Search for any
  e-mail address and for 101,660 full commit hashes of the mined
  repositories. Result: no hits for a person. The scan flags only `GitHub`
  (the committer name of GitHub's web interface) and the login `copilot` (an
  AI account).

Commit hashes were replaced by keyed codes in all data files and in four
documents. Two quoted commit subjects and three quoted source-file paths (nine
places in three documents) were replaced by placeholders. The links in the code point
only to the JetBrains repositories that the scripts clone.

## 2. Numbers in the paper draft

The paper is in preparation and is not included. Every number in Tables II,
III and IV of the current draft, and the RQ4 counts in its text, was compared
with the result files in this repository:

| Source | Table II (20 cells) | Table III (4 tests) | RQ4 (12 numbers) |
|---|---|---|---|
| Published results (`results_overnight/`, `before_after_table.csv`) | 20 match | 4 match | 12 match |
| Rerun from the data in this repository | 16 match | 4 match | 11 match |

Also checked against the published core sample: 4,646 commits, 19 developers
(2, 3 and 14 per repository), 1,204 AI-co-authored (Claude 958, Junie 150,
Codex 95, Cursor 1), reverts 12 of 3,442 and 2 of 1,204, raw follow-up-fix
rates 21.4% and 27.6%; and 2,342 AI-co-authored and 225 agent commits in 29
repositories (`ai_authorship_repos.csv`).

### Differences in the rerun

**Variant (b) of RQ1, the same-file comparison.** The per-file histories
(`fh_<repo>_files.csv`) were not kept from the original run and were
regenerated from the commit lists with the original path rules. ideavim,
intellij-scala and the three sensitivity histories match the original row
counts. kotlin has 387,596 rows instead of 387,561 and intellij-community
686,305 instead of 686,275. Changing git's rename settings did not restore the
original counts; the cause is most likely the git version. The extra kotlin
rows change the primary file of some commits, which only variant (b) uses:

| Outcome, variant (b) | Paper draft | Rerun |
|---|---|---|
| log(lines changed) | 0.37 [0.10, 0.65] | 0.35 [0.06, 0.64] |
| Comment share (pp) | 3.0 [-0.7, 6.7] | 2.9 [-1.0, 6.7] |
| Complexity added per method | 0.14 [-0.07, 0.35] | 0.15 [-0.03, 0.33] |
| Net complexity per 100 lines | -22 [-57, 13] | -19 [-51, 14] |

No verdict changes: the size interval still excludes zero, and the other three
still include it. The paper draft already reports that variant (b) is sensitive to
analysis choices (0.32 to 0.39). The same rerun on the original, real-name
data gives the same values, so the difference does not come from the
pseudonymisation. The intellij-community output of the exploratory analysis
was regenerated and has the same lines as the original.

**RQ4.** The monthly data (`cache_monthly/`) were mined again. Every
repository-metric mean is identical to the published table. One pair
(teamcity-react-demo, bug-fix ratio) has the same value in every month; the
original scipy version returned no p-value for it, and scipy 1.17.1 returns
p = 1. So 331 instead of 330 p-values enter the Benjamini-Hochberg correction,
331 adjusted p-values move slightly, and no test changes significance. The
published `before_after_table.csv` and `figures/` are kept unchanged.

**Pseudonymisation and coded hashes.** Rerunning `analyze_overnight.py` before
and after the hashes were replaced gives byte-identical output.

## 3. Other checks

* `ANALYSIS_PLAN.md` is byte-identical to the original and matches
  `ANALYSIS_PLAN.sha256`.
* The commands in README.md were run on a copy of this repository and all
  finished without errors: `analyze_overnight.py`, `plan_conformance.py`,
  `exploratory.py`, `coef_plot.py`, `before_after.py` and `make_charts.py`.
* No file is larger than 36 MB.
