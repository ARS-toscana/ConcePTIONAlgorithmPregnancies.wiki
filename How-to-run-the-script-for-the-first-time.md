## 1. Download the ConcePTION Pregnancy Algorithm

Download the latest version of the script by clicking the green 'code' button and continuing with 'Download ZIP', then extract all folders on the local machine.

## 2. Input directory
Once the script has been downloaded, open the file 'to_run.R' and fill in the line 'dirinput', entering the directory where the instance is located. Remember to use '**/**', and remember that the last character of the string containing the directory must be '**/**' (example **"/home/MyINSTANCE/"**)

## 3. Pregnancy parameters

The algorithm automatically searches for pregnancies using a list of standard diagnosis codes (equal for each DAP), in addition it is possible to select other pregnancy related information, by filling in the following parameters. 

---

### 3.1 General parameters

In the file **00_parameters_pregnancy.R** located in p_parameter folder, enter the name of the DAP in the lists:


* **datasources_EUROCAT**: the data sources present in this list have the EUROCAT table

* **datasource_with_itemsets_stream_from_medical_obs**: the data sources present in this list have records of MEDICAL_OBSERVATIONS that can be used to detect pregnacies (itemsets)

* **datasource_with_prompt**: the data sources present in this list  have records of SURVEY_ID that can be used to detect pregnacies (prompt), 

* **datasource_with_visit_occurrence_prompt**: the data sources present in this list have records of VISIT_OCCURENCE that can be used to detect pregnancies (prompt) 

* **datasource_with_procedures**: the data sources present in this list have records of PROCEDURES that can be used to detect pregnancies (conceptset)

* **datasource_with_prompt_child**: the data sources present in this list have records in SURVEY_ID/SURVEY_OBSERVATION that are related to the child (intead of the mother)

* **datasource_with_related_id_correspondig_to_child**: the data sources present in this list have records in SURVEY_ID/SURVEY_OBSERVATION that are related to the child, and in PERSON_RELATIONSHIP the person_id is related to the mother, and the related_id corresponds to the chils



```
datasources_EUROCAT <- c("DatasourceName") 
datasource_with_itemsets_stream_from_medical_obs <- c("DatasourceName")
datasource_with_prompt <- c("DatasourceName")
datasource_with_visit_occurrence_prompt <- c("DatasourceName")
datasource_with_procedures <- c("DatasourceName") 
datasource_with_medical_observations_prompt <- c("DatasourceName") 
datasource_with_prompt_child <- c("DatasourceName") 
datasource_with_related_id_correspondig_to_child <- c("DatasourceName") 
```

*Remember that the name of the dap must be exactly the same as that used in the CDM table

<br>

---

### 3.2 Prompts

In the folder p_parameters_pregnancy, create a file named 01_prompt_<i>datasourcename</i>.R, coping 01_prompt_TO_ADD.R, and compile the following parameters:


* **meaning_of_survey_pregnancy**: If your data source name is in the list **datasource_with_prompt** in 00_parameters_pregnancy, the values of the variable survey_meaning (related to the mother) must be filled in, in order to retrieve your records from SURVEY_ID.

* **meaning_of_survey_pregnancy_child**: If your data source name is in the list **datasource_with_prompt** in 00_parameters_pregnancy, the values of the variable survey_meaning_child (related to the child) must be filled in, in order to retrieve your records from SURVEY_ID.

* **meaning_of_relationship_child**: If your data source name is in the list **datasource_with_prompt_child** in 00_parameters_pregnancy, please insert the values of meaning_of_relationship (used in PERSON_RELATIONSHIP) that asses the mother-child relationship


* **meaning_of_visit_pregnancy**: If your data source name is in the list **datasource_with_visit_occurrence_prompt ** in 00_parameters_pregnancy, the values of the variable meaning_of_visit_pregnancy must be filled in, in order to retrieve your records from VISIT_OCCURRENCE.

