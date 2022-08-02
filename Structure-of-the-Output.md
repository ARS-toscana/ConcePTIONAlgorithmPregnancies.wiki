Once the script has run, many folders are created. The names of these new folders begin with "g_ " and contain all the files created during execution, including the final output, intermediate datasets and a copy of the parameters entry. The next figure shows all the "g_ " folders and the contents of some of them.  

<img src="https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/figures/g_folders.png" width="700">


# g_export
The g_export folder contains:
* Program and parameters version
  * to_run.R
  * Meaning of survey 
  * Codelist (Conceptsets)
  * Parameters of Itemsets

* Metadata
  * CDM_SOURCE.csv
  * INSTANCE.csv
  * METADATA.csv

* Descriptive tables (.csv) of the complete Instance 

* Descriptive tables of selected years of Instance 


<img src="https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/figures/g_exp_folders.png" width="700">

The g_export_manuscript folder contains only descriptive tables of the years 2015-2019

# g_describe_HTML
The g_describe_HTML folder includes the description of the intermediate datasets and the final cohort of pregnancies, which can be useful for debugging purposes. Files in the folder provide an initial overview of the number of pregnancies, their type of end and their origin. 

<img src="https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/blob/documentation/figures/g_desc_folders.png" width="800">