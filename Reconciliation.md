## IN PROGRESS

Reconciliation (Step 5 of the PA) transforms pregnancy records from the same woman into one or more pregnancy episodes. It takes in input records (already labeled), each with its start date, end date, type of end, colour, and position in the hierarchy (`order_quality`). It returns, for each episode, its start, end, and type of end. It also tracks the decisions made in this step (`algorithm_for_reconciliation`).

## How does it work?

Within each person the records are sorted first per `order_quality` (different hierarchy rules may be required based on the Data Source) and then in reverse order of record date, from the most recent to the most ancient. Then, to reconcile pregnancies, the first record will be compared with all the subsequent records, one at a time: if the time period of the next record is plausible with the time period of pregnancy defined by the first record, the reconciliation takes place, otherwise, the record is declared not belonging to the pregnancy group and is moved to a second pregnancy group.

Once all records have been either reconciled or moved to the pregnancy group two, the procedure starts again on the second group, and so on iteratively until all records have been reconciled.

## Parameters

The reconciliation rules use a small set of parameters. Some can be tailored to each data source (set in `p_parameters_pregnancy/04_algorithms_pregnancy.R`); others are fixed in the script 
`step_05_02_T2.2_reconciliation.R`. 
In general, the code uses the parameters described below: 
- `maxgap`: its default value is 28 days; it's the tolerance with which a record outside the range of a pregnancy is still attributed to that pregnancy
- `gapallowed`: its default value is 56 days; It's the maximum time distance between records of the same pregnancy which don't have information about start or end dates. 
  For HSD's data source it's equal to 180 days. 
- `maxgap_specific_meanings`: It substitutes `maxgap` in records whose `meaning` is in a data-source-specific list. For UOSL's data source, it's 168 days. 
- `this_datasource_does_not_modify_PROMPT`: In the reconciliation phase, when the first record is Green and the next record is Blue and their start dates differ, the start date of the first is normally replaced by the start date of the Blue record. In the data sources of this list, it is not replaced: the first record keeps its start date and receives the label `GB:StartNotUpdated_`. The end date is never changed in this case.
- `threshold`: its default value is 7 days. In the reconciliation phase, when the dates of R1 and R2 differ no more than `threshold` days, the difference is labelled as 'slightly discordant', otherwise it's labelled as 'discordant'. It doesn't affect the splitting rules. 

## Splitting Rules

At the beginning of the procedure, all records from the same woman are in the same group, but, as mentioned before, they do not necessarily refer to the same pregnancy. The 14 rules decide, for each comparison between the first record in the hierarchy (R1) and a next record (R2), whether R2 belongs to the pregnancy defined by R1. These rules are applied in the script `step_05_02_T2.2_reconciliation.R`. 
Each rule applies to a specific combination of colours (colour of R1 $\rightarrow$ colour of R2) and type of end.
Moreover, the order in which the rules appear in the script doesn't matter, as a single rule is enough: if at least one condition is met, the next record is moved to the second pregnancy group. 
### Rule 1 - Record dates too far apart
Records concerned: All

R2 is moved to `new_group` if the record dates of the two records differ by more than 280 days

### Rule 2 - Non-overlapping intervals
Records concerned: All

R2 is moved to `new_group` if the start of R1 is after the end of R2, or the end of R1 is before the start of R2.

### Rule 3 - Green $\rightarrow$ Yellow
Records concerned: R1 Green, R2 Yellow, and R2 end type is Livebirth (LB) 

R2 is moved to `new_group` if its end date is more than 168 days after the end of R1

### Rule 4 - Green $\rightarrow$ Yellow
Records concerned: R1 Green, R2 Yellow, and R2 end type is Stillbirth (SB)

R2 is moved to `new_group` if its end date is more than 168 days after the end of R1

### Rule 5 - Green $\rightarrow$ Yellow
Records concerned: R1 Green, R2 Yellow, and R2 end type is Termination (T), Ectopic Pregnancy (ECT), Unfavorable (UNF) or Spontaneous Abortion (SA)

R2 is moved to `new_group` if its end date is more than 56 days after the end of R1

### Rule 6 - Green $\rightarrow$ Blue
Records concerned: R1 Green, R2 blue

R2 is moved to `new_group` if its record date is earlier than the start of R1 - `maxgap`

### Rule 7 - Green $\rightarrow$ Red
Records concerned: R1 Green, R2 red

R2 is moved to `new_group` if its record date is after the end date of R1 + `maxgap` **OR** if it is earlier than the start of R1 - `maxgap`

