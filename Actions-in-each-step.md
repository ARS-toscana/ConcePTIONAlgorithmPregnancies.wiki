# Create Dataset
## step_01_01_T2.1_create_prompt_datasets
<br>
 
## step_01_02_T2.1_create_itemsets_datasets
<br>

## step_01_03_T2.1_create_conceptset_datasets
<br>
<br><br> 

# Create Pregnancies


## step_02_01_T2.2_create_pregnancies_from_prompts
<br>
 
## step_02_02_T2.2_create_pregnancies_from_conceptsets
<br>

In this step we associate with each record retrieved from conceptsets its start date, end date and type of end.

Type of end of pregnancy definition: 
* if concepset is **Birth_narrow**, **Preterm**, **Atterm**, **Postterm**, **Livebirth**, **procedures_end_livebirth**, then the type of end is **LB** 
* if concepset is **Stillbirth**, then the type of end is **SB**
* if concepset is **Interruption**, **procedures_termination**, **ABORTION_MEDICINES**, then the type of end is **T**
* if concepset is **Spontaneousabortion**, **procedures_spontaneous_abortion**, then the type of end is **SA**
* if concepset is **Ectopicpregnancy**, **procedures_ectopic**, then the type of end is **ECT**

for all the others concepsets the type of end is **UNK**




## step_02_03_T2.2_create_pregnancies_from_itemsets
<br>

## step_02_04_T2.2_create_pregnancies_from_EUROCAT
<br>
<br><br>

# Internal consistency
<br><br>

## step_03_01_T2.2_internal_consistency_for_prompts
<br>
 
## step_03_02_T2.2_internal_consistency_for_conceptsets
<br>

## step_03_03_T2.2_internal_consistency_for_itemsets
<br>

## step_03_04_T2.2_internal_consistency_for_EUROCAT
<br>

## step_04_01_T2.2_process_pregnancies_excluded
<br>

# Merge stream of the same person
<br><br>
 
## step_04_02_T2.3_merge_stream_of_same_person
<br>

# Reconciliation 


## step_04_03_T2.3_first_part_reconciliation
<br>

## step_05_01_T2.2_reconciliation

<br><br>

# Sample from pregnancies
<br><br>

# Create aggregated table 
<br><br>

# Pregnancies description