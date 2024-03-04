The **g_export** folder contains the _Parameters.csv_ table, which includes a description of the parameters used for the data source that ran the script:

|    | Parameter                                        | <i>name of the data source</i>|
|----|--------------------------------------------------|--------------|
| 1  | datasource_with_prompt                           | boolean (0 or 1)        |
| 2  | datasource_with_conceptsets                      | boolean (0 or 1)        |
| 3  | datasources_EUROCAT                              | boolean (0 or 1)     |
| 4  | datasource_with_itemsets_stream_from_medical_obs | boolean (0 or 1)    |
| 5  | datasource_with_visit_occurrence_prompt          | boolean (0 or 1) |
| 6  | datasource_with_person_rel_table                 | boolean (0 or 1)     |
| 7  | datasource_with_procedures                       | boolean (0 or 1)  |
| 8  | datasource_that_does_not_modify_PROMPT           | boolean (0 or 1) |
| 9  | datasource_with_prompt_child                     | boolean (0 or 1) |
| 10 | datasource_with_related_id_correspondig_to_child | boolean (0 or 1) |
| 11 | datasources_that_do_not_use_prediction_on_red    | boolean (0 or 1) |
| 12 | datasources_that_end_red_pregnancies             | boolean (0 or 1) |
| 13 | maxgap                                           | int (fixed: 28)   |
| 14 | maxgap_specific_meanings                         | int (range: 0-300)        |
| 15 | list_of_meanings_with_specific_maxgap            | string       |
| 16 | gap_allowed_red_record                           | int (default = 56) |
| 17 | max_gestage_yellow_no_LB                         | int (range: 0-300)        |



### Description

* **1) datasource_with_prompt**: the data sources where this boolean is 1 have records of SURVEY_ID that can be used to detect pregnacies (prompt)

* **2) datasource_with_conceptset**: the data sources where this boolean is 1 have records of pregnancies retrieved by diagnostic codes

* **3) datasources_EUROCAT**: the data sources where this boolean is 1 have the EUROCAT table

* **4) datasource_with_itemsets_stream_from_medical_obs**: the data sources where this boolean is 1 have records of MEDICAL_OBSERVATIONS that can be used to detect pregnacies (itemsets)

* **5) datasource_with_visit_occurrence_prompt**: the data sources where this boolean is 1 have records of VISIT_OCCURENCE that can be used to detect pregnancies (prompt) 

* **6) datasource_with_person_rel_table**: the data sources where this boolean is 1 have the _PERSON_RELATIONSHIP_ table incorporated in the algorithm

* **7) datasource_with_procedures**: the data sources where this boolean is 1  have records of PROCEDURES that can be used to detect pregnancies (conceptset)

* **8) datasource_that_does_not_modify_PROMPT**: in the data sources where this boolean is 1 dates retrieved from prompts are never modified

* **9) datasource_with_prompt_child**: the data sources where this boolean is 1 have records in SURVEY_ID/SURVEY_OBSERVATION whose person_id is the child and not the mother

* **10) datasource_with_related_id_correspondig_to_child**: the data sources where this boolean is 1 have records in SURVEY_ID/SURVEY_OBSERVATION that are related to the child, and in PERSON_RELATIONSHIP the person_id is related to the mother, and the related_id corresponds to the child





* **11) datasources_that_do_not_use_prediction_on_red**:  the data sources where this boolean is 1 do not use the predictive model

* **12) datasources_that_end_red_pregnancies**:  in the data sources where this boolean is 1 the end date of the red pregnancies is the most recent record date

* **13) maxgap**: indicates the period after (or before) a pregnancy in which pregnancy are implausible, it is set at 28 days

* **14) maxgap_specific_meanings**: indicates the period after (or before) a pregnancy in which pregnancy are implausible for record with specific meaning

* **15) list_of_meanings_with_specific_maxgap**: list of meanings with specific max_gap

* **16) gap_allowed_red_record**:  indicates the maximum time that can elapse between pregnancy records of the same pregnancy that do not contain start or end information, set according to DAPs, default is 56 days

* **17) max_gestage_yellow_no_LB**: maximum gestational age for yellow non-LB pregnancies





