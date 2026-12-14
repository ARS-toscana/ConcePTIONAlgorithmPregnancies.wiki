<!-- The instructions to verify the pregnancy algorithm on a stratified sample of the output are available at this [link](https://docs.google.com/document/d/1lBT_8wwEWTrsQXnoWXEL5fCeuhHupEqc5q7NTf4Ue54/edit#) -->

Once the pregnancy script is over, you will find in `g_verification` a csv file named _sample_for_pregnancies_anonDATE_TIME.csv_<br>
Open it in a spreadsheet and save the file in the same folder with name _sample_from_pregnancies_verification.csv_, in csv format <br> The file has the data model displayed below.
Please use the information of all the records of the same pregnancy to fill out the variables “Judgements that you need to provide”:
<br>

* pregnancy_start_date_correct
* pregnancy_start_date_difference
* pregnancy_end_date_correct
* pregnancy_end_date_difference
* type_of pregnancy_end_correct
* records_belong_to_multiple_pregnancies
* comments
<br>
See in the table below the dictionary of such variables.
<br>
<br>
Once you have provided the judgements, if there are any points you would like to discuss, please contact Taylor at brown@vac4eu.org so that she can add them to the agenda for the ConcePTION Pregnancy Algorithm Desk meetings, which take place every two weeks on Monday at 3 pm.

### Pregnancy verification data model <br>

<table>
<thead>
<tr>
<th style="text-align:left">Variable</th>
<th style="text-align:left">Description</th>
<th style="text-align:left">Dictionary / Allowed values</th>
<th style="text-align:left">Notes</th>
</tr>
</thead>
<tbody>

<tr>
<td><code>preg_id</code></td>
<td>Identifier of the pregnancy. All rows belonging to the same pregnancy share the same identifier.</td>
<td>Character</td>
<td>Multiple rows per pregnancy</td>
</tr>

<tr>
<td><code>person_id</code></td>
<td>Identifier of the person. All rows belonging to the same person share the same identifier.</td>
<td>Character</td>
<td>Multiple rows per person</td>
</tr>

<tr>
<td><code>survey_id</code></td>
<td>Identifier of the survey</td>
<td>Character</td>
<td></td>
</tr>

<tr>
<td><code>visit_occurence_id</code></td>
<td>Identifier of the visit</td>
<td>Character</td>
<td></td>
</tr>

<tr>
<td><code>child_id</code></td>
<td>Identifier of child</td>
<td>Character</td>
<td></td>
</tr>

<tr>
<td><code>n</code></td>
<td></td>
<td>Numeric</td>
<td></td>
</tr>

<tr>
<td colspan="4"><strong> 💻 VARIABLES CREATED BY THE ALGORITHM</strong></td>
</tr>

<tr>
<td><code>pregnancy_start_date</code></td>
<td>Start date of the pregnancy created by the algorithm. Used as anchor; all other dates are differences from this date.</td>
<td>= 0 </td>
<td>Only first record per pregnancy is non-missing</td>
</tr>

<tr>
<td><code>pregnancy_end_date</code></td>
<td>End date of the pregnancy created by the algorithm (difference from pregnancy_start_date)</td>
<td>Numeric</td>
<td>Only first record per pregnancy is non-missing</td>
</tr>

<tr>
<td><code>type_of_pregnancy_end</code></td>
<td>Type of pregnancy outcome created by the algorithm.</td>
<td>
LB = livebirth <br>
SB = stillbirth <br>
SA = spontaneous abortion <br>
T = termination <br>
ECT-MOL = ectopic or molar pregnancy <br>
UNK = unknown <br>
UNF = other non-live birth <br>
ONGOING = pregnancy was ongoing at the time of CDM instance creation <br>
</td>
<td>Only first record per pregnancy is non-missing</td>
</tr>

<tr>
<td colspan="4"><strong> 🕵️ JUDGEMENTS THAT YOU NEED TO PROVIDE </strong></td>
</tr>

<tr>
<td><code>pregnancy_start_date_correct</code></td>
<td>To be compiled by you</td>
<td>Y = correct<br>N = incorrect<br>UNK = cannot assess</td>
<td>Only the first record of each pregnancy must be filled out</td>
</tr>

<tr>
<td><code>pregnancy_start_date_difference</code></td>
<td>To be compiled by you, if previous == N</td>
<td>1 = &lt;5 days before<br>2 = 5–30 days before<br>3 = 30–90 days before<br>4 = &gt;90 days before<br>5 = &lt;5 days after<br>6 = 5–30 days after<br>7 = 30–90 days after<br>8 = &gt;90 days after</td>
<td>Only the first record of each pregnancy must be filled out</td>
</tr>

<tr>
<td><code>pregnancy_end_date_correct</code></td>
<td>To be compiled by you, if previous == N</td>
<td>Y = correct<br>N = incorrect<br>UNK= cannot assess</td>
<td>Only the first record of each pregnancy must be filled out</td>
</tr>

<tr>
<td><code>pregnancy_end_date_difference</code></td>
<td>Difference between algorithm and reviewer end date (if incorrect).</td>
<td>1 = &lt;5 days before<br>2 = 5–30 days before<br>3 = 30–90 days before<br>4 = &gt;90 days before<br>5 = &lt;5 days after<br>6 = 5–30 days after<br>7 = 30–90 days after<br>8 = &gt;90 days after</td>
<td>Only the first record of each pregnancy must be filled out</td>
</tr>

<tr>
<td><code>type_of_pregnancy_end_correct</code></td>
<td> </td>
<td>Y = yes it is correct <br>N = no I would have classified it differently<br>UNK = I cannot assess whether it is correct + insufficient data to assign type of pregnancy end</td>
<td>Only the first record of each pregnancy must be filled out</td>
</tr>

<tr>
<td><code>records_belong_to_multiple_pregnancies</code></td>
<td>Mark ‘Y’ if the records listed as belonging to this pregnancy in fact identify more than one pregnancy </td>
<td>Y = yes<br>N = no<br>UNK = not applicable</td>
<td>Only the first record of each pregnancy must be filled out</td>

<tr>
<td><code>comments</code></td>
<td>Add comments on this pregnancy</td>
<td>Free text</td>
<td></td>

<tr>
<td colspan="4"><strong> 📖 ORIGIN RECORDS OF EACH PREGNANCY </strong></td>
</tr>

<tr>
<td><code>record_date</code></td>
<td>date of the record (displayed as difference from pregnancy_start_date)</td>
<td></td>
<td></td>

<tr>
<td><code>meaning</code></td>
<td>meaning of the record</td>
<td></td>
<td>

<tr>
<td><code>origin</code></td>
<td>origin table of the record</td>
<td></td>
<td></td>

<tr>
<td><code>codvar</code></td>
<td>code of the original record</td>
<td></td>
<td>only non missing if the record is from EVENTS or PROCEDURES</td>

<tr>
<td><code>codying_system</code></td>
<td>coding system of the original record</td>
<td></td>
<td>only non missing if the record is from EVENTS or PROCEDURES</td>

<tr>
<td><code>conceptset</code></td>
<td>conceptset of the original record</td>
<td></td>
<td></td>

<tr>
<td><code>source_column</code></td>
<td>source column of the original record</td>
<td></td>
<td>only non missing if the record is from SURVEY_OBSERVATIONS or MEDICAL_OBSERVATIONS</td>

<tr>
<td><code>source_value</code></td>
<td>source value of the original record</td>
<td></td>
<td>only non missing if the record is from SURVEY_OBSERVATIONS or MEDICAL_OBSERVATIONS</td>

<tr>
<td><code>itemset</code></td>
<td>itemset of the original record</td>
<td></td>
<td>only non missing if the record is from SURVEY_OBSERVATIONS or MEDICAL_OBSERVATIONS</td>

<tr>
<td><code>from_algorithm</code></td>
<td></td>
<td>Binary</td>
<td></td>

<tr>
<td><code>link</code></td>
<td></td>
<td>Numeric</td>
<td></td>

<tr>
<td><code>sample</code></td>
<td></td>
<td>Character</td>
<td></td>

<br>

