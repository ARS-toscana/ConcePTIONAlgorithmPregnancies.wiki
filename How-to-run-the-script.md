 


WP7: Information and data governance, ethics, technology, data catalogue and quality support





Task 7.7: Instructions to run the pregnancy algorithm



Version 2.0










 
Document history
	Version	Date	Edits
Rosa Gini (RG), Giorgio Limoncella (GL), Claudia Bartolini (CB) [ARS]	0.1	4 August 2021	First draft
RG, GL	1.0	9 August 2021	
CB	2.0	29 October 2021	Updated draft










Task: run the pregnancy script
Requestor: Claudia Bartolini and Giorgio Limoncella (ARS Toscana)
Start date: 3 November 2021

This script executes the Statistical Analysis Plan of the ConcePTION pregnancy algorithm
https://docs.google.com/document/d/1mM2laGcuVEvQazdKkbqaJcOIXXENqiPS/edit?rtpof=true
up to the validation task.

 
To execute it, please follow the next steps (a-i):
a)	Download the script and put it in right folder
1)	Make sure you have the instance of data you want the script to run on inside the folder structure as follow:  “ ..\ConcePTIONAlgorithmPregnancies\CDMInstances\”
2)	Download the pregnancy script from the GitHub page 
a.	https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/tree/version_2.0
3)	Unzip the file ConcePTIONAlgorithmPregnancies-version_2.0.zip and put the extracted folder named ConcePTIONAlgorithmPregnancies-version_2.0 inside the folder structure as follow: “ ..\ConcePTIONAlgorithmPregnancies\StudyScript\ ConcePTIONAlgorithmPregnancies-version_2.0\”
4)	Before proceeding further, please make sure that the folder structure is as follows:
                                      
 

b)	Set the specific DAP parameters in 01_parameters_program.R
1)	If the folders are well structured, proceed opening in Rstudio the files to_run.R and 01_parameters_program.R in p_parameters folder.
2)	Go first to the to_run.R, select until row 14 and Run
 
3)	Now switch to 01_parameters_program.R. 
4)	In this step is required your input to assess your DAP specific parameters. You can skip the first sections and go to the section of CDM PARAMETERS SPECIFIC. Select ALL the lines until 129 and press Run.
 

5)	Make sure that the name you add afterwards is EXACTLY THE SAME (key sensitive) as what is displayed on the console 
6)	Go to line 143 and if you want to allow a gap of maximum XX days in your observation period proceed as follow:
•	replace “TO_ADD” with name of your DAP (displayed in the console at previous step)
•	change 121 with number of maximum gap allowed to create different spells in observation period
Otherwise, leave as it is and you will use 1 day as max gap between spells
7)	Go to line 148 and add your DAP replacing “TO_ADD” if your datasource has prescriptions instead of dispensations
8)	Go to line 153 and replace your DAP to “TO_ADD” if your datasource use itemsets stream from MEDICAL_OBSERVATIONS
9)	Go to line 158 and replace your DAP to “TO_ADD” if your datasource HAS birth registry prompts stream 
10)	Go to line 163 and replace your DAP to “TO_ADD” if your datasource use prompts stream from VISIT_OCCURENCE
11)	Go to line 168 and replace your DAP to “TO_ADD” if your datasource HAS NOT procedures codes
12)	Go to line 173 and replace your DAP to “TO_ADD” if you DON’T want to change/update the information inside birth registry records  
Once you have set all the parameters, save the file and please proceed to the next steps.

c)	Set the specific DAP parameters in 03_concept_sets.R
1)	If you HAS procedures codes in PROCEDURES tables and you‘ve added you DAP in row 163 of 01_parameters_program, you can:
•	add your DAP to a conceptset already present (fetal_nuchal_translucency, amniocentesis, Chorionic_Villus_Sampling, others), replacing you DAP name to “TO_ADD”, your coding system to “TO_ADD_coding_system”;
•	If you want to add a NEW conceptset with procedure code, please add:
i.	the name in the list at row 261, 
ii.	its coding system at row 262, 
iii.	and copy a row as 288, replacing the name and coding system of concept sets.
 
