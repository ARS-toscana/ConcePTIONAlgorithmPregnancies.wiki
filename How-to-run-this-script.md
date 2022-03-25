<br>**Task**: run the pregnancy script
<br>**Requestor**: Claudia Bartolini and Giorgio Limoncella (ARS Toscana)
<br>Start date: 3 November 2021

This script executes the Statistical Analysis Plan of the ConcePTION pregnancy algorithm (available at this [link](https://docs.google.com/document/d/1mM2laGcuVEvQazdKkbqaJcOIXXENqiPS/edit?rtpof=true)) up to the validation task.
<br>
 

To execute it, please follow the next steps (a-f):

<br>
&nbsp;a)	Download the pregnancy script from the GitHub page 

<br><br>

&nbsp;b)	Unzip the file ConcePTIONAlgorithmPregnancies-version_2.0.zip of your hosting computer (the computer where your CDM instance is hosted)

<br><br>


&nbsp;c)	Take note of the name of your data source, EXACTLY (case sensitive) as what is stored in the field ‘data_source_name’ of your table CDM_SOURCE.csv; in the next steps you will replace the string ‘TO_ADD’ precisely with this string

<br><br>


&nbsp;d)	Open 01_parameters_program.R, in p_parameters folder and <br>
&nbsp;&nbsp;1)	To set the directory where your CDM instance is stored, set in line 9 the parameter dirinput
 

 ![img](https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/instruction/instruction1.PNG) 


&nbsp;&nbsp;2)	Go to line 143: the parameter ‘gap_allowed_thisdatasource’ states that you want to consider consecutive observation periods as continuous even if they have a gap; as a default, this number is 1; if you want to allow a longer number of days, replace “TO_ADD” with name of your data source and set the parameter to your preferred number of days

&nbsp;&nbsp;3)	Go to line 147 and if your data source has prescriptions instead of dispensations, in the parameter datasources_prescriptions replace “TO_ADD” with the name of your data source 

<br><br>


&nbsp;e)	To set the parameters that specify where pregnancies can be identified in your data source, open the file p_parameter_pregnancies/00_parameters_pregnancy.R. 
 
 ![img](https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/instruction/instruction2.PNG) 

&nbsp;&nbsp;i.	Go to line 4 and if your data source has the EUROCAT table, in the parameter datasources_EUROCAT replace “TO_ADD” with the name of your data source

&nbsp;&nbsp;ii.	Go to line 8 and if in your data source records of MEDICAL_OBSERVATIONS can be used to detect pregnacies (the itemsets stream), in the parameter datasource_with_itemsets_stream_from_medical_obs replace “TO_ADD” with the name of your data source (you will then specify this further in point g) below); 


&nbsp;&nbsp;iii.	Go to line 12 and if in your data source records of SURVEY_ID can be used to detect pregnacies (as part of the prompt stream), in the parameter datasource_with_prompt replace “TO_ADD” with the name of your data source (you will then specify this further in point f) below)

&nbsp;&nbsp;iv.	Go to line 16 and if in your data source records of VISIT_OCCURENCE can be used to detect pregnancies (as part of the prompt stream), in the parameter datasource_with_visit_occurrence_prompt replace “TO_ADD” with the name of your data source (you will then specify this further in point f) below)

&nbsp;&nbsp;v.	Go to line 20 and if in your data source records of PROCEDURES can be used to detect pregnancies (as part of the conceptset stream), in the parameter datasource_with_procedures replace “TO_ADD” with the name of your data source (you will then specify this further in point h) below)

Once you have set all the parameters, save the file and please proceed to the next steps.

<br><br>


&nbsp;f)	To set the prompts specific for your data source, go to the 01_prompts subfolder in p_parameters_pregnancy 

&nbsp;* If you’ve added your data source name in the parameter datasource_with_prompt in 00_parameters_pregnancy, you can proceed defining the values of the variable survey_meaning that must be used to retrieve your records from SURVEY_ID:

&nbsp;&nbsp;&nbsp;1)	Open your specific script in the subfolder (i.e. for ARS is 01_prompts_ARS.R)

&nbsp;&nbsp;&nbsp;2)	Complete the information in the first 6 lines, as in the image below  

 ![img](https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/instruction/instruction3.PNG) 

for each of the prompts ‘livebirth_or_stillbirth’, ‘ongoing_pregnancy’, ‘spontaneous_abortion’, insuced_termination’, ‘other’:

&nbsp;&nbsp;&nbsp;3)	Make sure your data source name is correct inside [[“ ”]]

&nbsp;&nbsp;&nbsp;4)	Include the values of survey_meaning in the list(); for many data sources, they are pre-filled, please check that they are correct. 

NB. If you have more than one meaning, make sure to list them between commas (e.g., list(“birth_registry_mother”,” birth_registry”) )

&nbsp;&nbsp;* If you’ve added your data source name in the parameter datasource_with_visit_occurrence_prompt  in 00_parameters_pregnancy, you can proceed defining the values of the variable meaning_of_visit that must be used to retrieve your records from VISIT_OCCURRENCE:

