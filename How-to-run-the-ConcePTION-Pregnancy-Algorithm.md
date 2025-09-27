

This guide provides step-by-step instructions on how to run the Pregnancy Algorithm (PA). It is structured into five main stages, covering the process from downloading the software to reviewing the final outputs. Each stage has its own dedicated section, and you can use the quick index below to jump directly to the part you need. Following all five steps in order will ensure the algorithm is correctly set up, executed, and validated.

## Quick Index (5 steps)

1. [Download the latest release](#1-download-the-latest-release)  
2. [Set the input directory](#2-set-the-input-directory)  
3. [Configure the parameters](#3-configure-the-parameters)  
4. [Run](#4-run)  
5. [Review the results](#5-review-the-results)

---

## 1. Download the latest release

Download the latest release from the **Releases** section, as shown in the figure, and unzip it into any directory of your choice on your local machine.

<br>
<br>


![img](https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/instruction_v3/download.png) 


---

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

---

## 3. Configure the parameters
 
In the script **00_parameters_pregnancy.R**, the name of the data source must be added to the appropriate list. Adding a data source name to the following lists will "activate" the scripts that process the associated streams/sources, or will modify how the scripts process the data.

### Datasource parameters: stream/sources used  

- **datasources_with_EUROCAT**: list of data sources with the EUROCAT table  
- **datasource_with_prompt**: list of data sources with records in **SURVEY_ID** (prompt detection)  
- **datasource_with_conceptsets**: list of data sources with **CONCEPTSETS** used to detect pregnancies  
- **datasource_with_itemsets_stream_from_medical_obs**: list of data sources with **MEDICAL_OBSERVATIONS** records used to detect pregnancies (itemsets)  
- **datasource_with_visit_occurrence_prompt**: list of data sources with **VISIT_OCCURRENCE** records used for pregnancy detection (prompt)  
- **datasource_with_procedures**: list of data sources with **PROCEDURES** used to detect pregnancies (conceptset)  
- **datasource_with_person_rel_table**: list of data sources with **PERSON_RELATIONSHIP** table used for pregnancy detection (prompt) 
- **datasource_child_birth_month_imputed**: list of data sources where the month of child birth is imputed (only for data sources with person relationship table)  
- **datasource_with_related_id_corresponding_to_child**: list of data sources where, in **PERSON_RELATIONSHIP**, `person_id` is the mother and `related_id` corresponds to the child  (only for data sources with person relationship table)  
- **datasource_with_prompt_child**: list of data sources with prompt records related to the child (instead of the mother, only for data sources with prompt)  


###### Example: adding "ARS" to the list of data sources that include the EUROCAT table
###### Before
```
datasources_with_EUROCAT <- c("other datasource name")
```
###### After:
```r
datasources_with_EUROCAT <- c("ARS", "other datasource name")
```



<p align="center">
  <img src="https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/instruction_v3/parameters.png" width="40%">
</p>




## 4. Run

---

## 5. Review the results
