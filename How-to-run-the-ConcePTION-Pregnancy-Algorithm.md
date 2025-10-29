

This guide provides step-by-step instructions on how to run the Pregnancy Algorithm (PA). It is structured into five main stages, covering the process from downloading the software to reviewing the final outputs. Each stage has its own dedicated section, and you can use the quick index below to jump directly to the part you need. Following all five steps in order will ensure the algorithm is correctly set up, executed, and validated.

<br>

## Quick Index (5 steps)

1. [Download the latest release](#1-download-the-latest-release)  
2. [Set the input directory](#2-set-the-input-directory)  
3. [Configure the parameters](#3-configure-the-parameters)  
4. [Run](#4-run)  
5. [Review the results](#5-review-the-results)

<br>
<br>



## 1. Download the latest release

Download the latest release from the **Releases** section, as shown in the figure, and unzip it into any directory of your choice on your local machine.

<br>
<br>


![img](https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/instruction_v3/download.png) 

<br>
<br>

## 2. Set the input directory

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


<br>
<br>


<p align="center">
  <img src="https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/instruction_v3/dirinput.png" width="70%">
</p>

<br>
<br>

## 3. Configure the parameters
 
In the script **00_parameters_pregnancy.R**, located in the folder **p_parameters_pregnancy**, the name of the data source must be added to the list associates to the streams/sources that you want ot "activate". To do this you have to modify the script as follows: 


###### Example: adding "ARS" to the list of data sources that include the EUROCAT table
###### Before
```
datasources_with_EUROCAT <- c("other_datasource_name")
```
###### After:
```r
datasources_with_EUROCAT <- c("ARS", "other_datasource_name")
```

<br>
<br>


These are all the possible streams/sources that can be "activated":

1. **datasources_with_EUROCAT**: list of data sources with the EUROCAT table  
2. **datasource_with_prompt**: list of data sources with records in **SURVEY_ID** (prompt detection)  
3. **datasource_with_conceptsets**: list of data sources with **CONCEPTSETS** used to detect pregnancies  
4. **datasource_with_itemsets_stream_from_medical_obs**: list of data sources with **MEDICAL_OBSERVATIONS** records used to detect pregnancies (itemsets)  
5. **datasource_with_visit_occurrence_prompt**: list of data sources with **VISIT_OCCURRENCE** records used for pregnancy detection (prompt)  
6. **datasource_with_procedures**: list of data sources with **PROCEDURES** used to detect pregnancies (conceptset)  
7. **datasource_with_person_rel_table**: list of data sources with **PERSON_RELATIONSHIP** table used for pregnancy detection (prompt) 
8. **datasource_child_birth_month_imputed**: list of data sources where the month of child birth is imputed (only for data sources with person relationship table)  
9. **datasource_with_related_id_corresponding_to_child**: list of data sources where, in **PERSON_RELATIONSHIP**, `person_id` is the mother and `related_id` corresponds to the child  (only for data sources with person relationship table)  
10. **datasource_with_prompt_child**: list of data sources with prompt records related to the child (instead of the mother, only for data sources with prompt)  



The figure below shows the file you need to modify, according to the list where your data source is included.


<br>
<br>

<p align="center">
  <img src="https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/instruction_v3/parameters.png" width="60%">
</p>

<br>
<br>

More specifically, follow the instructions below.
#### EUROCAT (1) 
If your data source is **EUROCAT** you don't need to set any parametres.

#### PROMPT (2, 5 and 7)
If your data source is included in a list related to **prompt**, you need rename and modify the scripts **`01_prompt_NEW_DATASOURCE.R`** and **`02_itemset_NEW_DATASOURCE.R`**, located in the folders `01_prompt` and `02_itemset` respectively.

- Rename: 

   -  **Prompt**: rename the file `01_prompt_NEW_DATASOURCE.R` using the name of your data source.  
  For example, if your data source name is **ARS**, rename the file to `01_prompt_ARS.R`.

   -  **Itemsets**: rename the file `02_itemset_NEW_DATASOURCE.R` using the name of your data source.  
  For example, if your data source name is **ARS**, rename the file to `02_itemset_ARS.R`.

- Modify: 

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


<br>


<p align="center">
  <img src="https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/instruction_v3/A2.png" width="70%">
</p>

<br>


<br>

### ITEMSETS (4)

If your data source is included in a list related to **itemsets**, you need rename and modify the script **`02_itemset_NEW_DATASOURCE.R`**, located in the folder `02_itemset`. 

- Rename: 

   -  **Itemsets**: rename the file `02_itemset_NEW_DATASOURCE.R` using the name of your data source.  
  For example, if your data source name is **ARS**, rename the file to `02_itemset_ARS.R`.

- Modify: 

  - **`02_itemset_NEW_DATASOURCE.R`**

    - **`meaning_of_survey_pregnancy`**  
  Add here the value of the `survey_meaning` variable (used in `SURVEY_ID`), related to the type of pregnancy outcome (if the record is associated with the **mother**).

    - **`itemsetMED_AVpair_pregnancy`**  
  Pairs (`mo_source_table`, `mo_source_column`) from `MEDICAL_OBSERVATION` corresponding to categorical variables associated with itemsets.

      ![C](https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/instruction_v3/B.png)

    - **`dictonary_of_itemset_PregnancyTest`**  
  Dictionary of the variable `PregnancyTest` that corresponds to a positive test result.


<br>




<br>
<br>

### C.

If your datasource is included in the **datasource_with_visit_occurrence_prompt** list in `00_parameters_pregnancy` fill in the following parameters in `01_prompt_datasource.R`:


<br>
<br>

### D.

If your datasource is included in the **datasource_with_person_rel_table** list in `00_parameters_pregnancy` fill in the following parameters in `01_prompt_datasource.R`:


- **`meaning_of_relationship_child`**  
  Add here the value of the `meaning_of_relationship` variable (used in `PERSON_RELATIONSHIP`), related to mother-child linkage.

<br>



<p align="center">
  <img src="https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/instruction_v3/D.png" width="70%">
</p>
<br>
<br>





## 4. Run


Once all parameters have been set, save all the related files. Then, from the `to_run.R` file, select all the lines and press **Run**.

<br>
<br>



## 5. Review the results

If the algorithm has run correctly, you will find the file **`HTML_pregnancy_description.html`** inside the `g_describe_HTML` folder. Open the file and check the results to verify that all tables have been processed correctly.

