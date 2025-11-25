

This guide provides step-by-step instructions on how to run the Pregnancy Algorithm (PA). It is structured into five main stages, covering the process from downloading the software to reviewing the final outputs. Each stage has its own dedicated section, and you can use the quick index below to jump directly to the part you need. Following all five steps in order will ensure the algorithm is correctly set up, executed, and validated.

<br>

## Quick Index (5 steps)

a. [Download the latest release](#a-download-the-latest-release)  
b. [Set the input directory](#b-set-the-input-directory)  
c. [Configure the parameters](#c-configure-the-parameters)  
d. [Run](#d-run)  
e. [Review the results](#e-review-the-results)

<br>

## a. Download the latest release

Download the latest release from the **Releases** section, as shown in the figure, and unzip it into any directory of your choice on your local machine.

![C](https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/instruction_v3/download.png) 

<br>

## b. Set the input directory

To correctly set the input directory (the folder where the data extraction you want to run the Pregnancy Algorithm on is located), open the **`to_run`** file inside the folder you just downloaded and follow these steps:

1. Insert the path to your input directory on the line `"dirinput"`, exactly as shown in the figure.  
   - On **Windows**, make sure to use `\\` as separators and end the path with `\\`.  
     Example:  
     ```text
     "C:\\Users\\giorg\\Desktop\\My data extraction\\"
     ```  
   - On other systems (macOS, Linux), write the path using the usual format for your operating system (e.g. `text "C:\Users\giorg\Desktop\My data extraction\" `.  
2. Save the file.  
3. Select all the lines in **`to_run`** up to `source(paste0(thisdir,"/p_parameters/01_parameters_program.R")) ` and run them by clicking the **Run** button, exactly as shown in the figure.

If everything has worked correctly, the console will return the name of your data source, as reported in the **CDM_SOURCE** table of your data extraction. Please make sure to take note of this name, as it will be required later to configure the parameters.

![C](https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/instruction_v3/dirinput.png)

<br>

## c. Configure the parameters
 
In the script **00_parameters_pregnancy.R**, located in the folder **p_parameters_pregnancy**, the name of the data source must be added to the list associates to the streams/sources that you want ot "activate". 
To do this you have to modify the script for each stream as follows: 

###### Example: adding "ARS" to the list of data sources that include the EUROCAT table
###### Before
```
datasources_with_EUROCAT <- c("other_datasource_name")
```
###### After:
```r
datasources_with_EUROCAT <- c("ARS", "other_datasource_name")
```

These are all the possible streams/sources that can be "activated": 

<img src="https://github.com/user-attachments/assets/95776649-98f5-46a7-86dd-aa9b732ee876" alt="uno"
       width="25" height="25" align="absmiddle" style="margin-right:6px;"> **datasources_with_EUROCAT**: list of data sources with the EUROCAT table <br>
<img src="https://github.com/user-attachments/assets/e4e07df5-7d0a-4dee-913f-dd460fbe3d34" alt="due"
       width="25" height="25" align="absmiddle" style="margin-right:6px;"> **datasource_with_itemsets_stream_from_medical_obs**: list of data sources with **MEDICAL_OBSERVATIONS** records used to detect pregnancies (itemsets)  <br>
<img src="https://github.com/user-attachments/assets/db515fde-75b6-4eb9-99ba-f5fc97501078" alt="tre"
       width="25" height="25" align="absmiddle" style="margin-right:6px;">  **datasource_with_prompt**: list of data sources with records in **SURVEY_ID** (prompt) <br>
<img src="https://github.com/user-attachments/assets/1c18e806-7761-419c-ad0a-2f6fc2900e3c" alt="quattro"
       width="25" height="25" align="absmiddle" style="margin-right:6px;">  **datasource_with_visit_occurrence_prompt**: list of data sources with **VISIT_OCCURRENCE** records used for pregnancy detection (prompt) <br>
<img src="https://github.com/user-attachments/assets/3891e9a4-5136-4aec-b34a-74be801ca8a5" alt="cinque"
       width="25" height="25" align="absmiddle" style="margin-right:6px;">  **datasource_with_procedures**: list of data sources with **PROCEDURES** used to detect pregnancies (conceptset) <br>
<img src="https://github.com/user-attachments/assets/e18adb4c-1291-4155-92d8-bf28b55a195f" alt="sei"
       width="25" height="25" align="absmiddle" style="margin-right:6px;">  **datasource_with_specific_procedures**: list of data sources that include specific procedure codes, other than those already considered (conceptset)  <br>
<img src="https://github.com/user-attachments/assets/85934c22-ed5e-4aa7-8e1f-cad898f7754d" alt="sette"
       width="25" height="25" align="absmiddle" style="margin-right:6px;"> **datasource_with_conceptsets**: list of data sources with **CONCEPTSETS** used to detect pregnancies (conceptset)  <br>
<img src="https://github.com/user-attachments/assets/11e44e3a-3117-41cc-8b4c-e63e3bd9e894" alt="otto"
       width="25" height="25" align="absmiddle" style="margin-right:6px;"> **datasource_with_person_rel_table**: list of data sources with **PERSON_RELATIONSHIP** table used for pregnancy detection (prompt) <br>
<img src="https://github.com/user-attachments/assets/4a272ae2-dc0d-4dd4-af90-b0dd8a6556b4" alt="nove" 
       width="25" height="25" align="absmiddle" style="margin-right:6px;"> **datasource_with_prompt_child**: list of data sources with prompt records related to the child (instead of the mother, only for data sources with prompt) <br>
<img src="https://github.com/user-attachments/assets/d4b5e6ab-8fbd-423a-a5c0-1cbf6a61dc6a" alt="dieci"
       width="25" height="25" align="absmiddle" style="margin-right:6px;"> **datasource_with_related_id_corresponding_to_child**: list of data sources where, in **PERSON_RELATIONSHIP**, `person_id` is the mother and `related_id` corresponds to the child  (only for data sources with person relationship table)(prompt)   <br>
<img src="https://github.com/user-attachments/assets/c76eee08-6444-42a8-a202-006e1a064934" alt="undici"
       width="25" height="25" align="absmiddle" style="margin-right:6px;">  **datasource_child_birth_month_imputed**: list of data sources where the month of child birth is imputed (only for data sources with person relationship table) (prompt) <br>


<!--
The figure below shows the file you need to rename and modify, according to the list where your data source is included.<br><br>


![C](https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/instruction_v3/parameters.png) <br><br> <br><br>
-->
<br>
More specifically, follow the instructions below:<br><br>


<h3>
  EUROCAT (<img src="https://github.com/user-attachments/assets/95776649-98f5-46a7-86dd-aa9b732ee876" alt="uno"
       width="30" height="30" align="absmiddle" style="margin-right:6px;">)  
</h3>

<hr>

If your data source is <b>EUROCAT</b> you don't need to set any parameters.


<br><br><br>

<h3>
  ITEMSET (<img src="https://github.com/user-attachments/assets/e4e07df5-7d0a-4dee-913f-dd460fbe3d34" alt="due"
       width="30" height="30" align="absmiddle" style="margin-right:6px;">)  
</h3>

<hr>


If your data source is included in a list related to **itemset**, you need rename and modify the script **`02_itemset_NEW_DATASOURCE.R`**, located in the folder `02_itemset`. 

##### Rename: 

   - **`02_itemset_NEW_DATASOURCE.R`**: rename the file using the name of your data source.  
  For example, if your data source name is **ARS**, rename the file to `02_itemset_ARS.R`.

##### Modify: 

  - **`02_itemset_NEW_DATASOURCE.R`**

    - **`meaning_of_survey_pregnancy`** 
 
      Add here the value of the `survey_meaning` variable (used in `SURVEY_ID`), related to the type of pregnancy outcome (if the record is associated with the **mother**).

    - **`itemsetMED_AVpair_pregnancy`**  

      Pairs (`mo_source_table`, `mo_source_column`) from `MEDICAL_OBSERVATION` corresponding to categorical variables associated with itemsets.

      ![C](https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/instruction_v3/B.png)

    - **`dictonary_of_itemset_PregnancyTest`**  

      Dictionary of the variable `PregnancyTest` that corresponds to a positive test result.

<br><br><br>

<h3>
  PROMPT (<img src="https://github.com/user-attachments/assets/db515fde-75b6-4eb9-99ba-f5fc97501078" alt="tre"
       width="30" height="30" align="absmiddle" style="margin-right:6px;">, 
          <img src="https://github.com/user-attachments/assets/1c18e806-7761-419c-ad0a-2f6fc2900e3c" alt="quattro"
       width="30" height="30" align="absmiddle" style="margin-right:6px;">, 
          <img src="https://github.com/user-attachments/assets/11e44e3a-3117-41cc-8b4c-e63e3bd9e894" alt="otto"
       width="30" height="30" align="absmiddle" style="margin-right:6px;">, 
          <img src="https://github.com/user-attachments/assets/4a272ae2-dc0d-4dd4-af90-b0dd8a6556b4" alt="nove" 
       width="30" height="30" align="absmiddle" style="margin-right:6px;">, 
          <img src="https://github.com/user-attachments/assets/d4b5e6ab-8fbd-423a-a5c0-1cbf6a61dc6a" alt="dieci"
       width="30" height="30" align="absmiddle" style="margin-right:6px;"> and
          <img src="https://github.com/user-attachments/assets/c76eee08-6444-42a8-a202-006e1a064934" alt="undici"
       width="30" height="30" align="absmiddle" style="margin-right:6px;">)
</h3>

<hr>
 
If your data source is included in a list related to **prompt**, you need rename and modify the scripts **`01_prompt_NEW_DATASOURCE.R`** and **`02_itemset_NEW_DATASOURCE.R`**, located in the folders `01_prompt` and `02_itemset`, respectively.

##### Rename: 

   -  **`01_prompt_NEW_DATASOURCE.R`**: rename the file using the name of your data source.  
  For example, if your data source name is **ARS**, rename the file to `01_prompt_ARS.R`.

   -  **`02_itemset_NEW_DATASOURCE.R`**: rename the file using the name of your data source.  
  For example, if your data source name is **ARS**, rename the file to `02_itemset_ARS.R`.

##### Modify: 

  - **`01_prompt_NEW_DATASOURCE.R`**

    - **`meaning_of_survey_pregnancy`** 
 
      Add here the value of the `survey_meaning` variable (used in `SURVEY_ID`), related to the type of pregnancy outcome (if the record is associated with the **mother**).

      ![C](https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/instruction_v3/A1.png)

    - **`meaning_of_survey_pregnancy_child`**  

      Add here the value of the `survey_meaning` variable (used in `SURVEY_ID`), related to the type of pregnancy outcome (if the record is associated with the **child**).

    - **`meaning_of_visit_pregnancy`**  

      Add here the value of the `meaning_of_visit` variable (used in `VISIT_OCCURRENCE`), related to records of pregnancy.

      ![C](https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/instruction_v3/C.png)

    - **`meaning_of_relationship_child`**  

      Add here the value of the `meaning_of_relationship` variable (used in `PERSON_RELATIONSHIP`), related to mother-child linkage.

      ![C](https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/instruction_v3/D.png)

  - **`02_itemset_NEW_DATASOURCE.R`**

    - **`itemset_AVpair_pregnancy`** 
 
      Pairs (`so_source_table`, `so_source_column`) from `SURVEY_OBSERVATION` corresponding to categorical variables associated with each itemset.

      ![C](https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/instruction_v3/A2.png) <br><br> <br><br>

<br><br><br>

<h3>
  CONCEPTSET (<img src="https://github.com/user-attachments/assets/3891e9a4-5136-4aec-b34a-74be801ca8a5" alt="cinque"
       width="30" height="30" align="absmiddle" style="margin-right:6px;">, 
              <img src="https://github.com/user-attachments/assets/e18adb4c-1291-4155-92d8-bf28b55a195f" alt="sei"
       width="30" height="30" align="absmiddle" style="margin-right:6px;"> and
              <img src="https://github.com/user-attachments/assets/85934c22-ed5e-4aa7-8e1f-cad898f7754d" alt="sette"
       width="30" height="30" align="absmiddle"  style="margin-right:6px;">)
</h3>

<hr>

If your data source is included in a list related to **conceptset**, a list of diagnostic and procedures codes are included by default. <br>
-  If you don't want to add any specific code, and you have filled in only, you don't need to set any parametres: all the codes for the conceptset are already set. <br>
-  If you want to add some specific procedures codes, and you have added you data source in the parameter **datasource_with_specific_procedures**, you have to rename and modify the scripts `03_conceptsets_NEW_DATASOURCE.R`, located in the folders `03_conceptsets`, as follow: <br><br> 

##### Rename: 

   -  **`03_conceptsets_NEW_DATASOURCE.R`** file using the name of your data source.  
  For example, if your data source name is **ARS**, rename the file to **`03_conceptsets_ARS.R`**.

##### Modify: 

  - **`03_conceptsets_NEW_DATASOURCE.R`** adding in the 3-level-list **`concept_set_codes_pregnancy_datasource`** the following parameters, respectively, and the codes:
    - name of the procedures codes: the name of the conceptset you want to add, better without *space*
    - data source name: your data source name 
    - coding system: the name of the coding sistem included in the table PROCEDURES in the variable `procedure_code_vocabulary`<br>
    - codes: the codes you want to assign to the name of the procedures
 <br><br>
  For example, if your data source name is **ARS** and you want to add the procedure codes for **gestational_diabetes** in the codying system **ITA_procedures_coding_system**, rename the 3-level-list as <br>
`concept_set_codes_pregnancy_datasource[["gestational_diabetes"]][["ARS"]][["ITA_procedures_coding_system"]]`.<br> Than add the codes at the end of the list, as follow:<br>
`concept_set_codes_pregnancy_datasource[["gestational_diabetes"]][["ARS"]][["ITA_procedures_coding_system"]]<-c("90.60","91.2")`

![C](https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/instruction_v3/03_conceptsets.png)


<br><br>



## d. Run


Once all parameters have been set, save all the related files. Then, from the `to_run.R` file, select all the lines and press **Run**.

<br>



## e. Review the results

If the algorithm has run correctly, you will find the file **`HTML_pregnancy_description.html`** inside the `g_describe_HTML` folder. Open the file and check the results to verify that all tables have been processed correctly.

