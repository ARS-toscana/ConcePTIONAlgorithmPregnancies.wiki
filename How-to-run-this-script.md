<br>**Task**: run the pregnancy script
<br>**Requestor**: Claudia Bartolini and Giorgio Limoncella (ARS Toscana)
<br>**Start date**: 3 November 2021
<br>**Last updated**: 26 April 2023

***
Before run the script, check the requirements (available [here](https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/wiki/Requirements)) 

This script executes the Statistical Analysis Plan of the ConcePTION pregnancy algorithm (available at this [link](https://docs.google.com/document/d/1mV3UGypF3lF-7ypGS4QIbiHTweEeguRl/edit)) up to the validation task. To execute it, please follow the next steps:

<br>

* **a) Download** the pregnancy script from the GitHub page, in the release section available at this [link](https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/releases/tag/release_4.0)

<br>

* **b) Unzip** the file ConcePTIONAlgorithmPregnancies-release_4.0.zip in your hosting computer (the computer where your CDM instance is hosted)

<br>


* **c) Open to_run.R** and set the directory where your CDM instance is stored, fill in line 23 (the parameter **dirinput**) and save the "to_run.R" file


![img](https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/instruction_v2/in_1.png) 
<br>


* **d) Run**: only if the parameters for your datasource have already been filled in, open the file to_run.R and run all scripts (Select All + Run). If any errors appears while running, please open an issue. Once the execution is complete, please proceed with the verification of the output (instruction can be found at this [link](https://docs.google.com/document/d/1lBT_8wwEWTrsQXnoWXEL5fCeuhHupEqc5q7NTf4Ue54/edit#)).


If the parameters for the data source have not already been filled in, follow the instructions below (e-n), or contact giorgio.limoncella@ars.toscana.it. 

In case you encounter problems in running the script, [open an issue on this repository] (https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/issues)

<br><br><br>

*** 

# Parameters to be filled

* **e) Take note of the name** of your data source, you can find it in your **CDM_SOURCE**.csv table.
In the next steps it will be used to set the parameters and it must be **exactly** the same (case sensitive).

<br>

* **f) Open 01_parameters_program.R** in p_parameters folder and <br>
  
  - Go to line 148: the parameter ‘gap_allowed_thisdatasource’ states that you want to consider consecutive observation periods as continuous even if they have a gap; as a default, this number is 1; if you want to allow a longer number of days, replace “TO_ADD” with name of your data source and set the parameter to your preferred number of days
  - Go to line 151 and if your data source has prescriptions instead of dispensations, in the parameter datasources_prescriptions replace “TO_ADD” with the name of your data source 

<br>


* **g)** To **set the parameters** that specify where pregnancies can be identified in your data source, open the file p_parameter_pregnancies/00_parameters_pregnancy.R. 

  - Go to line 5 and if your data source has the EUROCAT table, in the parameter datasources_EUROCAT replace “TO_ADD” with the name of your data source
  - Go to line 9 and if in your data source records of MEDICAL_OBSERVATIONS can be used to detect pregnacies (the itemsets stream), in the parameter datasource_with_itemsets_stream_from_medical_obs replace “TO_ADD” with the name of your data source (you will then specify this further in point g) below); 
  - Go to line 13 and if in your data source records of SURVEY_ID can be used to detect pregnacies (as part of the prompt stream), in the parameter datasource_with_prompt replace “TO_ADD” with the name of your data source (you will then specify this further in point f) below)
  - Go to line 17 and if in your data source records of VISIT_OCCURENCE can be used to detect pregnancies (as part of the prompt stream), in the parameter datasource_with_visit_occurrence_prompt replace “TO_ADD” with the name of your data source (you will then specify this further in point f) below)
  - Go to line 21 and if in your data source records of PROCEDURES can be used to detect pregnancies (as part of the conceptset stream), in the parameter datasource_with_procedures replace “TO_ADD” with the name of your data source (you will then specify this further in point h) below)


 ![img](https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/instruction_v2/in_2.png) 

Once you have set all the parameters, save the file and please proceed to the next steps.

