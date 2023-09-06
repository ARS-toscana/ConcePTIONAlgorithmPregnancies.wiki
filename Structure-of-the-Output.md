Once the script has run, many folders are created. The names of these new folders begin with "g_ " and contain all the files created during execution, including the final output, intermediate datasets and a copy of the parameters entry. 

<img src="https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/figures/g_folders.png" width="700">

# g_describe_HTML

The g_describe_HTML folder includes the description of the intermediate datasets and of the final cohort of pregnancies. To browse the results, <b>double-click the file HTML_pregnancy_description.html</b>. The file will be opened in a browser and will provide a decsriptive of D3_pregnancy_final for the DAP and the investigators to understand what it contains.

This describes the number of pregnancies, their type of end, their origin, and more details. 

<img src="https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/figures/g_desc_folders.png" width="800">

# g_export
The g_export folder contains results that can be shared with the study team, and namely:
* Files documenting the version of the program and of the parameters:
  * to_run.R
  * Meaning of survey as R object
  * Parameters of Codelists and Conceptsets, as R objects
  * Parameters of Itemsets, as R objects

* Metadata of the CDM instance:
  * CDM_SOURCE.csv
  * INSTANCE.csv
  * METADATA.csv

* Descriptive tables (.csv) generated based on all the pregnancies of the CDM instance: the description of such tables is available [at this link](https://docs.google.com/spreadsheets/d/1wB_7ASTqEHC_0ZaOTxHqtq6xTgGrM8A4K761wiED8SI/edit#gid=769586640)

* Descriptive tables (.csv) generated based on the pregnancies started in selected years of the CDM instance  


<img src="https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/figures/g_exp_folders.png" width="700">

# g_export_manuscript

The g_export_manuscript folder contains descriptive tables of the pregnancies started in the years 2015-2019, this is only used by those organizations that participate in the pregnancy manuscript of the ConcePTION project.

The description of such tables is similar to the tables described [at this link](https://docs.google.com/spreadsheets/d/1wB_7ASTqEHC_0ZaOTxHqtq6xTgGrM8A4K761wiED8SI/edit#gid=769586640), the only difference being that the time of start of pregnancies is restricted to 2015-2019.

