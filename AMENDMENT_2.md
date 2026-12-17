# Amendment 2, 17 December 2026

Made after a second development check (100 rows, seed 3, read by the AI assistant) of the rules as amended by Amendment 1. PROTOCOL.md and AMENDMENT_1.md are unchanged. The release check by the owner had not started: no row of the earlier release sheet had been answered.

## Second development check
The sample was drawn from trial values in a listed population, leaving out every trial and outcome pair in the seed-1 sample and in the seed-2 release sample. Each row was read against the saved record.

Under the Amendment 1 rules 87 of 100 rows were correct in outcome, value type, unit, SD and n. Among the 13 wrong rows the number of participants was wrong in 6, the value type in 5, the outcome in 3 and the SD in 2; a row could have more than one fault. This estimate was made before any change below. The reader is not independent: the same kind of assistant worked on the rules.

Applying the added check below to the seed-1 sample afterwards showed that 4 rows accepted as correct there were crossover trials with the participants counted twice. The first figure of 88 of 100 was therefore too high (at most 84). The saved seed-1 verdicts are not edited.

Not part of the release rule: the follow-up band was wrong or uninformative in 4 rows, the blood pressure setting in 1, and the list of populations was incomplete in 3.

## Added check: more participants than the trial had
A row is not used when the participants summed over its arms exceed, by more than one tenth, the number in the trial's baseline table (the total column, else the sum of its columns). The margin allows for analysis sets that are a little larger than the baseline table; it was set after seeing counts and a few removed rows. This removes crossover and other within-participant comparisons counted as separate arms, factorial designs summed over overlapping groups, and combined columns counted as arms. It does not find an overlap when the sum stays within that margin, and it is not applied when the baseline table gives no participant number.

## Other rule changes
1. A value at a time point, or a baseline value, must have every arm mean in a range that a level can take: systolic pressure 60 to 260 mmHg, diastolic 35 to 160 mmHg, LDL cholesterol 30 to 400 mg/dL, HbA1c 3.5 to 16 percentage points, walk distance 100 to 900 m. A value that fails this is classed as change from baseline when the measure title, time frame or description speaks of a change, variation, difference, reduction, decrease or increase, and the means are not too large for a change; otherwise the row is not used.
2. A row whose own title names another measure (another lipid, glucose, body weight, body mass index, waist, heart or pulse rate, kidney function, breathlessness score) and not the outcome is not used.
3. Very-low-density lipoprotein is not read as LDL cholesterol.
4. A list of participant numbers written as "(n=..; n=..)" is read. A list starting "(n=" that still cannot be read makes the row unusable.
5. A column headed total, overall or all participants is not counted as an arm when the measure has other columns. Such columns had been counted on top of the arms (found while the added check was tried).

## Changes to fields that the release rule does not test
6. A time point in the measure title ("at week 24") is used before the time frame. A time frame given only in hours after dosing is converted to weeks.
7. When a blood pressure title gives no setting and the description speaks of ambulatory monitoring, without office, clinic, seated, sitting, home or central readings, the setting is ambulatory.
8. "CKD" and diabetic kidney disease count as chronic kidney disease.

## Release check
The release rule is unchanged: at least 95 of 100 rows correct in outcome, value type, unit, SD and n.

Two departures from the protocol:
- The release sample is drawn with seed 4, not seed 2, from the rows under the rules as they now stand. It leaves out every trial and outcome pair that was in the seed-1, seed-2 or seed-3 samples or was read while the changes above were tried.
- The sheet has added columns for follow-up band, blood pressure setting and population. These are secondary. They are reported separately and do not enter the release rule.

The rules are final after this amendment. Rows corrected by these changes are not evidence of accuracy: the rules were written to fix them. The accuracy of the rules as they now stand is unknown until the release check.
