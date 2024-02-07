The Pregnancy Algorithm is primarily designed to identify the cohort of pregnancies exeprienced in the instance of a data source, namely the list of pregnancies with their identifier (pregnancy_id), their start and their end date (pregnancy_start_date and pregnancy_end_date). The 'type of end' (type_of_pregnancy_end) is not truly designed to capture the outcome of the pregnancy, rather as a label that helps understanding the duration of the pregnancy.

However, the semantics of the information used to build the cohort can be effectively re-used to understand partially the outcome of the pregnancy, and the output datasets can be re-use to query again the data source and clarify the outcome further. We specify this in the sections below.

## Interpretation of type of end

If the type of end of a pregnancy is stillbirth (SB), spontaneous abortion (SA), elective termination (T) or ectopic-molar (ECT-MOL) this can be considered safely to be the actual end of the pregnancy. If it is unfavorable (UNF), it can be assumed that it is one of the previous end. Indeed, such labels are based on specific diagnostic codes or categorical variables associated with the pregnant person, that have been recorded consistently throughout that episode of pregnancy.

On the contrary, a pregnancy labelled as live birth (LB) may still be a multiple pregnancy where one of the fetuses was still born or experienced a miscarriage or removal: in such cases, inconsistent information is found associated with the pregnancy, and the most favorable outcome is stored in the type of end variable. 

_Until version 5.2, codes indicating 'unspecified birth' (e.g., 'Retained placenta without hemorrhage, delivered') were linked to the LB type of end by default. In cases where they coexisted with a stillborn code, the LB type of end was prioritized. This limitation will be removed in the next versions._

<!-- Until version 5.2, this may also happen when codes indicating 'unspecified birth' (for instance,  'Retained placenta without hemorrhage, delivered') coexist with a still born code. This limitation will be removed in the next versions.-->

Elective terminations (T) may also be due to malformation, but this information is not retained by the pregnancy algorithm. See section below.

The type of end 'unknown' has a different interpretation according to the data source. In many data sources there is a threshold (12 weeks or 20 weeks) after which the recording of an end of pregnancy is assumed to be granted. Also in data sources capturing all the hospitalizations of the underlying population it can be assumed that all end of pregnancies after 20 weeks of pregnancy are recorded. In such data sources, an unknown type of end must be interpreted as an early miscarriage or a termination.

A short duration of the pregnancy (distance between pregnancy_start_date and pregnancy_end_date smaller than a threshold) in a pregnancy with a LB or SB is a good indicator of pre-term birth or extreme pre-term birth.

## Re-use of output datasets to query the data source

The output datasets of the PA are three


1) D3_survey_and_visit_ids: this dataset contains all the identifiers of surveys and of visits that were used to accrue the data used by the pregnancy algorithm, and they are stored alongside the pregnancy identifier. The pregnancy identifier (pregnancy_id) can be therefore linked back to all the records in SURVEY_ID and SURVEY_OBSERVATIONS using survey_id, and to VISIT_OCCURRENCE, EVENTS, PROCEDURES using visit_occurrence_id. In such records there may be multiple categorical variables of interest, or multiple codes, that can be further processed to obtain variables of interest for the study, such as a recording of a malformation code in a birth registry.

2) D3_pregnancy_final: this is the main output dataset, and contains the type of end, and the personal identifier of the pregnant person (person_id) associated to the pregnancy identifier (pregnancy_id), alongside with start and end dates: this can be re-used to identify additional information on the pregnant person during the pregnancy period, that may be further processed to obtain variables of interest for the study.

3) D3_mother_child_ids: this dataset associates to the pregnancy identifier the personal identifier of the offspring(s) of the pregnancy (child_id), if any. This can be used to identify pregnancy long-term outcomes, by linking child_id with person_id in the data source instance and further process the retrieved records, to obtain variables of interest for the study.

[Back to the Table of Contents of the ConcePTION Pregnancy Algorithm wiki](https://github.com/ARS-toscana/ConcePTIONAlgorithmPregnancies/wiki)
