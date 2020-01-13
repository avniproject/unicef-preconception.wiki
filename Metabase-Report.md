# Reports

**1.** [Analysis of Pregnancy Outcome](https://github.com/OpenCHS/unicef-preconception/wiki/Metabase-Report#analysis-of-pregnancy-outcome)

**2.** [Analysis of Monthly Monitoring](https://github.com/OpenCHS/unicef-preconception/wiki/Metabase-Report#analysis-of-monthly-monitoring)

**3.** [Baseline and Visit 1 Analysis](https://github.com/OpenCHS/unicef-preconception/wiki/Metabase-Report/#baseline-and-visit1-analysis)

**4.** [List of Pregnant women with EDD(Outcome not reported)](https://github.com/OpenCHS/unicef-preconception/wiki/Metabase-Report#list-of-pregnant-women-with-eddoutcome-not-reported)

**5.** [Line list of women with Outcome- for followup](https://github.com/OpenCHS/unicef-preconception/wiki/Metabase-Report#line-list-of-women-with-outcome--for-followup)

**6.** [Line list of women with RTI/STI Status](https://github.com/OpenCHS/unicef-preconception/wiki/Metabase-Report#line-list-of-women-with-rtisti)

**7.** [Pregnant Woman Report](https://github.com/OpenCHS/unicef-preconception/wiki/Metabase-Report#pregnant-woman-report)

## Analysis of Pregnancy Outcome

**Criteria / Logic for data**

The logic for each indicator is mentioned in the table below;

**Title of Report in Metabase:** 
[Analysis of Pregnancy Outcome](https://reporting.openchs.org/question/455)

**Columns (along with logic for columns except the basic ones):**

|Indicators|Description|
|:--------|-----|
|Total Outcome Reported|Total Outcome reported in the system in a selected time range|
|Abortion Count|Count Number of Outcome reported as Abortion from Outcome visit encounter|
|Abortion %|(count of abortion/Count of abortion +Still birth + Live birth)*100|
|Spontaneous Abortions|Count Number of Outcome reported as Spontaneous Abortion in outcome visit encounter|
|Spontaneous Abortions %|(count of Spontaneous abortion/Count of abortion)*100|
|Induced Abortions|Count Number of Outcome reported as Induced Abortion in outcome visit encounter|
|Induced Abortions %|(count of induced abortion/Count of abortion)*100|
|Still Birth|Count Number of Outcome reported as StillBirth from Outcome visit encounter|
|Still Birth %|(count of Stillbirth/Count of abortion +Still birth + Live birth)*100|
|Still birth with congenital anomalies|Count Number of Outcome reported as StillBirth with Congenital Anomalies from Outcome visit encounter|
|Still birth with congenital anomalies %|(count of Still Birth with congenital anomalies/Count of Stillbirth)*100|
|Still birth without congenital anomalies|Count Number of Outcome reported as StillBirth without Congenital Anomalies from Outcome visit encounter|
|Still birth without congenital anomalies %|(count of Still Birth without congenital anomalies/Count of Stillbirth)*100|
|Live Birth|Count Number of Outcome reported as Abortion from Outcome visit encounter|
|Live Birth %|(count of live birth/Count of abortion +Still birth + Live birth)*100|
|Neonatal Deaths|Count Number of Outcome reported as Neonatal death from Outcome visit encounter|
|Neonatal Deaths %|(count of neonatal death / Count of live birth )*100|
|Early Neonatal Death(0-6 days)|Count Number of Outcome reported as early Neonatal from Outcome visit encounter|
|Early Neonatal Death(0-6 days) %|(count of early neonatal death / Count of neonatal death)*100|
|Late Neonatal Death(7-27 days)|Count Number of Outcome reported as late Neonatal from Outcome visit encounter|
|Late Neonatal Death(7-27 days) %|(count of late neonatal death / Count of neonatal death )*100|
|Live Birth with Birth weight <2000 gms|Count if Birth weight is <2000gms|
|Live Birth with Birth weight <2000 gms %|(count of birthweight <2000 gm  / total number of cases with birth weight mentioned )*100|
|Live Birth with Birth weight 2000-2499 gm|Count if birthweight is between 2000-2499 gms|
|Live Birth with Birth weight 2000-2499 gm %|(count of birthweight 2000-2499 gm  / total number of cases with birth weight mentioned )*100|
|Live Birth with Birth weight 2500-3500 gm|Count if birthweight is between 2500-3500 gms|
|Live Birth with Birth weight 2500-3500 gm %|(count of birthweight 2500-3500 gm  / total number of cases with birth weight mentioned )*100|
|Live Birth With Birth weight >3500 gm|Count if Birth weight is > 3500 gms|
|Live Birth With Birth weight >3500 gm %|(count of birthweight >3500 gm  / total number of cases with birth weight mentioned )*100|
|Live Birth with the length <45 cm|Count if birth length is < 45 cms|
|Live Birth with the length <45 cm %|(count of birth length <45 cms  / total number of cases with birth length mentioned )*100|
|Live Birth with length 45-50 cm|Count if the birth length between 45-50 cms|
|Live Birth with length 45-50 cm %|(count of birth length 45-50  cms  / total number of cases with birth length mentioned )*100|
|Live Birth with the length >50 cm|Count if birth length > 50 cms|
|Live Birth with the length >50 cm %|(count of birth length > 50  cms  / total number of cases with birth length mentioned )*100|
|Gestational Age <7 months|Count if Gestational Age <7 Months|
|Gestational Age <7 months %|(count of gestational < 7  month  / total number of cases with gestational age mentioned )*100|
|Gestational Age 7.00-7.99 months|Count if gestational age is between 7.00-7.99 months|
|Gestational Age 7.00-7.99 months %|(count of gestational 7.00-7.99 month  / total number of cases with gestational age mentioned )*100|
|Gestational Age (8.00-8.99 months)|Count if gestational age is between 8.00-8.99 months|
|Gestational Age (8.00-8.99 months) %|(count of gestational 8.00-8.99 month  / total number of cases with gestational age mentioned )*100|
|Gestational Age at term (9.00 - 9.99 months)|Count if gestational age is between 9.00-9.99 months|
|Gestational Age at term (9.00 - 9.99 months) %|(count of gestational 9.00 - 9.99 month  / total number of cases with gestational age mentioned )*100|
|Gestational Age post-term (>9.99 months)|Count if gestational age is >9.99 months|
|Gestational Age post-term (>9.99 months) %|(count of gestational > 9.99 month  / total number of cases with gestational age mentioned )*100|
|Conginital Anamolies in Live Birth|Count Number of Outcome reported as live birth with Congenital Anomalies from Outcome visit encounter|
|Conginital Anamolies in Live Birth %|(Count of Congenital Anomalies/ Count of Live birth)*100|

**Filters:**

Start and End Date: The data can be filtered between two selected date in the filter. (This filter is mandatory to get the data)

##### NOTE: 

- Total of Live Birth, Still Birth and Abortion might not match to Total Outcome reported. Because in the case of twins we are considering it as 2 LBs but one outcome reported.

## Analysis Of Monthly Monitoring

**Criteria / Logic for data**

The logic for each column is mentioned in the table below;

**Title of Report in Metabase:** 

[Analysis of Monthly Monitoring](https://reporting.openchs.org/question/460)

**Columns (along with logic for columns except the basic ones):**

|Column|Description|
|:--------|-----|
|Followup-Months|Name of Visit eg: Baseline, Visit 1, Visit 2, Visit 3 etc.|
|Visit Expected|Total women expected for visit `(n-1)` - Total Number of UPT positive in visit `(n-1)`|
|Total Visit/FOllowup Done|Total Number of women visited For visit `n`|
|UPT Positive|Count UPT positive as Yes in Visit `n`|
|UPT Negative|Count UPT positive as No in Visit `n`|
|Loss to follow-up|Visit 'n' expected - Total Number of visit `n` completed|
|BMI Group <16.0|Count BMI < 16.00 in Visit `n`|
|BMI Group 16.01 - 18.49|Count BMI  16.00 - 18.49  in visit `n`|
|BMI Group 18.50 - 22.99|Count BMI  18.50 - 22.99 in visit `n`|
|BMI Group 23.00 - 24.99|Count BMI  23.00 - 24.99 in visit `n`|
|BMI Group 25.00 - 29.99|Count BMI  25.00 - 29.99 in visit `n`|
|BMI Group ≥ 30.00|Count BMI  >= 30.00 in visit `n`|
|BMI Missing Data|count data where BMI is not mentioned for that visit i.e. visit `n`|
|HB Group < 8|Count HB< 8.00 in visit `n`|
|HB Group 8 - 10.99|Count HB  8.00 - 10.99  in visit `n`|
|HB Group 11 - 11.99|Count HB  11.00 - 11.99 in visit `n`|
|HB Group ≥ 12|Count HB  >=12 in visit `n`|
|HB Missing data|count data where HB is not mentioned in visit `n`|

* `n` = number of visit.

**Filters:**

Block: Filter the numbers by Block

PHC: FIlter the numbers by PHC

Subcenter: Filter the numbers by Sub center

**Line List Link:** There are links provided for each indicator. when user click on that link it takes the user to the line list of that indicator.

## Baseline and Visit1 Analysis

**Criteria / Logic for data**

The logic for each indicator is mentioned in the table below;

**Title of Report in Metabase:** 
[Baseline and Visit 1 Analysis](https://reporting.openchs.org/question/458)

**Columns (along with logic for columns except the basic ones):**

|Indicator|Logic for Numbers|Logic for %|
|:--------|:-----:|:------|
|Total Women in Baseline|Count total number of Baseline encounter|NA|
|Total Women in Visit 1|Count total number of Visit encounter|(Count total number of women in visit 1 / Count total number of Baseline encounter)*100|
|Age group < 20|Count total number of women less than age of 20 years from registration form|(Count age < 20  / Count of total number cases with age mentioned)*100|
|Age group 20 - 24|Count total number of women with the age of 20-24 years from registration form|(Count age  20-24  / Count of total number cases with age mentioned)*100|
|Age group 25 - 29|Count total number of women with the age of 25-29 years from registration form|(Count age  25-29  / Count of total number cases with age mentioned)*100|
|Age group 30 - 34|Count total number of women with the age of 30-34 years from registration form|(Count age  30-34  / Count of total number cases with age mentioned)*100|
|Age group 35 - 39|Count total number of women with the age of 35-39 years from registration form|(Count age  35-39  / Count of total number cases with age mentioned)*100|
|Age group 40 - 45|Count total number of women with the age of 40-45 years from registration form|(Count age  40-45  / Count of total number cases with age mentioned)*100|
|Tobacco Consumption - Yes|Count all the cases from Baseline where Tobacco Consumption = YES|(Count total number Tobacco consuption Yes / Count of total enrolled women)*100|
|Tobacco Consumption - No|Count all the cases from Baseline where Tobacco Consumption = NO|(Count total number Tobacco consuption No / Count of total enrolled women)*100|
|Missing data (Tobacco Consumption)|Count all the cases from Baseline where Tobacco Consumption is not answered|(Count total number Tobacco consuption missing entry / Count of total enrolled women)*100|
|Alcohol consumption - Yes|Count all the cases from Baseline where Alcohol Consumption = YES|(Count total number Alcohol consuption Yes / Count of total enrolled women)*100|
|Alcohol consumption - No|Count all the cases from Baseline where Alcohol Consumption = NO|(Count total number Alcohol consuption No / Count of total enrolled women)*100|
|Missing data (Alcohol Consumption)|Count all the cases from Baseline where Alcohol Consumption is not answered|(Count total number Alcohol consuption missing entry / Count of total enrolled women)*100|
|Negative Blood Group - Yes|Count all the cases from Visit 1 where Blood group of woman is negative|(Count total number women with Negative blood group Yes / Count of total enrolled women)*100|
|Negative Blood Group - No|Count all the cases from Visit 1 where Blood group of woman is Positive|(Count total number women with Negative blood group No / Count of total enrolled women)*100|
|Missing data (Blood Group)|Count all the cases from Visit 1 where Blood group is not answered|(Count total number women with Missing Negative blood data / Count of total enrolled women)*100|
|Hypertension  - Yes|Count all the cases from Visit 1 where answer of `Is woman suffering from Hypertension (Diagnosed by MO)`= YES |(Count total number women with Hypertension Yes / Count of total enrolled women)*100|
|Hypertension  - No|Count all the cases from Visit 1 where answer of `Is woman suffering from Hypertension (Diagnosed by MO)`= NO OR BP<120/80|(Count total number women with Hypertension No / Count of total enrolled women)*100|
|Missing data|Count all the cases from Visit 1 where `Is woman suffering from Hypertension?(Diagnosed by MO)` is not answered|(Count total number women with Missing Hypertension data / Count of total enrolled women)*100|
|Diabetes - Yes|Count all the cases from Visit 1 where "Blood Sugar Level (BSL)-Oral Glucose Tolerance  (OGT) Test" = Yes|(Count total number women with Diabetes Yes / Count of total enrolled women)*100|
|Diabetes - No|Count all the cases from Visit 1 where "Blood Sugar Level (BSL)-Oral Glucose Tolerance  (OGT) Test" = NO|(Count total number women with Diabetes No / Count of total enrolled women)*100|
|Diabetes - Missing Data|Count all the cases from Visit 1 where "Blood Sugar Level (BSL)-Oral Glucose Tolerance  (OGT) Test" = Don't Know|(Count total number women with Missing Diabetes data / Count of total enrolled women)*100|
|Sickle cell anaemia - Yes|Count all the cases from Visit 1 where "Sickle cell anaemia- electrophoresis" = Positive|(Count total number women with Sickle Cell Anemia Yes / Count of total enrolled women)*100|
|Sickle cell anaemia - No|Count all the cases from Visit 1 where "Sickle cell anaemia- electrophoresis" = Negative or "Sickle cell anemia = Positive or Negative"|(Count total number women with Sickle Cell Anemia No / Count of total enrolled women)*100|
|Sickle cell anaemia - Missing data|Count all the cases from Visit 1 where "Sickle cell anaemia- electrophoresis" = Don't Know or "Sickle cell anemia = Don't Know" |(Count total number women with Missing Sickle Cell Anemia data / Count of total enrolled women)*100|
|HIV - Yes|Count all the cases from Visit 1 where HIV = YES|(Count total number women with HIV Yes / Count of total enrolled women)*100|
|HIV - No|Count all the cases from Visit 1 where HIV = NO|(Count total number women with HIV No / Count of total enrolled women)*100|
|HIV -Missing Data|Count all the cases from Visit 1 where HIV = Don't Know|(Count total number women with Missing HIV data / Count of total enrolled women)*100|
|VDRL - Yes|Count all the cases from visit 1 where "Venereal Disease Research Laboratory test (VDRL)" = YES|(Count total number women with VDRL Yes / Count of total enrolled women)*100|
|VDRL - No|Count all the cases from visit 1 where "Venereal Disease Research Laboratory test (VDRL)" = NO|(Count total number women with VDRL No / Count of total enrolled women)*100|
|VDRL - Missing Data|Count all the cases from visit 1 where "Venereal Disease Research Laboratory test (VDRL)" = Don't Know |(Count total number women with Missing VDRL data / Count of total enrolled women)*100|
|RTI/STI - Yes|Count all the cases from Visit 1 where "RTI symptoms" = YES|(Count total number women with RTI/STI Yes / Count of total enrolled women)*100|
|RTI/STI - No|Count all the cases from Visit 1 where "RTI symptoms" = NO|(Count total number women with RTI/STI No / Count of total enrolled women)*100|
|Missing Data|Count all the cases from Visit 1 where "RTI symptoms" is not answered|(Count total number women with Missing RTI/STI data / Count of total enrolled women)*100|
|TSH - <5.00|Count all the cases from Visit 1 where "Thyroid-stimulating hormone (TSH)" < 5.00|(Count total number women with TSH < 5.00 / Count of total enrolled women)*100|
|TSH - 5.00-10.00|Count all the cases from Visit 1 where "Thyroid-stimulating hormone (TSH)" between 5.00 and 10.00|(Count total number women with TSH 5.00 - 10.00 / Count of total enrolled women)*100|
|TSH - >10.00|Count all the cases from Visit 1 where "Thyroid-stimulating hormone (TSH)" > 10.00|(Count total number women with TSH > 10.00 / Count of total enrolled women)*100|
|Missing data (TSH)|Count all the cases from Visit 1 where "Thyroid-stimulating hormone (TSH)" is not answered|(Count total number women with Missing TSH data / Count of total enrolled women)*100|
|Other illness - Yes|Count all the cases from Visit 1 where "Any other illness" = YES|(Count Other illness Yes / Count of total enrolled women)*100|
|Other illness - No|Count all the cases from Visit 1 where "Any other illness" = NO|(Count Other illness No / Count of total enrolled women)*100|
|Missing Data (Other illness)|Count all the cases from Visit 1 where "Any other illness" is not answered|(Count Other illness Missing Data Other illness / Count of total enrolled women)*100|
|Calorie intake - <50.00% RDA|Count all the cases from Baseline where Calorie % RDA < 50%|(Count total number women with Calorie intake < 50.00% / Count of total enrolled women)*100|
|Calorie intake - (50.00-59.99)% RDA|Count all the cases from Baseline where Calorie % RDA  (50-59)%|(Count total number women with Calorie intake  50.00 - 59.99% / Count of total enrolled women)*100|
|Calorie intake - (60.00-69.99)% RDA|Count all the cases from Baseline where Calorie % RDA  (60-69)%|(Count total number women with Calorie intake  60.00 - 69.99% / Count of total enrolled women)*100|
|Calorie intake - 70.00-100.00% RDA|"Count all the cases from Baseline where Calorie % RDA between 70-100%|(Count total number women with Calorie intake  70.00 - 100.00% / Count of total enrolled women)*100|
|Calorie intake - >100.00% RDA|Count all the cases from Baseline where Calorie % RDA > 100%|(Count total number women with Calorie intake  > 100.00% / Count of total enrolled women)*100|
|Missing data (Calorie Intake)|Count all the cases from Baseline where Calorie % RDA is not answered|(Count total number women with missing Calorie intake  data / Count of total enrolled women)*100|
|Protein intake - <50.00% RDA|Count all the cases from Baseline where Protein % RDA < 50%|(Count total number women with Protein intake  < 50.00 -% / Count of total enrolled women)*100|
|Protein intake - (50.00-59.99)% RDA|Count all the cases from Baseline where Protein % RDA (50-59)%|(Count total number women with Protein intake  50.00 - 59.99% / Count of total enrolled women)*100|
|Protein intake - (60.00-69.99)% RDA|Count all the cases from Baseline where Protein % RDA (60-69)%|(Count total number women with Protein intake  60.00 - 69.99% / Count of total enrolled women)*100|
|Protein intake - 7.00-100.00% RDA|"Count all the cases from Baseline where Protein % RDA between 70-100%|(Count total number women with Protein intake  70.00 - 100.00% / Count of total enrolled women)*100|
|Protein intake - >100.00% RDA|Count all the cases from Baseline where Protein % RDA > 100%|(Count total number women with Protein intake  > 100.00% / Count of total enrolled women)*100|
|Missing data (Protein Intake)|Count all the cases from Baseline where Protein % RDA is not answered|(Count total number women with missing Protein intake  data / Count of total enrolled women)*100|

**Filters:**

Block: The numbers and % can be seen per block applying the filter.

PHC: The numbers and % can be seen per PHC applying the filter.

**Line List Link:** There are links provided for each indicator. when user click on that link it takes the user to the line list of that indicator.

## List of Pregnant women with EDD(Outcome not reported)

**Criteria / Logic for data:**

This report shows the data/line list of Women with EDD in past and Outcome is not reported yet. This report provides a date filter on EDD. For eg: if User selects an EDD date `25-09-2019` then it will show the list of women with EDD before `25-09-2019` and Outcome is not reported.

**Title of Report in Metabase:** 

[List of Pregnant women with EDD(Outcome not reported)](https://reporting.openchs.org/question/569)

**Columns (along with logic for columns except the basic ones):**

|Column|Description|
|:--------|:------|
|Block|Block of Woman|
|PHC|PHC Area of Woman|
|Subcenter|Subcenter of Woman|
|Village|Village of Woman|
|Wadi/Vasti|Wadi/Vasti of Woman|
|Name|Name of Woman|
|LMP|Last Menstrual Period date of woman|
|EDD|Estimated date of delivery based on LMP|

**Filters:**

Block: It filters all the women belongs to the selected block.

PHC: It filters all the women belongs to the selected PHC.

As of EDD Date: It filters all the women with EDD before the selected date and Outcome is not recorded for them.

## Line list of women with Outcome- for followup

**Criteria / Logic for data**

This report shows the line list of women with Outcome reported but followup is not done after 28 days of Outcome.
This report is supposed to use for follow-up purpose. If the outcome is recorded and the followup questions are not answered in outcome visit then the name of woman will show up in the list.

**Title of Report in Metabase:** 

[Line list of women with Outcome- for followup](https://reporting.openchs.org/question/568)

**Columns (along with logic for columns except the basic ones):**

|Column|Description|
|:--------|:------|
|Block|Block of woman|
|PHC|PHC of woman|
|Subcenter|Subcenter of woman|
|Village|Village of woman|
|Wadi/Vasti|Wadi/Vasti of woman|
|Name|Name of Woman|
|Age|Age of woman|
|Date of Outcome|Date of pregnancy outcome recorded in outcome form|

**Filters:**

Block: It filters all the women belongs to the selected Block.

PHC: It filters all the women belongs to the selected PHC.

Subcenter: It filters all the women belongs to the selected Subcenter.

Outcome Start date and Outcome End Date: This filters the cases for that Outcome is between the selected date range.

## Line list of women with RTI/STI

**Criteria / Logic for data**

**Title of Report in Metabase:** 

**Columns (along with logic for columns except the basic ones):**

|Column|Description|
|:--------|:------|
|Block|Name of Block|
|PHC|Name of PHC|
|Subcenter|Name of Subcenter|
|Village|Name of Village|
|Wadi|Name of Wadi|
|Name|Name of Woman|
|RTI|Whether RTI was reported in the last monthly monitoring visit|
|Whether Treatment taken|If the treatment was taken for the RTI sysmptoms|
|Last Monthly Monitoring Date|Date of last monthly monitoring visit when the RTI is reported|
|Exit Status|Whether the woman is still in the program or exited from the program.|

**Filters:**

Block: Filter by block name

PHC: Filter by PHC name

Subcenter: Filter by Subcenter name

Start Date: Start date of the month from when the user wants to see the data

End Date: End date of the month till when the user wants to see the data. 

Whether Treatment taken: Whether treatment taken YES or NO.

RTI Present: Whether RTI symptoms were present or not.

## Pregnant Woman Report

**Criteria / Logic for data**

This shows the list of all the pregnant woman (consider exit cases also) that were pregnant at any time in the system. If the filter is applied on Outcome date then show all the women that were pregnant before that date i.e. shows all the cases where the outcome is captured before the filtered date.

**Title of Report in Metabase:** 

**Columns (along with logic for columns except the basic ones):**

|Column|Description|
|:--------|:------|
|Block|Name of Block|
|PHC|Name of PHC|
|Subcenter|Name of Sub center|
|Village|Name of Village|
|Wadi|Name of Wadi|
|Name|Name of Woman|
|Age|Age of Pregnant Woman|
|LMP|date of Last menstruation Period|
|EDD|Estimated date of delivery|
|Outcome Date|Outcome date if the outcome is recorded|
|Exit Status|Whether the woman is still in the program or exited from the program.|

**Filters:**
 
Block: Filter by block name

PHC: Filter by PHC name

Subcenter: Filter by Subcenter name

Outcome Date: Date of outcome for the pregnant women.