### Rule 8 - Yellow $\rightarrow$ Yellow
Records concerned: R1 and R2 Yellow, R2 end type is LB

R2 is moved to `new_group` if its end date is more than 168 days after the end of R1

### Rule 9 - Yellow $\rightarrow$ Yellow
Records concerned: R1 and R2 Yellow, R2 end type SB

R2 is moved to `new_group` if its end date is more than 168 days after the end of R1

### Rule 10 - Yellow $\rightarrow$ Yellow
Records concerned: R1 and R2 Yellow, R2 end type T, ECT, UNF or SA

R2 is moved to `new_group` if its end date is more than 56 days after the end of R1

### Rule 11 - Yellow $\rightarrow$ Blue
Records concerned: R1 Yellow, R2 blue, depends on R1 end type

- **11a:**
  Records concerned: R1 end type either LB or SB

  R2 is moved to `new_group` if its start date is more than 310 days before the end of R1
- **11b:**
  Records concerned: R1 end type T, ECT, UNF or SA

  R2 is moved to `new_group` if its start date is more than 154 days before the end of R1 **AND** its record date is later than the end of R1 - `gapallowed`

### Rule 12 - Yellow $\rightarrow$ Red
Records concerned: R1 Yellow, R2 Red

R2 is moved to `new_group` if its record date is later than the end date of R1 + `maxgap` **OR**, when R1 end type is T, ECT, UNF or SA, if it is earlier than R1 end date - 154 days

### Rule 13 - Blue $\rightarrow$ Blue
Records concerned: R1 and R2 Blue

R2 is moved to `new_group` if its record date is earlier than the start date of R1 - `maxgap` **OR** if R1 record date + `gapallowed` is earlier than the start of R2

### Rule 14 - Blue or Red involved with a Blue or Red

- **14a - Blue $\rightarrow$ Red**
  Records concerned: R1 Blue, R2 Red

  R2 is moved to `new_group` if its record date is earlier than the start of R1 - `maxgap` **OR** later than R1 record date + `gapallowed`
- **14b - Red $\rightarrow$ Blue**
  Records concerned: R1 Red, R2 Blue

  R2 is moved to `new_group` if its record date is earlier than the start of R1 - `maxgap` **OR** later than R1 record date + `gapallowed`
- **14c - Red $\rightarrow$ Red**
  Records concerned: R1 and R2 Red

  R2 is moved to `new_group` if the record dates differ by more than `gapallowed`

*Note:* for rules 6, 7, 12, 13 and 14, `maxgap_specific_meanings` replaces `maxgap`, on conditions concerning the end date, if the `meaning` of R2 is in the data-source-specific list. 

## Reconciliation phase
If R2 is not moved to `new_group`, it remains in the pregnancy of R1. The record of R1 is not replaced by R2, but the algorithm decides what R1 takes from R2. Most of the time R1 keeps its dates and end type, and only a label is added to `algorithm_for_reconciliation`. In a few cases, R1 takes from R2 its start date (when R2 has an observed start) or the type of end LB. R1's colour never changes, even when its start date is updated. 

All records inside R1's pregnancy are compared one at a time. When R1 gets updated, the new values are used in the next comparisons. 

When two dates are compared, the differences are classified in three types:
- 'concordant': the dates are the same. The comparison with R2 stops;
- 'slightly discordant': they differ by 1 to `threshold` days;
- 'discordant': they differ by more than `threshold` days.

## Reconciliation Rules

Operations common to all pairs:
- If R2 has the flag `PROMPT`, `ITEMSETS`, `EUROCAT`, or `CONCEPTSETS` equal to "yes", R1 also receives it.
- The description of R2 is added to R1's.
- If R1 and R2 have different known types of end (other than UNK), the label `TypeDiff:XY_` is added ,where X and Y are the initials of colours of R1 and R2. The type of R1 doesn't change (only exception being Green -> Green).

### Green $\rightarrow$ Green
Records concerned: R1 and R2 Green

If R2 is LB and R1 is not, R1's type of end becomes LB. The dates don't change. The labels describe the differences:
- `GG:concordant`: if start and end are the same;
- otherwise one label for start (`GG:SlightlyDiscordantStart_` or `GG:DiscordantStart_`) and one for the end (`GG:SlightlyDiscordantEnd_` or `GG:DiscordantEnd_`)

Note: in the sources 'VID' and 'RDRU_FUSABIO', the labels are preceded by the origin of the two records.

### Green $\rightarrow$ Yellow and Yellow $\rightarrow$ Yellow

