Once the script has run, many folders are created. The names of these new folders begin with "g_ " and contain all the files created during execution, including the final output, intermediate datasets and a copy of the parameters entry. 

<img src="https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/figures/g_folders.png" width="700">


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

* Descriptive tables (.csv) generated based on all the pregnancies of the CDM instance 

* Descriptive tables (.csv) generated based on the pregnancies started in selected years of the CDM instance  


<img src="https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/figures/g_exp_folders.png" width="700">

The g_export_manuscript folder contains descriptive tables of the pregnancies started in the years 2015-2019

# g_describe_HTML
The g_describe_HTML folder includes the description of the intermediate datasets and of the final cohort of pregnancies. Files in the folder provide an initial overview of the number of pregnancies, their type of end and their origin. 

<img src="https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/figures/g_desc_folders.png" width="800">