Once you have set all the parameters, save the file and please proceed to the next steps.

d)	Set the specific DAP parameters in 04_prompts.R (meaning_of_survey, meaning_of_visit)
1)	If you have prompts from birth registry records and you‘ve added you DAP in row 158 of 01_parameters_program, replace you DAP name to “TO_ADD” and add yours meaning_of_survey for 
•	livebirth_or_stillbirth,
•	ongoing_pregnancy,
•	spontaneous_abortion, 
•	induced_termination and 
•	others

into the list() command, to select correctly your birth registry records in SURVEY_ID tables
 

2)	If you have prompts from VISIT_OCCURRENCE tables and you‘ve added you DAP in row 163 of 01_parameters_program, replace you DAP name to “TO_ADD” and add yours meaning_of_visit into the list() command at row 34
 
Once you have set all the parameters, save the file and please proceed to the next steps.

e)	Set the specific DAP parameters in 05_subpopulations_restricting_meanings.R 
f)	Set the specific DAP parameters in 06_algorithms.R 
g)	Set the specific DAP parameters in 07_itemsets.R ("DATESTARTPREGNANCY", "GESTAGE_FROM_DAPS_CRITERIA_DAYS", "GESTAGE_FROM_DAPS_CRITERIA_WEEKS",  "GESTAGE_FROM_USOUNDS_DAYS", "GESTAGE_FROM_USOUNDS_WEEKS", "GESTAGE_FROM_LMP_WEEKS", "GESTAGE_FROM_LMP_DAYS", "DATEENDPREGNANCY", "END_LIVEBIRTH", "END_STILLBIRTH", "END_TERMINATION", "END_ABORTION", "TYPE" and "LastMestrualPeriod", "GestationalAge")
1)	If you have birth registry, you want to retrieve information from SURVEY_OBSERVATIONS tables and you‘ve added you DAP in row 158 of 01_parameters_program, to have to add the couple (TABLE, COLUMN) for each itemset 
2)	Replace your DAP name to “TO_ADD”  and add into list(list(TABLE, COLUMN)) yours couple of table of SURVEY_OBSERVATIONS and column in which information is contained
3)	IMPORTANT: If you need to add two couple, you have to add two lists (i.e. row 84)
4)	Repeat this for all the itemsets. EVEN IF YOU HAVEN’T A COUPLE FOR ALL ITEMSETS, IT’S REQUIRED YOU ADD AN EMPTY LIST (i.e. row 68) 

5)	If you have itemsets from MEDICAL_OBSERVATIONS and you‘ve added you DAP in row 153 of 01_parameters_program, to have to add the couple (TABLE, COLUMN) for each itemsets from MEDICAL_OBSERVATIONS (same rules ad above)
6)	Replace your DAP name to “TO_ADD”  and add into list(list(TABLE, COLUMN)) yours couple of table of MEDICAL_OBSERVATIONS and column in which information is contained (i.e. row 153)
7)	IMPORTANT: If you need to add two couple, you have to add two lists (as above)
8)	Repeat this for all the itemsets. EVEN IF YOU HAVEN’T A COUPLE FOR ALL ITEMSETS, IT’S REQUIRED YOU ADD AN EMPTY LIST (as above)  

9)	If you want to add a NEW itemsets, please add:
•	the name in the list at row 143, 
•	copy a row as 153, replacing the name of the itemsets and the name of your DAP
•	add list of codes as above in list() command

Once you have set all the parameters, save the file and please proceed to the next steps.

h)	Once you’ve saved all the parameters files changed, please go back to to_run.R and run all the pregnancy script (Select all + Run)
i)	If there are any errors, please screenshot from the first error displayed and send it to us (claudia.bartolini@ars.toscana.it and giorgio.limoncella@ars.toscana.it 

Once the execution is complete, please read carefully the document “Instructions for validation”

