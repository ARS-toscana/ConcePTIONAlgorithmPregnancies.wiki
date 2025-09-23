# Instructions for adding a new datasource with **prompt**

If your datasource is included in the **datasource_with_prompt** list in `00_parameters_pregnancy`, please follow these steps:


## 1) Create the prompt file
- Go to the `01_prompt` folder.  
- You will find the template file:  
  `01_prompt_NEW_DATASOURCE.R`  
- Rename it using the name of your datasource.  
  For example, if your datasource name is **ARS**, rename the file as:  
  `01_prompt_ARS.R`


## 2) Update the file
- Open the renamed file.  
- Replace every occurrence of **`TO_ADD`** with the name of your datasource  
  (using *Find and Replace* is recommended).


## 3) Fill in the parameters
Complete the parameters below depending on the lists defined in `00_parameters_pregnancy`:

- **`meaning_of_survey_pregnancy`**  
  Add here the value of the `survey_meaning` variable (used in `SURVEY_ID`), related to the type of pregnancy outcome (associated with the **mother**).

- **`meaning_of_survey_pregnancy_child`**  
  Add here the value of the `survey_meaning` variable (used in `SURVEY_ID`), related to the type of pregnancy outcome (associated with the **child**).

- **`meaning_of_relationship_child`**  
  Add here the values of `meaning_of_relationship` (used in `PERSON_RELATIONSHIP`) that define the **mother–child relationship**.

- **`meaning_of_visit_pregnancy`**  
  Add here the values of the variable `meaning_of_visit` (used in `VISIT_OCCURRENCE`).

---

## Example

```r
meaning_of_survey_pregnancy[["DatasourceName"]][["livebirth_or_stillbirth"]] <- list("survey_meaning_LB")
meaning_of_survey_pregnancy[["DatasourceName"]][["ongoing_pregnancy"]] <- list("survey_meaning_ongoing")
meaning_of_survey_pregnancy[["DatasourceName"]][["spontaneous_abortion"]] <- list("survey_meaning_SA")
meaning_of_survey_pregnancy[["DatasourceName"]][["induced_termination"]] <- list("survey_meaning_T")
meaning_of_survey_pregnancy[["DatasourceName"]][["other"]] <- list("survey_meaning_other")

meaning_of_survey_pregnancy_child[["DatasourceName"]][["livebirth_or_stillbirth"]] <- list("survey_meaning_LB_child")
meaning_of_survey_pregnancy_child[["DatasourceName"]][["ongoing_pregnancy"]] <- list("survey_meaning_ongoing_child")
meaning_of_survey_pregnancy_child[["DatasourceName"]][["spontaneous_abortion"]] <- list("survey_meaning_SA_child")
meaning_of_survey_pregnancy_child[["DatasourceName"]][["induced_termination"]] <- list("survey_meaning_T_child")
meaning_of_survey_pregnancy_child[["DatasourceName"]][["other"]] <- list("survey_meaning_other_child")

meaning_of_relationship_child[["DatasourceName"]] <- list("mother_child_meaning_relationship")

meaning_of_visit_pregnancy[["DatasourceName"]] <- list("meaning_of_visit")
