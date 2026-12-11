## IN PROGRESS

Reconciliation (Step 5 of the PA) transforms pregnancy records from the same woman into one or more pregnancy episodes. It takes in input records (already labeled), each with its start date, end date, type of end, colour, and position in the hierarchy (‘order_quality’). It returns, for each episode, its start, end, and type of end. It also tracks the decisions made in this step (‘algorithm_for_reconciliation’).

How it works:

Within each person the records are sorted first per 'order_quality' (different hierarchy rules may be required based on the Data Source) and then in reverse order of record date, from the most recent to the most ancient. Then, to reconcile pregnancies, the first record will be compared with all the subsequent records, one at a time: if the time period of the next record is plausible with the time period of pregnancy defined by the first record, the reconciliation takes place, otherwise, the record is declared not belonging to the pregnancy group and is moved to a second pregnancy group.

Once all records have been either reconciled or moved to the pregnancy group two, the procedure starts again on the second group, and so on iteratively until all records have been reconciled. 

# Continue... 
