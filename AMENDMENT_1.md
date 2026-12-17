# Amendment 1, 17 December 2026

Made after the development check (100 rows, seed 1, read by the AI assistant; verdicts in results/dev_check.csv) and after the first table (results/v0/) had been produced. PROTOCOL.md is unchanged. The release check had not started.

First rules: 88 of 100 rows correct in outcome, value type, unit, SD and n. The 12 errors were: n (and in one case the SD) taken from the whole-study denominator when the row title gave smaller numbers (5 rows); a value at a time point, or a baseline value, classed as something else (4 rows); a minimum or maximum value taken as the outcome (2 rows); "before" and "after" groups pooled as separate arms (1 row).

Changes after those errors:
1. When a row title lists participant numbers, "(n=...)", and the row has no denominator of its own, the listed numbers are used. A row whose list cannot be matched to the arms is not used.
2. Titles or rows containing minimum, maximum, maximal, peak, lowest, highest or nadir are not used.
3. A measure whose whole time frame is "baseline" or "screening" is classed as baseline. A row naming baseline with only week or day 0 is classed as baseline.
4. A row classed as change is re-classed as a value at a time point when every arm mean is too large to be a change: more than 60 mmHg (blood pressure), 5.5 percentage points (HbA1c) or 200 m (walk distance).
5. Groups whose title starts with "before", "baseline" or "pre-treatment" are not used as arms.

Other changes, for faults seen in the development check that do not count in the five release items:
6. A month is counted as 4 weeks (3 months was falling in the 13 to 26 week band); numbers written as words (one to twelve) are read in time frames.
7. "High blood pressure" counts as hypertension.

Changes found by reading the counts of excluded units, not in the sample:
8. More spellings of mmHg, mg/dL, mmol/L and metres are recognised.
9. "Change in HbA1c (%)" is a change in percentage points, not a percent change; only the words "percent change" make it one.

The rules are final after this amendment. Rows corrected by these changes are not evidence of accuracy: the rules were written to fix them.