<br>


* **h)** If you have PROMPT, **set the prompts** specific parameters. Go to the 01_prompts subfolder in p_parameters_pregnancy and define the values of the variable survey_meaning that must be used to retrieve your records from SURVEY_ID:

  - Open your specific script in the subfolder (i.e. for ARS is 01_prompts_ARS.R)
  - Complete the information in the first 6 lines, as in the image below  
 ![img](https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/instruction/instruction3.PNG) 
  - Check/fill the list of values for meaning_of_survey 

NB. If you have more than one meaning, make sure to list them between commas (e.g., list(“birth_registry_mother”,” birth_registry”) )

<br>

* **i)** If you have VISIT_OCCURRENCE_PROMPT, **set the visit occurrence** specific parameters. Go to the 01_prompts subfolder in p_parameters_pregnancy and define the values of the variable meaning_of_visit that must be used to retrieve your records from VISIT_OCCURRENCE:
  - Check the list of values for meaning_of_visit already included in line 22
 ![img](https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/instruction/instruction4.PNG) 

NB. If you have more than one meaning, make sure to list them between commas (e.g., list(“birth_registry_mother”,” birth_registry”) )

Once you have set all the parameters, save the file and please proceed to the next steps.

<br>


* **j)** To **set the itemsets** specific for your data source, go to the 02_itemsets subfolder in p_parameters_pregnancy. In this step, we retrieve information from SURVEY_OBSERVATIONS. For this, we use pairs (table, column) that correspond to categorical variables associated with each itemset (e.g., in the data source ARS, the pair (“CAP1”,”SETTAMEN_ARSNEW”) corresponds to a categorical variable associated with the itemset ‘GESTAGE_FROM_LMP_WEEKS’). Proceed as follow:

  - Open the parameter script of your data source (i.e. for ARS is 02_itemsets_ARS.R)
  - Complete information in the first 6 lines, as in the image below  
  - for each itemset check if the couple(s) table-value are correct
 ![img](https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/instruction/instruction5.PNG) 
  - Finally, you have to check/fill the dictonary_of_itemset_pregnancy
 
 ![img](https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/instruction/instruction6.PNG) 

 NB. If you have more than one couple for the same itemset, added as another list inside list (i.e. list(list("CAP1","SETTAMEN_ARSNEW"), list("ABS","SETTAMEN_ARSNEW"), list("IVG","ETAGEST_ARSNEW")) )

<br>


* **k)** To **set the conceptsets** specific for your data source, go to 03_concept_sets subfolder in p_parameters_pregnancy 
If you’ve added your data source name in the parameter datasource_with_procedures in 00_parameters_pregnancy, you can proceed as follows:

  - Open your specific script in the subfolder (i.e. for ARS is 03_conceptsets_ARS.R)
  - Complete the information in the first 6 lines, as in the image below
 ![img](https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/instruction/instruction7.PNG) 
  - Check if the coding system inside the third [[“ ”]] is correct, that is, it corresponds to the coding system of the code(s)
  - Then, check whether the codes list inside the list() command is correct.

Once you have set all the parameters, save the file and please proceed to the next steps.

<br>

* **l) Set others datasource specific parameters** in 04_algorithms_pregnancy.R. This section lists the specific parameters required by DAPs:

  - **datasource_that_does_not_modify_PROMPT**: if TRUE, the information in the green quality record will never be updated in reconciliation
  - **meaning_start_not_implying_pregnancy**: list of significance of start date that does not imply a current pregnancy, but have information about a possible pregnancy  
  - <i>meaning selection</i>: it is possible to select meanigs that will not be used to build the pregnancy cohort (contact ARS to implement)

To implement new rules you can get in contact with ARS. 

Once you have set all the parameters, save the file and please proceed to the next steps.

<br>


* **m)** Once all the files are saved, please open the to_run.R and **run** all the script (Select all + Run)

<br>


* **n) Send** to the ARS’ team your updated parameter files.

If there are any errors, please open an issue. 

Once the execution is complete, please read carefully the document “Instructions for validation”
