# Amendment 3, 17 December 2026

Made after a third development check (100 rows, seed 5, read by the AI assistant) of the rules as amended by Amendment 2. PROTOCOL.md, AMENDMENT_1.md and AMENDMENT_2.md are unchanged. The release check by the owner had not started: no row of the seed-4 release sheet had been answered.

## Third development check
The sample was drawn from trial values in a listed population, leaving out every trial and outcome pair in the seed-1, seed-2, seed-3 and seed-4 samples or recorded as read while earlier changes were tried. Rows read while Amendment 1 was tried were not logged and cannot be fully reconstructed. Each row was read against the saved record, and the verdicts were saved (results/dev_check3.csv) before any rule was changed.

Under the Amendment 2 rules 95 of 100 rows were correct in outcome, value type, unit, SD and n. Among the 5 wrong rows the outcome was wrong in 2, the number of participants in 2 and the SD in 2; a row could have more than one fault. The owner asked for this third round of testing and fixing. The reader is an AI and is not independent: the same kind of assistant worked on the rules, and this figure should not be read as the accuracy a person would find.

Not part of the release rule: the follow-up band was wrong or uninformative in 2 rows and the list of populations was wrong for the row in 4.

## Rule changes for faults in the release items
1. A title or row that names a goal (for example a personal HbA1c goal) is not used.
2. Small dense LDL (sdLDL) is not read as LDL cholesterol, in the title or the row. A row naming phospholipid or free cholesterol, and not the outcome, is not used.
3. A list of participant numbers without brackets ("n=14, 30, 32") is read like a bracketed one. A list that does not match the arms, or contains a thousands separator, makes the row unusable.
4. A column headed entire, or all groups, arms, treated or enrolled, is not counted as an arm. A column headed all, combined or pooled is not counted when its number of participants is the sum of at least two other columns.
5. A baseline value from a least-squares (model) estimate is not used. A value or baseline row from standard errors in which every arm repeats the same mean and standard error is not used.
6. When a measure title lists several measures and a row title names something else, and not the outcome, the row is not used. This was found while the other changes were compared with the earlier output, not in the sample.

## Changes for faults outside the release items
7. A row of an early or premature withdrawal or termination visit is not used.
8. "Non-diabetic" and diabetes risk are not counted as diabetes.
9. A time frame given only in minutes or hours after an event, or as the 10th minute and the like, is classed as up to 12 weeks.

## Not changed
Percentiles, cells, plausible ranges, the sampling rule for a trial and the release rule are unchanged. A trial can still be listed under a population that only some of its participants had.

## Holdout measurement
After this amendment was hashed, 100 further rows (seed 6), leaving out all of the above and the seed-5 sample, are read once against the saved records by the AI assistant. No rule is changed after that reading. The result is reported in the manuscript as an AI-read estimate.

## Release check
The release rule is unchanged: at least 95 of 100 rows correct in outcome, value type, unit, SD and n.

The release sample is now drawn with seed 7, not seed 4 (the protocol named seed 2), from the rows under these rules, leaving out every trial and outcome pair read before. The seed-4 sheet was never answered and is kept in results/v2/.

The rules are final after this amendment. Rows corrected by these changes are not evidence of accuracy: the rules were written to fix them.
