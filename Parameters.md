|    | datasources                                      | DAP          |
|----|--------------------------------------------------|--------------|
| 1  | datasource_with_prompt                           | 0-1          |
| 2  | datasource_with_conceptsets                      | 0-1          |
| 3  | datasources_EUROCAT                              | 0-1          |
| 4  | datasource_with_itemsets_stream_from_medical_obs | 0-1          |
| 5  | datasource_with_visit_occurrence_prompt          | 0-1          |
| 6  | datasource_with_person_rel_table                 | 0-1          |
| 7  | datasource_with_procedures                       | 0-1          |
| 8  | datasource_that_does_not_modify_PROMPT           | 0-1          |
| 9  | datasource_with_prompt_child                     | 0-1          |
| 10  | datasource_with_related_id_correspondig_to_child | 0-1          |
| 11 | datasources_that_do_not_use_prediction_on_red    | 0-1          |
| 12 | datasources_that_end_red_pregnancies             | 0-1          |
| 13 | datasources_with_specific_algorithms             | 0-1          |
| 14 | datasources_with_subpopulations                  | 0-1          |
| 15 | maxgap                                           | 28 (fixed)   |
| 16 | maxgap_specific_meanings                         | 0-300        |
| 17 | list_of_meanings_with_specific_maxgap            | string       |
| 18 | gap_allowed_red_record                           | 56 (default) |
| 19 | max_gestage_yellow_no_LB                         | 0-300        |


* **datasource_with_prompt**: the data sources present in this list  have records of SURVEY_ID that can be used to detect pregnacies (prompt)

* **datasource_with_conceptset**: the data sources present in this list  have records of pregnancies retrieved by diagnostic codes

* **datasources_EUROCAT**: the data sources present in this list have the EUROCAT table

* **datasource_with_itemsets_stream_from_medical_obs**: the data sources present in this list have records of MEDICAL_OBSERVATIONS that can be used to detect pregnacies (itemsets)

* **datasource_with_visit_occurrence_prompt**: the data sources present in this list have records of VISIT_OCCURENCE that can be used to detect pregnancies (prompt) 

* **datasource_with_procedures**: the data sources present in this list have records of PROCEDURES that can be used to detect pregnancies (conceptset)

* **datasource_with_prompt_child**: the data sources present in this list have records in SURVEY_ID/SURVEY_OBSERVATION that are related to the child (intead of the mother)

* **datasource_with_related_id_correspondig_to_child**: the data sources present in this list have records in SURVEY_ID/SURVEY_OBSERVATION that are related to the child, and in PERSON_RELATIONSHIP the person_id is related to the mother, and the related_id corresponds to the child










* **datasource_that_does_not_modify_PROMPT**: the data sources present in this list want to prevent dates retrieved from prompts from being modified.

* **meaning_start_not_implying_pregnancy**: meaning that by themselves do not imply the existence of pregnancy