# Instructions for adding a new datasource with **itemsets**

If your datasource is included in the datasource_with_prompt list in 00_parameters_pregnancy, please follow these steps:

---

## 1) Create the itemsets file
- Go to the `02_itemsets` folder.  
- You will find the template file:  
  `02_itemsets_NEW_DATASOURCE.R`  
- Rename it using the name of your datasource.  
  For example, if your datasource name is **ARS**, rename the file as:  
  `02_itemsets_ARS.R`

---

## 2) Update the file
- Open the renamed file.  
- Replace every occurrence of **`TO_ADD`** with the name of your datasource  
  (using *Find and Replace* is recommended).

---

## 3) Fill in the parameters
Complete the following parameters inside your datasource file:

- **`itemset_AVpair_pregnancy`**  
  Pairs (`so_source_table`, `so_source_column`) from `SURVEY_OBSERVATION` corresponding to categorical variables associated with each itemset.

- **`itemsetMED_AVpair_pregnancy`**  
  Pairs (`mo_source_table`, `mo_source_column`) from `MEDICAL_OBSERVATION` corresponding to categorical variables associated with itemsets.

- **`dictonary_of_itemset_pregnancy`**  
  Dictionary of the variable `TYPE` that differentiates pregnancy outcomes.

- **`dictonary_of_itemset_PregnancyTest`**  
  Dictionary of the variable `PregnancyTest` that corresponds to a positive test result.

---

## Example structure

```r
### START
itemset_AVpair_pregnancy[["GESTAGE_FROM_DAPS_CRITERIA_WEEKS"]][[files[i]]][["DatasourceName"]] <- list(list("so_source_table","so_source_column")) 
itemset_AVpair_pregnancy[["GESTAGE_FROM_DAPS_CRITERIA_DAYS"]][[files[i]]][["DatasourceName"]] <- list(list("so_source_table","so_source_column")) 
itemset_AVpair_pregnancy[["GESTAGE_FROM_LMP_WEEKS"]][[files[i]]][["DatasourceName"]] <- list(list("so_source_table","so_source_column")) 
itemset_AVpair_pregnancy[["GESTAGE_FROM_LMP_DAYS"]][[files[i]]][["DatasourceName"]] <- list(list("so_source_table","so_source_column")) 
itemset_AVpair_pregnancy[["GESTAGE_FROM_USOUNDS_DAYS"]][[files[i]]][["DatasourceName"]] <- list(list("so_source_table","so_source_column")) 
itemset_AVpair_pregnancy[["GESTAGE_FROM_USOUNDS_WEEKS"]][[files[i]]][["DatasourceName"]] <- list(list("so_source_table","so_source_column")) 
itemset_AVpair_pregnancy[["DATESTARTPREGNANCY"]][[files[i]]][["DatasourceName"]] <- list(list("so_source_table","so_source_column")) 

### END 
itemset_AVpair_pregnancy[["DATEENDPREGNANCY"]][[files[i]]][["DatasourceName"]] <- list(list("so_source_table","so_source_column")) 
itemset_AVpair_pregnancy[["END_LIVEBIRTH"]][[files[i]]][["DatasourceName"]] <- list(list("so_source_table","so_source_column")) 
itemset_AVpair_pregnancy[["END_STILLBIRTH"]][[files[i]]][["DatasourceName"]] <- list(list("so_source_table","so_source_column")) 
itemset_AVpair_pregnancy[["END_TERMINATION"]][[files[i]]][["DatasourceName"]] <- list(list("so_source_table","so_source_column")) 
itemset_AVpair_pregnancy[["END_ABORTION"]][[files[i]]][["DatasourceName"]] <- list(list("so_source_table","so_source_column")) 

### TYPE
itemset_AVpair_pregnancy[["TYPE"]][[files[i]]][["DatasourceName"]] <- list(list("so_source_table","so_source_column")) 

### DICTIONARY OF TYPE 
dictonary_of_itemset_pregnancy[["TYPE"]][["DatasourceName"]][["LB"]] <- list(list("so_source_table","VariableValue")) 
dictonary_of_itemset_pregnancy[["TYPE"]][["DatasourceName"]][["SB"]] <- list(list("so_source_table","VariableValue")) 
dictonary_of_itemset_pregnancy[["TYPE"]][["DatasourceName"]][["SA"]] <- list(list("so_source_table","VariableValue")) 
dictonary_of_itemset_pregnancy[["TYPE"]][["DatasourceName"]][["T"]] <- list(list("so_source_table","VariableValue")) 
dictonary_of_itemset_pregnancy[["TYPE"]][["DatasourceName"]][["MD"]] <- list(list("so_source_table","VariableValue")) 
dictonary_of_itemset_pregnancy[["TYPE"]][["DatasourceName"]][["ECT"]] <- list(list("so_source_table","VariableValue")) 
dictonary_of_itemset_pregnancy[["TYPE"]][["DatasourceName"]][["UNK"]] <- list(list("so_source_table","VariableValue")) 

##### FROM MEDICAL_OBSERVATION
itemsetMED_AVpair_pregnancy[["LastMestrualPeriod"]][[files[i]]][["DatasourceName"]] <- list(list("mo_source_table","mo_source_column")) 
itemsetMED_AVpair_pregnancy[["GestationalAge"]][[files[i]]][["DatasourceName"]] <- list(list("mo_source_table","mo_source_column")) 
itemsetMED_AVpair_pregnancy[["PregnancyTest"]][[files[i]]][["DatasourceName"]] <- list(list("mo_source_table","mo_source_column")) 

### DICTIONARY OF PregnancyTest 
dictonary_of_itemset_PregnancyTest[["PregnancyTest"]][["positive"]] <- list(list("DictionaryOfPositiveResult")) 