```
meaning_of_survey_pregnancy[["DatasourceName"]][["livebirth_or_stillbirth"]] <- list("survey_meaning_LB")
meaning_of_survey_pregnancy[["DatasourceName"]][["ongoing_pregnancy"]] <- list("survey_meaning_ongoing")
meaning_of_survey_pregnancy[["DatasourceName"]][["spontaneous_abortion"]]<-list("survey_meaning_SA")
meaning_of_survey_pregnancy[["DatasourceName"]][["induced_termination"]]<-list("survey_meaning_T")
meaning_of_survey_pregnancy[["DatasourceName"]][["other"]]<-list("survey_meaning_other")

meaning_of_survey_pregnancy_child[["DatasourceName"]][["livebirth_or_stillbirth"]] <- list("survey_meaning_LB_child")
meaning_of_survey_pregnancy_child[["DatasourceName"]][["ongoing_pregnancy"]] <- list("survey_meaning_ongoing_child")
meaning_of_survey_pregnancy_child[["DatasourceName"]][["spontaneous_abortion"]]<-list("survey_meaning_SA_child")
meaning_of_survey_pregnancy_child[["DatasourceName"]][["induced_termination"]]<-list("survey_meaning_T_child")
meaning_of_survey_pregnancy_child[["DatasourceName"]][["other"]]<-list("survey_meaning_other_child")

meaning_of_relationship_child[["DatasourceName"]] <- list("mother_child_meaning_relationship")

meaning_of_visit_pregnancy[["DatasourceName"]]<- list("meaning_of_visit") 

```


<br>

---

### 3.3 Itemsets

In the folder p_parameters_pregnancy, create a file named 02_itemsets_<i>datasourcename</i>.R, coping 02_itemsets_TO_ADD.R, and compile the following parameters:

<br>

* **itemset_AVpair_pregnancy**: pairs (table, column) that correspond to categorical variables associated with each itemset.
* **itemsetMED_AVpair_pregnancy**: pairs (table, column) that correspond to categorical variables associated with each itemset from MEDICAL_OBSERVATION.
* **dictonary_of_itemset_pregnancy**:  modality of the variable TYPE that differentiate the outcome with dictionary.
* **dictonary_of_itemset_PregnancyTest**:  dictionary of the variable PregnancyTest that corresponds to positive test result.

```
### START
itemset_AVpair_pregnancy[["GESTAGE_FROM_DAPS_CRITERIA_WEEKS"]][[files[i]]][["DatasourceName"]] <- list(list("Table","VariableName")) 
itemset_AVpair_pregnancy[["GESTAGE_FROM_DAPS_CRITERIA_DAYS"]][[files[i]]][["DatasourceName"]] <- list(list("Table","VariableName")) 
itemset_AVpair_pregnancy[["GESTAGE_FROM_LMP_WEEKS"]][[files[i]]][["DatasourceName"]] <- list(list("Table","VariableName")) 
itemset_AVpair_pregnancy[["GESTAGE_FROM_LMP_DAYS"]][[files[i]]][["DatasourceName"]] <- list(list("Table","VariableName")) 
itemset_AVpair_pregnancy[["GESTAGE_FROM_USOUNDS_DAYS"]][[files[i]]][["DatasourceName"]] <- list(list("Table","VariableName")) 
itemset_AVpair_pregnancy[["GESTAGE_FROM_USOUNDS_WEEKS"]][[files[i]]][["DatasourceName"]]  <- list(list("Table","VariableName")) 
itemset_AVpair_pregnancy[["DATESTARTPREGNANCY"]][[files[i]]][["DatasourceName"]] <- list(list("Table","VariableName")) 

### END 
itemset_AVpair_pregnancy[["DATEENDPREGNANCY"]][[files[i]]][["DatasourceName"]] <- list(list("Table","VariableName")) 
itemset_AVpair_pregnancy[["END_LIVEBIRTH"]][[files[i]]][["DatasourceName"]] <- list(list("Table","VariableName")) 
itemset_AVpair_pregnancy[["END_STILLBIRTH"]][[files[i]]][["DatasourceName"]] <- list(list("Table","VariableName")) 
itemset_AVpair_pregnancy[["END_TERMINATION"]][[files[i]]][["DatasourceName"]] <- list(list("Table","VariableName")) 
itemset_AVpair_pregnancy[["END_ABORTION"]][[files[i]]][["DatasourceName"]] <- list(list("Table","VariableName")) 


### TYPE
itemset_AVpair_pregnancy[["TYPE"]][[files[i]]][["DatasourceName"]] <- list(list("Table","VariableName")) 

### DICTINARY OF TYPE 
dictonary_of_itemset_pregnancy[["TYPE"]][["DatasourceName"]][["LB"]] <- list(list("Table","VariableValue")) 
dictonary_of_itemset_pregnancy[["TYPE"]][["DatasourceName"]][["SB"]] <- list(list("Table","VariableValue")) 
dictonary_of_itemset_pregnancy[["TYPE"]][["DatasourceName"]][["SA"]] <- list(list("Table","VariableValue")) 
dictonary_of_itemset_pregnancy[["TYPE"]][["DatasourceName"]][["T"]] <- list(list("Table","VariableValue")) 
dictonary_of_itemset_pregnancy[["TYPE"]][["DatasourceName"]][["MD"]] <- list(list("Table","VariableValue")) 
dictonary_of_itemset_pregnancy[["TYPE"]][["DatasourceName"]][["ECT"]] <- list(list("Table","VariableValue")) 
dictonary_of_itemset_pregnancy[["TYPE"]][["DatasourceName"]][["UNK"]] <- list(list("Table","VariableValue")) 


##### FROM MEDICAL_OBSERVATION
itemsetMED_AVpair_pregnancy[["LastMestrualPeriod"]][[files[i]]][["DatasourceName"]] <- list(list("Table","VariableName")) 
itemsetMED_AVpair_pregnancy[["GestationalAge"]][[files[i]]][["DatasourceName"]] <- list(list("Table","VariableName")) 
itemsetMED_AVpair_pregnancy[["PregnancyTest"]][[files[i]]][["DatasourceName"]] <- list(list("Table","VariableName")) 


### DICTIONARY OF PregnancyTest 
dictonary_of_itemset_PregnancyTest[["PregnancyTest"]][["positive"]]<-list(list("DictionaryOfPositiveResult")) 

days_from_start_PregnancyTest <- 30
days_to_end_PregnancyTest <- 280

```

