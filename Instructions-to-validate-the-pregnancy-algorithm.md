<!-- The instructions to verify the pregnancy algorithm on a stratified sample of the output are available at this [link](https://docs.google.com/document/d/1lBT_8wwEWTrsQXnoWXEL5fCeuhHupEqc5q7NTf4Ue54/edit#) -->

### Introduction <br>
This document is part of the Statistical Analysis Plan of the ConcePTION pregnancy algorithm
https://docs.google.com/document/d/1HzmoAOi9x9CSRZdg5qCwEHTQqMvJSthZ/edit
Before executing this task, you need to run the pregnancy script, see document Instructions to run the pregnancy script.
### Instructions <br>
Once the pregnancy script is over, you will find in `g_validation` a csv file named `sample_for_pregnancies_anonDATE_TIME.csv `.<br>
Open it in a spreadsheet and save the file in the same folder with name “_sample_from_pregnancies_validated.csv_”, in csv format. <br>
Please use the information of all the records of the same pregnancy to fill out the variables “Judgements that you need to provide”.
The file has the data model displayed below: <br>

* pregnancy_start_date_correct
* pregnancy_start_date_difference
* pregnancy_end_date_correct
* pregnancy_end_date_difference
* type_of pregnancy_end_correct
* records_belong_to_multiple_pregnancies
* comments
<br>
See in the table below the dictionary of such variables

## Pregnancy validation data model

| Variable | Description | Dictionary / Allowed values | Notes |
|---|---|---|---|
| pregnancy_id | Identifier of the pregnancy. All rows belonging to the same pregnancy share the same identifier. | Number | Multiple rows per pregnancy |
| **VARIABLES CREATED BY THE ALGORITHM** ||||
| pregnancy_start_date | Start date of the pregnancy created by the algorithm. Used as anchor; all other dates are differences from this date. | 0 = pregnancy start | Only first record per pregnancy is non-missing |
| pregnancy_end_date | End date of the pregnancy created by the algorithm (difference from pregnancy_start_date). | Numeric | Only first record per pregnancy is non-missing |
| type_of_pregnancy_end | Type of pregnancy outcome created by the algorithm. | LB = live birth<br>SB = still birth<br>SA = spontaneous abortion<br>T = termination<br>ECT = ectopic<br>ONGOING = pregnancy ongoing at extraction<br>UKN = unknown | Only first record per pregnancy is non-missing |
| **JUDGEMENTS TO BE PROVIDED BY REVIEWER** ||||
| pregnancy_start_date_correct | Reviewer validation of pregnancy start date. | Y = correct<br>N = incorrect<br>UKN = cannot assess | Must be completed for first record only |
| pregnancy_start_date_difference | Difference between algorithm and reviewer start date (if incorrect). | 1 = <5 days before<br>2 = 5–30 days before<br>3 = 30–90 days before<br>4 = >90 days before<br>5 = <5 days after<br>6 = 5–30 days after<br>7 = 30–90 days after<br>8 = >90 days after | Must be completed if start date incorrect |
| pregnancy_end_date_correct | Reviewer validation of pregnancy end date. | Y = correct<br>N = incorrect<br>UKN = cannot assess | Must be completed for first record only |
| pregnancy_end_date_difference | Difference between algorithm and reviewer end date (if incorrect). | 1 = <5 days before<br>2 = 5–30 days before<br>3 = 30–90 days before<br>4 = >90 days before<br>5 = <5 days after<br>6 = 5–30 days after<br>7 = 30–90 days after<br>8 = >90 days after | Must be completed if end date incorrect |
| type_of_pregnancy_end_correct | Reviewer validation of pregnancy outcome type. | Y = correct<br>N = incorrect<br>UKN = cannot assess | Must be completed for first record only |
| records_belong_to_multiple_pregnancies | Indicates whether records assigned to this pregnancy belong to multiple pregnancies. | Y = yes<br>N = no<br>UKN = not applicable | Must be completed for first record only |
| comments | Reviewer comments. | Free text | Optional |
| **ORIGIN RECORDS OF EACH PREGNANCY** ||||
| record_date | Date of source record (difference from pregnancy_start_date). | Numeric | Multiple rows per pregnancy |
| origin | Source table of the record. | Text | |
| codvar | Original record code. | Text | Only


Once you have completed the validation, 
1.	Run the script “post_validation_script.R”  that you find in g_validation, this will generate a file named “sample_validated_DAPNAME.R”
2.	If possible, send it to giorgio.limoncella@ars.toscana.it

