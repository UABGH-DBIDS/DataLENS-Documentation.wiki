<details>
<summary>

# i2b2 Training / Tutorials

</summary>

[i2b2 Build a Query Tutorial](https://www.youtube.com/watch?v=bOKx9RmZAP0)

[i2b2 Constraints Tutorial](https://www.youtube.com/watch?v=ZhLjVQN-Gv0)

[i2b2 Ontology Tutorial](https://www.youtube.com/watch?v=zJj2ZJNiOqs)

[i2b2 Previous Queries Tutorial](https://www.youtube.com/watch?v=CyqfbZLQdz8)

[i2b2 Temporal Query Tutorial](https://www.youtube.com/watch?v=s8FUANvdtoA)

[i2b2 View Results Tutorial 12162024](https://www.youtube.com/watch?v=OILHIBEst2U)

[UAB Informatics Institute: i2b2 - Vintage i2b2 Videos (In Memoriam)](https://www.youtube.com/playlist?list=PL87T4o8QDxkbldL8-4SzSZXukOzJnDG9O)

[i2B2 Web Client Help Documentation](https://i2b2.hs.uab.edu/webclient/help/I2B2_Webclient_Help_v1_8_1.pdf)

</details>





![alt](url)
<details>
<summary>

# Documentation Pilot Content

</summary>

* Data Guidebook [UAB i2b2 Data Guidebook](https://datalens.hs.uab.edu/data-dictionary/Introduction.html)
* Restricted Documentation
  * //hnas1-dpts/Clinical%20Research%20Informatics/
* Sampe Copied from OneNote
  1. We do not have access to production data and instead are using a copy of the UAB medical data warehouse that is roughly two weeks behind production, so we sometimes don’t have events that have occurred in the last 2-3 weeks.  This time range varies, but we have no way to know if someone is in the hospital today; we supply retrospective data.
  2. We can supply you with CSV files of data that you may have to process further yourself.  We don’t create reports that are generated and emailed automatically – we don’t have the tools for that.
  3. we provide data in its “raw” format. If they need further assistance, including merge different csv files provided.   The BERD is the place.   But as a side note you can add that there is a tutorial, if they wish to attempt it on their own. 

   

  > For analysis and data manipulations, we refer people to this group: https://www.uab.edu/ccts/research-commons/berd
  >
  > **uab.edu**
  >
  > [**Biostatistics, Epidemiology and Research Design (BERD) - Center for Clinical and Translational Science | UAB**](https://www.uab.edu/ccts/research-commons/berd)
  >
  > UAB BERD
  >
  >  
  > 1. If you need identifying patient data/PHI, please send us your complete IRB document set
  > 2. We have a backlog of data requests, so we cannot always predict when we’ll get to your data request but it usually isn’t on the same day you request it.  You can sometimes speed this process up by generating an i2b2 query that we can use to get started on your request.  https://www.uab.edu/ccts/research-commons/55-research-commons/informatics/325-i2b2
  > 3. We do 99% of our work with specific codes and very, very specific names – ICD10, ICD9, specific UAB lab test names, specific UAB radiology test names.  You will need to work with us to get exactly what you need because we are not clinicians.
  > 4. **PROVIDERS**: We don't allow i2b2 users to directly query for specific provider names in order to be sure that we protect the privacy of UAB patients.  However, if you create an i2b2 query for all of your criteria and you need to see a provider/location aggregation of some sort based on that query, we can create that aggregation for you.  Just let us know the exact query name and what you want to see.
  > 5. LISTS OF CODES: We gladly accept spreadsheets of specific ICD, CPT, RxNorm, and other codes.  But we ask that you not supply ranges like  'A41.5-A41.59' .  We have tools that let us import lists of codes for data requests but those tools cannot handle ranges.  We can accept things like A41.5% (meaning you want anything starting with A41.5) since our tools can handle the % wildcard.  But for any ranges please explicitly list each code in a separate cell of your spreadsheet.
  > 6. Diagnosis codes and many other coding schemes: We have some ontologies that know about equivalent codes, with limitations. For example, if you want patients with a specific diseases over the last ten years, you only have to supply ICD10 codes.  Our ontology will tell us equivalent (older) ICD9 codes and other equivalent SNOMED codes.  You should always verify that the ICD9s returned as being equivalent to what you want.  And you always have the option of giving us a complete list of the exact ICD10 and ICD9 codes you need.
  > 7. Amy Wang is our Ontologist for the Informatics Institute.
  > 8. From Matt:
  >
  > If it (request) is part of an IRB approved project, the IRB submission and approval.
  >
  > If it is not and it is strictly QI, then a description of the QI project and the context. 
  >
  > Some are part of formal QI programs, with approval processes and documentation, etc.  
  >
  > If this is more informal, then just the overview and an assertion by the clinical lead that this is not research and is for operational QI purpose is sufficient. 
  > 1. To access data, users/researchers need to have unexpired certificate to LDS:  Certificate to LDS

</details>

### 

<details>
<summary>

# Excerpt from the Data Guidebook

</summary>

### **Patient Details**

Patient Details cover basic, high level concepts about a patient such as their current age, gender, race etc. Some of this information may change over time but at any given time only one value or code for each category (the most recent value) will be attached to a patient. For demographic values, in most circumstances the most recent or last known value for a demographic value is available for querying in i2b2, therefore date filters cannot be applied to these data items.

<dl>
<dt>

**Source**

</dt>
<dd>Cerner Impact / PowerChart</dd>
</dl>

---

<dl>
<dt>

### **Ethnic Group**

A patient's status as Hispanic or Latino is captured as an ethnicity, not as a race code. The ethnicity value is determined by how the patient identifies themselves and is input into the system at the point of care.

</dt>
<dt>

**Data Type**

</dt>
<dd>Text</dd>
<dt>

---

### **Patient Race**

A patient's race is determined by how the patient has identified on an intake form or survey. A race indicator is input into the system at the point of care.

* These values are self-reported by patients.
* We have seen that many patients will change their race/ethnicity over time and researchers may notice one race/ethnicity in a static document and another value in another part of the system.
* Generally you are only seeing the most recently recorded race/ethnicity
* UAB, long ago, considered Hispanic/Latino as a race and you will see that in older data for some patients.

### **Vital Status**

Vital status serves as an indicator of whether a patient is alive or deceased. This value is determined based off of a combination of a known birth date and the presence or absence of a death date as well as whether or not the patient is marked as "deceased" in Cerner Impact/PowerChart. Some of our satellite systems like Tumor Registry and Transchart, etc., might have death information they’ve gathered as part of their processes but we do not attempt to reconcile someone showing as dead in one system and alive in another.

We don’t have access to the Social Security death SiteMap.

###### **Note!**

Note that death dates are available in i2b2 for those patients who died in a UAB facility or if the death has been reported by a provider or care giver; if a patient dies at home or in another location, the date of death is generally not recorded.

</dt>
<dt>

**Data Type**

</dt>
<dd>Text</dd>
<dt>

<dl>
<dt>

**Alive**

</dt>
<dd>

96%\
Between 2010 - 2019 we have about one million patients total presumed to be living and not known to be deceased.

</dd>
<dt>

**Deceased**

</dt>
<dd>

4%\
Those known to be deceased due to an expiration in the UAB facility or those where the hospital has been notified of a death and it was recorded in the medical record.

</dd>
</dl>

###### **Tip!**

One method of selecting patients who are presumed to be alive is to use the Patient Age of \> 0 or between 18 and 100. Those known deceased have an age of -1.

---

### **Gender**

A patient's gender is identified by the patient as either Male or Female. A patient’s gender may be unknown if a patient refused to identify or no value was recorded. Unknown values do appear in the result set of "Gender Patient Breakdown"

</dt>
<dt>

**Data Type**

</dt>
<dd>Text</dd>
<dt>

---

### **Home Address**

A patient’s home location is identified as their last reported residence from their last encounter. In i2b2, the most granular level of a patient’s home location available for searching is the ZIP code or City. We often don’t have a good picture data-wise of all the addresses a patient has had and the dates they moved from one home to another.

</dt>
<dt>

**Data Type**

</dt>
<dd>Numeric and Text</dd>
<dt>

Available in a Limited and De-identified Data sets

* City
* County
* State
* Zip

###### **Note!**

Street address, email, phone and Census tract are all considered PHI and can extracted with an approved IRB document, but they are not available to query by or view in I2b2.

---

### **Census Data**

UAB has retreived the Census block and tract based on the patients last known home address found in the Cerner Data.

</dt>
<dt>

**Data Type**

</dt>
<dd>Text</dd>
<dt>

**Source**

</dt>
<dd>US Census site</dd>
<dt>

* Us Area Deprivation SiteMap - State Deciles And National Percentiles
* Us Census-American Community Survey
* Us Food Access Research Atlas (Low Access To Healthy Food)

###### **Note!**

Because of PHI restrictions we are able to allow queries and give the attributes of census blocks but not the block itself, unless your approved IRB allows.

---

### **Marital Status**

A patient’s last known marital status (i.e. single, divorced, etc.). No historical data is stored in i2b2.

</dt>
<dt>

**Data Type**

</dt>
<dd>Text</dd>
<dt>

---

### **Patient Age**

A patient’s current age is calculated at the time the query is run by comparing a patient’s birth date and the query date. The resulting value is then rounded down to the nearest whole number. Its important to remember, that there is a portion of the population that does have unknown, default, and incorrect birth dates.

* computed for all patients every few weeks inside i2b2, based on the patient’s birth date
* UAB does not have a lot of pediatric clinics/practices, so the number of people currently below 18 is limited
* We do not have Children’s Hospital data in any of our databases

</dt>
<dt>

**Example**

</dt>
<dd>For example, a patient that is 17 years old and 11 months will round down to 17 years old, not up to 18 years old.</dd>
<dt>

**Data Type**

</dt>
<dd>Numeric</dd>
<dt>90+ are usually filtered from cohorts and are likely deceased</dt>
<dt>

###### **Tip!**

In i2b2 loaded data, Deceased persons have -1 as their current age and will not appear in a query using a range \>=0

</dt>
<dt>

---

### **Patient Social History (Self-Reported)**

While working with a patient, a provider will note any pertinent information about certain aspects of a patient’s social history, such as smoking/tobacco status, alcohol use, sexual history and drug use. The collected information is available in i2b2.

</dt>
<dt>

**Data Type**

</dt>
<dd>Text</dd>
<dt>

**Abuse**

</dt>
<dd>

Abuse, or feelng unsafe at home can be verified as yes or no for patients at the encounter level. This is a patient reported value recorded by a provider at the Point of Care and is not always reported.

* Injuries/Abuse/Neglect In Household
* Safe Place To Go

</dd>
<dt>

**Alcohol Use**

</dt>
<dd>Alcohol use can be verified as yes, no or not asked at encounter level. This is a patient reported value recorded by a provider at the Point of Care and is not always reported.</dd>
<dt>

**Tobacco Use**

</dt>
<dd>Tobacco use can be verified in both the historic activity and the patient’s current reported use at the encounter. If a patient answers "yes" for tobacco use, the mode of tobacco use is available for querying in i2b2 (smoked/smokeless) with additional information documented.</dd>
<dt>

---

### **PROMS Data - Patient-Reported Outcomes Measures**

Surveys responses filled out by the patients during certain clinic visits.

</dt>
<dt>

**Data Type**

</dt>
<dd>Text</dd>
<dt>

**Source**

</dt>
<dd>PRO Data</dd>
<dt>

---

### **Other**

The last found patient reported and recorded at the Point of Care. No historical data is maintained in i2b2.

* Living Will/Power of Attorney
* Religion
* Spoken Language
* Pregnancy Status: As of the last load of data the person's Pregnancy Status as displayed in Cerner PowerChart
  * There are a couple of ways to determine if someone is currently pregnant, which is what this flag represents – there are OB/GYN tables and we have pregnancy test lab results in another part of i2b2
  * We will not know if someone is pregnant unless they have told UAB or been tested.
  * We don’t have a foolproof way to know how many children someone has had in the past unless all those children were born at UAB.
  * We often do not know the outcome of a pregnancy unless the patient stayed with UAB throughout gestation and delivered here.

</dt>
</dl>

</details>


Patient Details
Patient Details cover basic, high level concepts about a patient such as their current age, gender, race etc. Some of this information may change over time but at any given time only one value or code for each category (the most recent value) will be attached to a patient. For demographic values, in most circumstances the most recent or last known value for a demographic value is available for querying in i2b2, therefore date filters cannot be applied to these data items.

Source
Cerner Impact / PowerChart
Ethnic Group
A patient's status as Hispanic or Latino is captured as an ethnicity, not as a race code. The ethnicity value is determined by how the patient identifies themselves and is input into the system at the point of care.

Data Type
Text

Patient Race
A patient's race is determined by how the patient has identified on an intake form or survey. A race indicator is input into the system at the point of care.

These values are self-reported by patients.
We have seen that many patients will change their race/ethnicity over time and researchers may notice one race/ethnicity in a static document and another value in another part of the system.
Generally you are only seeing the most recently recorded race/ethnicity
UAB, long ago, considered Hispanic/Latino as a race and you will see that in older data for some patients.

Vital Status
Vital status serves as an indicator of whether a patient is alive or deceased. This value is determined based off of a combination of a known birth date and the presence or absence of a death date as well as whether or not the patient is marked as "deceased" in Cerner Impact/PowerChart. Some of our satellite systems like Tumor Registry and Transchart, etc., might have death information they’ve gathered as part of their processes but we do not attempt to reconcile someone showing as dead in one system and alive in another.

We don’t have access to the Social Security death SiteMap.

Note!
Note that death dates are available in i2b2 for those patients who died in a UAB facility or if the death has been reported by a provider or care giver; if a patient dies at home or in another location, the date of death is generally not recorded.

Data Type
Text
Alive
96%
Between 2010 - 2019 we have about one million patients total presumed to be living and not known to be deceased.
Deceased
4%
Those known to be deceased due to an expiration in the UAB facility or those where the hospital has been notified of a death and it was recorded in the medical record.
Tip!
One method of selecting patients who are presumed to be alive is to use the Patient Age of > 0 or between 18 and 100. Those known deceased have an age of -1.

Gender
A patient's gender is identified by the patient as either Male or Female. A patient’s gender may be unknown if a patient refused to identify or no value was recorded. Unknown values do appear in the result set of "Gender Patient Breakdown"

Data Type
Text

Home Address
A patient’s home location is identified as their last reported residence from their last encounter. In i2b2, the most granular level of a patient’s home location available for searching is the ZIP code or City. We often don’t have a good picture data-wise of all the addresses a patient has had and the dates they moved from one home to another.

Data Type
Numeric and Text
Available in a Limited and De-identified Data sets

City
County
State
Zip
Note!
Street address, email, phone and Census tract are all considered PHI and can extracted with an approved IRB document, but they are not available to query by or view in I2b2.

Census Data
UAB has retreived the Census block and tract based on the patients last known home address found in the Cerner Data.

Data Type
Text
Source
US Census site
Us Area Deprivation SiteMap - State Deciles And National Percentiles
Us Census-American Community Survey
Us Food Access Research Atlas (Low Access To Healthy Food)
Note!
Because of PHI restrictions we are able to allow queries and give the attributes of census blocks but not the block itself, unless your approved IRB allows.

Marital Status
A patient’s last known marital status (i.e. single, divorced, etc.). No historical data is stored in i2b2.

Data Type
Text

Patient Age
A patient’s current age is calculated at the time the query is run by comparing a patient’s birth date and the query date. The resulting value is then rounded down to the nearest whole number. Its important to remember, that there is a portion of the population that does have unknown, default, and incorrect birth dates.

computed for all patients every few weeks inside i2b2, based on the patient’s birth date
UAB does not have a lot of pediatric clinics/practices, so the number of people currently below 18 is limited
We do not have Children’s Hospital data in any of our databases
Example
For example, a patient that is 17 years old and 11 months will round down to 17 years old, not up to 18 years old.
Data Type
Numeric

90+ are usually filtered from cohorts and are likely deceased
Tip!
In i2b2 loaded data, Deceased persons have -1 as their current age and will not appear in a query using a range >=0

Patient Social History (Self-Reported)
While working with a patient, a provider will note any pertinent information about certain aspects of a patient’s social history, such as smoking/tobacco status, alcohol use, sexual history and drug use. The collected information is available in i2b2.

Data Type
Text
Abuse
Abuse, or feelng unsafe at home can be verified as yes or no for patients at the encounter level. This is a patient reported value recorded by a provider at the Point of Care and is not always reported.
Injuries/Abuse/Neglect In Household
Safe Place To Go
Alcohol Use
Alcohol use can be verified as yes, no or not asked at encounter level. This is a patient reported value recorded by a provider at the Point of Care and is not always reported.
Tobacco Use
Tobacco use can be verified in both the historic activity and the patient’s current reported use at the encounter. If a patient answers "yes" for tobacco use, the mode of tobacco use is available for querying in i2b2 (smoked/smokeless) with additional information documented.
PROMS Data - Patient-Reported Outcomes Measures
Surveys responses filled out by the patients during certain clinic visits.

Data Type
Text
Source
PRO Data
Other
The last found patient reported and recorded at the Point of Care. No historical data is maintained in i2b2.

Living Will/Power of Attorney
Religion
Spoken Language
Pregnancy Status: As of the last load of data the person's Pregnancy Status as displayed in Cerner PowerChart
There are a couple of ways to determine if someone is currently pregnant, which is what this flag represents – there are OB/GYN tables and we have pregnancy test lab results in another part of i2b2
We will not know if someone is pregnant unless they have told UAB or been tested.
We don’t have a foolproof way to know how many children someone has had in the past unless all those children were born at UAB.
We often do not know the outcome of a pregnancy unless the patient stayed with UAB throughout gestation and delivered here.