**note**: itemsets are duplicated in the case of records related to the child

<br>

---

### 3.4 Conceptsets

In the folder p_parameters_pregnancy, create a file named 03_conceptsets_<i>datasourcename</i>.R , coping 03_conceptsets_TO_ADD.R, and compile the following parameters:

<br>


* **concept_set_codes_pregnancy_datasource**: If your data source name is in the list **datasource_with_procedures** in 00_parameters_pregnancy, the values of the variable concept_set_codes_pregnancy_datasource must be checked.

```
concept_set_codes_pregnancy_datasource[["gestational_diabetes"]][["DatasourceName"]][["coding_system"]] <- c("code_1", ..., "code_n")
concept_set_codes_pregnancy_datasource[["fetal_nuchal_translucency"]][["DatasourceName"]][["coding_system"]] <- c("code_1", ..., "code_n")
concept_set_codes_pregnancy_datasource[["amniocentesis"]][["DatasourceName"]][["coding_system"]] <- c("code_1", ..., "code_n")
concept_set_codes_pregnancy_datasource[["Chorionic_Villus_Sampling"]][["DatasourceName"]][["coding_system"]] <- c("code_1", ..., "code_n")
concept_set_codes_pregnancy_datasource[["others"]][["DatasourceName"]][["coding_system"]] <- c("code_1", ..., "code_n")
```


<br>

---

### 3.5 DAP specific algorithm

In the file **04_algorithm_pregnancy.R** located in p_parameter folder, enter the name of the DAP in the lists:


<br>


* **datasource_that_does_not_modify_PROMPT**: the data sources present in this list want to prevent dates retrieved from prompts from being modified.

* **meaning_start_not_implying_pregnancy**: meaning that by themselves do not imply the existence of pregnancy

* _meaning selection_: it is possible to select meanigs that will not be used to build the pregnancy cohort (contact ARS to implement)
```
datasource_that_does_not_modify_PROMPT <- c("DatasourceName")
meaning_start_not_implying_pregnancy <- c("Meaning_1", ...., "Meaning_n") 
```