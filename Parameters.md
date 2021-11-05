# 1 Program Parameters

<br>

## 01_parameters_program.R

<br>


**dirinput** : specifies the directory where the CMD instance is located

``` dirinput <- "C:/YourPath/ConcePTIONAlgorithmPregnancies/CDMInstances/ ```
***
**gap_allowed_thisdatasource** : states that you want to consider consecutive observation periods as continuous even if they have a gap; as a default, this number is 1

``` gap_allowed_thisdatasource <- ifelse(thisdatasource == "DatasourceName", GapAllowed (int, default = 1), 1) ```
***
**datasources_prescriptions** : the data sources in this list has prescriptions instead of dispensations

```datasources_prescriptions <- c("DatasourceName") ```


<br><br><br>

# 2 Pregnancy Parameters

<br>

## 00_parameters_prregnancy.R

<br>



**datasources_EUROCAT**: the data sources in this list have the EUROCAT table

```datasources_EUROCAT <- c("DatasourceName") ```

***

**datasource_with_itemsets_stream_from_medical_obs**: the data sources in this have records of MEDICAL_OBSERVATIONS that can be used to detect pregnacies (itemsets)

```datasource_with_itemsets_stream_from_medical_obs <- c("DatasourceName"ì) ```

***

**datasource_with_prompt**: the data sources in this list have records of SURVEY_ID that can be used to detect pregnacies (prompt), 

```datasource_with_prompt <- c("DatasourceName") ```

***

**datasource_with_visit_occurrence_prompt**: the data sources in this list have records of VISIT_OCCURENCE that can be used to detect pregnancies (prompt) 

```datasource_with_visit_occurrence_prompt <- c("DatasourceName") ```

***

**datasource_with_procedures**: the data sources in this list have records of PROCEDURES that can be used to detect pregnancies (conceptset)

```datasource_with_procedures <- c("DatasourceName") ```


<br>

## 01_prompt.R

<br>

**meaning_of_survey_pregnancy**: If your data source name is in the list **datasource_with_prompt** in 00_parameters_pregnancy, the values of the variable survey_meaning  must be filled in, in order to retrieve your records from SURVEY_ID.

```
meaning_of_survey_pregnancy[["DatasourceName"]][["livebirth_or_stillbirth"]] <- list("survey_meaning_LB")
meaning_of_survey_pregnancy[["DatasourceName"]][["ongoing_pregnancy"]] <- list("survey_meaning_ongoing")
meaning_of_survey_pregnancy[["DatasourceName"]][["spontaneous_abortion"]]<-list("survey_meaning_SA")
meaning_of_survey_pregnancy[["DatasourceName"]][["induced_termination"]]<-list("survey_meaning_T")
meaning_of_survey_pregnancy[["DatasourceName"]][["other"]]<-list("survey_meaning_other")
```


***

**meaning_of_visit_pregnancy**: If your data source name is in the list **datasource_with_visit_occurrence_prompt ** in 00_parameters_pregnancy, the values of the variable meaning_of_visit_pregnancy must be filled in, in order to retrieve your records from VISIT_OCCURRENCE.

``` meaning_of_visit_pregnancy[["DatasourceName"]]<- list("meaning_of_visit") ```

<br>

## 02_itemsets.R

<br>

**meaning_of_survey_pregnancy**: If your data source name is in the list **datasource_with_prompt** in 00_parameters_pregnancy, the values of the variable survey_meaning  must be filled in, in order to retrieve your records from SURVEY_ID.

```
### START

# specification GESTAGE_FROM_DAPS_CRITERIA_WEEKS
itemset_AVpair_pregnancy[["GESTAGE_FROM_DAPS_CRITERIA_WEEKS"]][[files[i]]][["DatasourceName"]] <- list()

# specification GESTAGE_FROM_DAPS_CRITERIA_DAYS
itemset_AVpair_pregnancy[["GESTAGE_FROM_DAPS_CRITERIA_DAYS"]][[files[i]]][["DatasourceName"]] <- list()

# specification GESTAGE_FROM_LMP_WEEK
itemset_AVpair_pregnancy[["GESTAGE_FROM_LMP_WEEKS"]][[files[i]]][["DatasourceName"]] <- list(list("CAP1","SETTAMEN_ARSNEW"), list("ABS","SETTAMEN_ARSNEW"), list("IVG","ETAGEST_ARSNEW")) 

# specification GESTAGE_FROM_LMP_DAYS
itemset_AVpair_pregnancy[["GESTAGE_FROM_LMP_DAYS"]][[files[i]]][["DatasourceName"]] <- list()

# specification GESTAGE_FROM_USOUNDS_DAYS
itemset_AVpair_pregnancy[["GESTAGE_FROM_USOUNDS_DAYS"]][[files[i]]][["DatasourceName"]] <- list()

# specification GESTAGE_FROM_USOUNDS_WEEKS
itemset_AVpair_pregnancy[["GESTAGE_FROM_USOUNDS_WEEKS"]][[files[i]]][["DatasourceName"]]  <- list(list("CAP1","GEST_ECO"))

# specification DATESTARTPREGNANCY
itemset_AVpair_pregnancy[["DATESTARTPREGNANCY"]][[files[i]]][["DatasourceName"]] <- list()

### END 

itemset_AVpair_pregnancy[["DATEENDPREGNANCY"]][[files[i]]][["DatasourceName"]] <- list(list("CAP2","DATPARTO")) 

# specification END_LIVEBIRTH
itemset_AVpair_pregnancy[["END_LIVEBIRTH"]][[files[i]]][["DatasourceName"]] <- list()

# specification END_STILLBIRTH
itemset_AVpair_pregnancy[["END_STILLBIRTH"]][[files[i]]][["DatasourceName"]] <- list()

# specification END_TERMINATION
itemset_AVpair_pregnancy[["END_TERMINATION"]][[files[i]]][["DatasourceName"]] <- list(list("IVG","DATAINT"))

# specification END_ABORTION
itemset_AVpair_pregnancy[["END_ABORTION"]][[files[i]]][["DatasourceName"]] <- list(list("ABS","DATAINT"))


### TYPE
itemset_AVpair_pregnancy[["TYPE"]][[files[i]]][["DatasourceName"]] <- list(list("CAP2", "VITALITA_ARSNEW"))

### DICTINARY OF TYPE 
dictonary_of_itemset_pregnancy[["TYPE"]][["DatasourceName"]][["LB"]]<-list(list("CAP2", "1"))
dictonary_of_itemset_pregnancy[["TYPE"]][["DatasourceName"]][["SB"]]<-list(list("CAP2", "2"))
dictonary_of_itemset_pregnancy[["TYPE"]][["DatasourceName"]][["SA"]]<-list()
dictonary_of_itemset_pregnancy[["TYPE"]][["DatasourceName"]][["T"]]<-list()
dictonary_of_itemset_pregnancy[["TYPE"]][["DatasourceName"]][["MD"]]<-list()
dictonary_of_itemset_pregnancy[["TYPE"]][["DatasourceName"]][["ECT"]]<-list()
dictonary_of_itemset_pregnancy[["TYPE"]][["DatasourceName"]][["UNK"]]<-list()

```


***

