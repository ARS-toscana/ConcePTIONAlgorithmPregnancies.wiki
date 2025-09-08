# 00_parameters_pregnancy.R  
In this script, the name of each **data source** must be added to the appropriate list below. Adding a data source name to the following lists will "activate" the scripts that process the associated streams/sources, or will modify how the scripts process the data.

### Datasource parameters: stream/sources used  

- **datasources_with_EUROCAT**: list of data sources with the EUROCAT table  
- **datasource_with_prompt**: list of data sources with records in **SURVEY_ID** (prompt detection)  
- **datasource_with_conceptsets**: list of data sources with **CONCEPTSETS** used to detect pregnancies  
- **datasource_with_itemsets_stream_from_medical_obs**: list of data sources with **MEDICAL_OBSERVATIONS** records used to detect pregnancies (itemsets)  
- **datasource_with_visit_occurrence_prompt**: list of data sources with **VISIT_OCCURRENCE** records used for pregnancy detection (prompt)  
- **datasource_with_procedures**: list of data sources with **PROCEDURES** used to detect pregnancies (conceptset)  
- **datasource_with_person_rel_table**: list of data sources with **PERSON_RELATIONSHIP** table used for pregnancy detection (prompt) 
- **datasource_child_birth_month_imputed**: list of data sources where the month of child birth is imputed (only for data sources with person relationship table)  
- **datasource_with_related_id_correspondig_to_child**: list of data sources where, in **PERSON_RELATIONSHIP**, `person_id` is the mother and `related_id` corresponds to the child  (only for data sources with person relationship table)  
- **datasource_with_prompt_child**: list of data sources with prompt records related to the child (instead of the mother, only for data sources with prompt)  


###### Example: adding "EXAMPLE_DATASOURCE", a data source that includes the EUROCAT table
###### Before
```
datasources_with_EUROCAT <- c("ARS", "other datasource name")
```
###### After:
```r
datasources_with_EUROCAT <- c("ARS", "other datasource name", "EXAMPLE_DATASOURCE")
```


### Parameters for reconciliation / predictions  

- **datasources_that_end_red_pregnancies**: Data sources where pregnancies consisting only of *red* records end on the date of the most recent record  
- **datasource_that_does_not_modify_PROMPT**: Data sources where the PROMPT information is not modified
- **datasources_that_do_not_use_RF**: Data sources that do not apply predictive models to estimate the pregnancy start 
- **max_gestage_yellow_no_LB**: Maximum gestational age for *yellow* pregnancies without a live birth (defined per data source) 
- **gap_allowed_red_record**: Maximum allowed gap (in days) for *red* records (default = 56, but may vary by data source)  
- **maxgap**: maximum gap within which pregnancies are considered implausible before or after another pregnancy (default = 28)
- **maxgap_specific_meanings**: Maximum gap defined for specific meanings (per data source).


### Parameters for description (Dummy tables / HTML)  

- **year_start_descriptive / year_end_descriptive**: period used for descriptive statistics  
- **year_start_manuscript / year_end_manuscript**: period used for manuscript outputs  
- **description_period**: extra descriptive periods defined per data source (optional)  


<br>



## 01_prompt_<i>datasourcename</i>.R (in the folder 01_prompt)

<br>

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

## 02_itemsets_<i>datasourcename</i>.R (in the folder 02_itemsets)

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

## 03_conceptsets_<i>datasourcename</i>.R (in the folder 03_conceptsets)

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

## 04_algorithm_pregnancy.R

<br>


* **datasource_that_does_not_modify_PROMPT**: the data sources present in this list want to prevent dates retrieved from prompts from being modified.

* **meaning_start_not_implying_pregnancy**: meaning that by themselves do not imply the existence of pregnancy

* _meaning selection_: it is possible to select meanigs that will not be used to build the pregnancy cohort (contact ARS to implement)
```
datasource_that_does_not_modify_PROMPT <- c("DatasourceName")
meaning_start_not_implying_pregnancy <- c("Meaning_1", ...., "Meaning_n") 
```