# Reports

**1.** [Analysis of Pregnancy Outcome](https://github.com/OpenCHS/unicef-preconception/wiki/Metabase-Report#analysis-of-pregnancy-outcome)

**2.** [Analysis of Monthly Monitoring](https://github.com/OpenCHS/unicef-preconception/wiki/Metabase-Report#analysis-of-monthly-monitoring)

**3.** [Baseline and Visit 1 Analysis](https://github.com/OpenCHS/unicef-preconception/wiki/Metabase-Report/_edit#baseline-and-visit1-analysis)

## Analysis of Pregnancy Outcome

**Criteria / Logic for data**

The logic for each indicator is mentioned in the table below;

**Title of Report in Metabase:** 
[Analysis of Pregnancy Outcome](https://reporting.openchs.org/question/455)

**Columns (along with logic for columns except the basic ones):**

|Indicators|Description|
|:--------|-----|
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

Start and End Date: The data can be filtered between two selected date in the filter.

## Analysis Of Monthly Monitoring

**Criteria / Logic for data**

The logic for each column is mentioned in the table below;

**Title of Report in Metabase:** 

[Analysis of Monthly Monitoring](https://reporting.openchs.org/question/460)

**Columns (along with logic for columns except the basic ones):**

|Column|Description|
|:--------|-----|
|Followup-Months|Name of Visit eg: Baseline, Visit 1, Visit 2, Visit 3 etc.|
|Visit Expected|Count of women in Baseline - Total Number of UPT positive in visit `(n-1)`|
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

Subcenter: Filter the numbers by Subcenter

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
|Hypertension  - Yes|Count all the cases from Visit 1 where answer of "Is woman suffering from Hypertension? 
(Diagnosed by MO)" = YES|(Count total number women with Hypertension Yes / Count of total enrolled women)*100|
|Hypertension  - No|Count all the cases from Visit 1 where answer of "Is woman suffering from Hypertension? 
(Diagnosed by MO)" = NO OR BP<120/80|(Count total number women with Hypertension No / Count of total enrolled women)*100|
|Missing data|Count all the cases from Visit 1 where "Is woman suffering from Hypertension? 
(Diagnosed by MO)" is not answered|(Count total number women with Missing Hypertension data / Count of total enrolled women)*100|
|Diabetes - Yes|Count all the cases from Visit 1 where "Blood Sugar Level (BSL)-Oral Glucose Tolerance  (OGT) Test" = Yes|(Count total number women with Diabetes Yes / Count of total enrolled women)*100|
|Diabetes - No|Count all the cases from Visit 1 where "Blood Sugar Level (BSL)-Oral Glucose Tolerance  (OGT) Test" = NO|(Count total number women with Diabetes No / Count of total enrolled women)*100|
|Diabetes - Missing Data|Count all the cases from Visit 1 where "Blood Sugar Level (BSL)-Oral Glucose Tolerance  (OGT) Test" = Don't Know|(Count total number women with Missing Diabetes data / Count of total enrolled women)*100|
|Sickle cell anaemia - Yes|||
|Sickle cell anaemia - No|||
|Sickle cell anaemia - Missing data|||
|HIV - Yes|||
|HIV - No|||
|HIV -Missing Data|||
|VDRL - Yes|||
|VDRL - No|||
|VDRL - Missing Data|||
|RTI/STI - Yes|||
|RTI/STI - No|||
|Missing Data|||
|TSH - <5.00|||
|TSH - 5.00-10.00|||
|TSH - >10.00|||
|Missing data (TSH)|||
|Other illness - Yes|||
|Other illness - No|||
|Missing Data (Other illness)|||
|Calorie intake - <50.00% RDA|||
|Calorie intake - (50.00-59.99)% RDA|||
|Calorie intake - (60.00-69.99)% RDA|||
|Calorie intake - 70.00-100.00% RDA|||
|Calorie intake - >100.00% RDA|||
|Missing data (Calorie Intake)|||
|Protein intake - <50.00% RDA|||
|Protein intake - (50.00-59.99)% RDA|||
|Protein intake - (60.00-69.99)% RDA|||
|Protein intake - 7.00-100.00% RDA|||
|Protein intake - >100.00% RDA|||
|Missing data (Protein Intake)|||

**Filters:**

Block: The numbers and % can be seen per block applying the filter.

PHC: The numbers and % can be seen per PHC applying the filter.