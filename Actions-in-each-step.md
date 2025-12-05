# Create Dataset
## step_01_01_T2.1_create_prompt_datasets
This script reads SURVEY_ID, VISIT_OCCURRENCE_ID and PERSON_RELATIONSHIPS, filters only records related to pregnancy/child prompts, and produces tthe following three dataset: [SURVEY_ID_BR](https://docs.google.com/spreadsheets/d/1-B_9EGfZVye9RcPD6S-aDtpd6kPKDshe/edit?usp=drive_link&ouid=113139886233235557104&rtpof=true&sd=true), [VISIT_OCUURENCE_PREG](https://docs.google.com/spreadsheets/d/1ajo8mpawNOb0v2s-iutQKVA-Ux5KTHif/edit?usp=drive_link&ouid=113139886233235557104&rtpof=true&sd=true) and [itemsetdataset](https://docs.google.com/spreadsheets/d/10LzDLGPN6jDAKKsRyr5KHk0DmQL4xAQo/edit?usp=drive_link&ouid=113139886233235557104&rtpof=true&sd=true).
<br>

Tset unico 



<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>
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

The mapping between the conceptsets and the types of end is stored in the document [at this link](https://docs.google.com/spreadsheets/d/1TA1J9UGHsrbme49aP2j7CHUYd9xh1HUICPiBTyIs0s8/edit#gid=2014920389).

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