&nbsp;&nbsp;&nbsp;1)	Check the list of values for meaning_of_visit already included in line 22
 
 ![img](https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/instruction/instruction4.PNG) 

&nbsp;&nbsp;&nbsp;2)	Make sure datasource name is correct inside [[“ ”]]

&nbsp;&nbsp;&nbsp;3)	Check if the meanings of visit are correct in the list(). 

&nbsp;&nbsp;&nbsp;4)	If you have more than one meaning, make sure to list them between commas (as above)

Once you have set all the parameters, save the file and please proceed to the next steps.

<br><br>


&nbsp;g)	To set the itemsets specific for your data source, go to the 02_itemsets subfolder in p_parameters_pregnancy. In this step, we retrieve information from SURVEY_OBSERVATIONS. For this, we use pairs (table, column) that correspond to categorical variables associated with each itemset (e.g., in the data source ARS, the pair (“CAP1”,”SETTAMEN_ARSNEW”) corresponds to a categorical variable associated with the itemset ‘GESTAGE_FROM_LMP_WEEKS’). Proceed as follow:

&nbsp;&nbsp;1)	Open the parameter script of your data source (i.e. for ARS is 02_itemsets_ARS.R)

&nbsp;&nbsp;2)	Complete information in the first 6 lines, as in the image below  

 ![img](https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/instruction/instruction5.PNG) 

&nbsp;&nbsp;3)	for each of the following itemsets (as defined in the SAP): “DATESTARTPREGNANCY", "GESTAGE_FROM_DAPS_CRITERIA_DAYS", "GESTAGE_FROM_DAPS_CRITERIA_WEEKS", "GESTAGE_FROM_USOUNDS_DAYS", "GESTAGE_FROM_USOUNDS_WEEKS", "GESTAGE_FROM_LMP_WEEKS", "GESTAGE_FROM_LMP_DAYS",  "DATEENDPREGNANCY",  "END_LIVEBIRTH",  "END_STILLBIRTH",  "END_TERMINATION", "END_ABORTION", "TYPE",
 
&nbsp;&nbsp;&nbsp;a.	Make sure data source name is correct inside the last [[“ ”]]

&nbsp;&nbsp;&nbsp;b.	check if the couple(s) are correct in the list()

NB. If you have more than one couple for the same itemset, added as another list inside list (i.e. list(list("CAP1","SETTAMEN_ARSNEW"), list("ABS","SETTAMEN_ARSNEW"), list("IVG","ETAGEST_ARSNEW")) )

&nbsp;&nbsp;4)	Finally, you have to check with the same rules as above, the dictonary_of_itemset_pregnancy: the modality of the variable TYPE that differentiate the outcome with dictionary 
(LB: livebirth, SB: stillbirth, SA: spontaneous abortion, T: termination, MD: maternal death, ECT: ectopic pregnancy, UNK: unknown)
 
 ![img](https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/instruction/instruction6.PNG) 

<br><br>


&nbsp;h)	To set the conceptsets specific for your data source, go to 03_concept_sets subfolder in p_parameters_pregnancy 
If you’ve added your data source name in the parameter datasource_with_procedures in 00_parameters_pregnancy, you can proceed as follows:

&nbsp;&nbsp;1)	Open your specific script in the subfolder (i.e. for ARS is 03_conceptsets_ARS.R)

&nbsp;&nbsp;2)	Complete the information in the first 6 lines, as in the image below
 
 ![img](https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/instruction/instruction7.PNG) 

&nbsp;&nbsp;3)	Check if your data source name inside the second [[“ ”]] is correct

&nbsp;&nbsp;4)	Check if the coding system inside the third [[“ ”]] is correct, that is, it corresponds to the coding system of the code(s)

&nbsp;&nbsp;5)	Then, check whether the codes list inside the list() command is correct.


Once you have set all the parameters, save the file and please proceed to the next steps.

<br><br>


&nbsp;i)	Set the specific datasource parameters in 04_algorithms_pregnancy.R ()

In this section some parameters are listed that implement choices that some DAPs have made. In case you want to share such choices, you can add the name of your data sources to the corresponding parameters. If you still don’t want to adhere to the default procedure described in the SAP, but want to make different choices, you need to contact the ARS team, because your choices need to be implemented in the script.

The parameters implementing the current choices are:
•	if in you data source you want to prevent dates retrieved from prompts from being modified, in the parameter datasource_that_does_not_modify_PROMPT replace “TO_ADD” with the name of your data source 

Once you have set all the parameters, save the file and please proceed to the next steps.

<br><br>


&nbsp;j)	Once you’ve saved all the parameters files changed, please open the to_run.R and run all the pregnancy script (Select all + Run)

<br><br>


&nbsp;k)	Send to the ARS’ team your updated parameter files.

If there are any errors, please take a screenshot from the first error displayed and send it to the ARS’ team (claudia.bartolini@ars.toscana.it and giorgio.limoncella@ars.toscana.it) 

Once the execution is complete, please read carefully the document “Instructions for validation”
