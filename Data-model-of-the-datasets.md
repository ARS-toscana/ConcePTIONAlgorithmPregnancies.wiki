The Pregnancy Algorithm is composed of multiple steps. In each step, one or more datasets are required as input and one or more new datasets are produced as output. 
This page described the data models of such datasets. Datasets are divided into three groups: 

* <a href="#export_list">Final Datasets</a>
* <a href="#main_list">main datasets</a>
* <a href="#functional_list">functional datasets</a>

## <a name="export_list"></a> Final Datasets 
<ul>
<li><a href="#final1">D3_included_pregnancies</a></li>
<li><a href="#final2">D3_excluded_pregnancies</a></li>
<li><a href="#final3">D3_children_from_completed_pregnancies</a></li>
</ul>

<!--## <a name="main_list"></a> Main datasets-->
<!--## <a name="functional_list"></a> Functional datasets-->


<br>
<br>
<br>
<a name="final1"></a><hr />
<br>
<br>
<br>


### D3_included_pregnancies

**Unit of observation**: pregnancies that were completed during the period of time included in the datasource instance.

|     Variable   name              |     Description                                            |     Type             |     Vocabulary                                                                                                                                                             |     Notes                                                                                                                           |
|----------------------------------|------------------------------------------------------------|----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
|     pregnancy_id                 |     unique identifier of a pregnancy                       |     string           |     -                                                                                                                                                                      |     unit of observation.     created with this table.                                                                               |
|     person_id                    |                                                            |     as in the CDM    |     as in the CDM                                                                                                                                                          |     there may be multiple records per person                                                                                        |
|     age_at_start_of_pregnancy    |                                                            |                      |                                                                                                                                                                            |                                                                                                                                     |
|     pregnancy_start_date         |     best estimate of the date of pregnancy   start         |                      |                                                                                                                                                                            |                                                                                                                                     |
|     pregnancy_end_date           |     best estimate of the date of pregnancy   end           |                      |                                                                                                                                                                            |                                                                                                                                     |
|     meaning_start_date           |     method by which pregnancy_start_date was   obtained    |                      |     to   be decided                                                                                                                                                        |                                                                                                                                     |
|     meaning_end_date             |     method by which pregnancy_end_date was   obtained      |                      |     to   be decided                                                                                                                                                        |                                                                                                                                     |
|     type_of_pregnancy_end        |                                                            |                      |     LB = livebirth     SB = stillbirth     SA = spontaneous abortion     T = termination     MD = maternal death     UNK = unknown                                         |     LB means that there is at least a life   birth     T means that there is a medical   intervention, irrespective of the cause    |
|     TOPFA                        |                                                            |                      |     missing = not a termination     ‘unknown’ = termination for unknown   reason     ‘no’ = termination not for fetal anomaly     ‘yes’ = termination for fetal anomaly    |                                                                                                                                     |
|     multiple_pregnancy           |     Whether the pregnancy was with multiple   fetuses      |                      |     ‘yes’ = yes     ‘no’ = no     ‘UNK’ = unknown                                                                                                                          |                                                                                                                                     |
|     survey_id_1 …                |     survey identifier of the end of   pregnancy, if any    |                      |                                                                                                                                                                            |                                                                                                                                     |
|     visit_occurrence_id_1 …      |     visit occurrence of the end of pregnancy,   if any     |                      |                                                                                                                                                                            |                                                                                                                                     |

<br>
<br>
<br>
<a name="final2"></a><hr />
<br>
<br>
<br>


### D3_excluded_pregnancies

**Unit of observation**: pregnancies that were extracted but had to be discarded due to inconsistent information.

|     Variable   name              |     Description                                                      |     Type             |     Vocabulary                         |     Notes                                                |
|----------------------------------|----------------------------------------------------------------------|----------------------|----------------------------------------|----------------------------------------------------------|
|     pregnancy_id                 |     unique identifier of a pregnancy                                 |     string           |     -                                  |     unit of observation.     created with this table.    |
|     person_id                    |                                                                      |     as in the CDM    |     as in the CDM, possibly missing    |     there may be multiple records per person             |
|     age_at_start_of_pregnancy    |                                                                      |                      |                                        |                                                          |
|     reason_for_exclusion         |     classification of why this record of   pregnancy was excluded    |                      |     to   be defined                    |                                                          |
|     survey_id                    |     survey identifier of the end of   pregnancy, if any              |                      |                                        |                                                          |
|     visit_occurrence_id          |     visit occurrence of the end of pregnancy,   if any               |                      |                                        |                                                          |

<br>
<br>
<br>
<a name="final3"></a><hr />
<br>
<br>
<br>

### D3_children_from_completed_pregnancies

**Unit of observation**: children born from a pregnancy which was completed during the period of time included in the datasource instance.

|     Variable   name    |     Description                         |     Type             |     Vocabulary        |     Notes                                                                                                                                                    |
|------------------------|-----------------------------------------|----------------------|-----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
|     person_id          |     personal identifier of the child    |     as in the CDM    |     as in the CDM.    |     unit of observation                                                                                                                                      |
|     pregnancy_id       |     unique identifier of a pregnancy    |     string           |     -                 |     This is the key linking this dataset and   the dataset D3_completed_pregnancies.     There may be multiple records per   pregnancy (for twins).          |