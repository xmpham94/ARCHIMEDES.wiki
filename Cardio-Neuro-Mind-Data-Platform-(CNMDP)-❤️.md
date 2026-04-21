As a [CNMDP](https://www.theroyal.ca/research-facilities/cardio-neuro-mind-data-platform/) user, the data originates from a structured database. Data preparation and transfer are handled automatically on the back end through coordination between the CNMDP and ARCHIMEDES technical teams. Researchers are therefore only required to focus on data collection, while the technical teams manage the preparation and secure transfer of the data to the defined project site.

### Account creation 
`Place holder - will CNNDP user create their own account?`

<kbd><img width="816" height="1056" alt="CNMDP Data Workflow to ARCHIMEDES (3)" src="https://github.com/user-attachments/assets/c494b519-4e9a-42ed-9b78-5a631a0a87c0" /></kbd>

### Data capture

The CNMDP supports diverse research data types using specialized tools, such as those for behavioral assessments, imaging, and biospecimen tracking. The tools listed below are the most frequently used across studies in the CNMDP.

* [REDCap ](https://edc.camhx.ca/redcap/)– Behavioral and survey questionnaires; neuropsychological assessments
* [LabKey ](https://labkey.camh.ca/home/wiki-page.view?name=default)– Biological and biospecimen data management
* XNAT 
  - Imaging: MRI, CT, PET, fNIRS
  - Electrophysiology: EEG, EKG, MEG, eye-tracking 
* Wearables – High-frequency time-series data (sensor, wearable, physiological streams)
* [Superset](https://superset-cnmdp.camh.ca/login/)

### Data preparation

The ARCHIMEDES clinical pipeline **automates** the process of importing REDCap study data into ARCHIMEDES. It handles instrument installation, candidate and session creation, and data ingestion in a single run.
The following must be set up in ARCHIMEDES before running the data ingestion pipeline:
* **Project** –  Your study project must already exist in ARCHIMEDES (e.g., "CNMDP").
* **Site** – The site where data was collected must already exist in LORIS (e.g., "University of Ottawa Heart Institute", “The Royal/IMHR”).
* **Cohort** – The participant cohort must exist and be linked to the project (e.g., “Affected,” “Not-Affected,” “Control”)..
* **Visits** –  Each REDCap event (e.g., visit_1_arm_1, visit_2_arm_1) must be registered as a visit in LORIS and linked to the project and cohort. The pipeline does not create visit definitions automatically. 

All of the above will be created by the ARCHIMEDES technical team on the database; you just need to ensure that they exist when preparing the data and sharing it.

💡**Tip**: Health data may contain direct identifiers (e.g., names, health card numbers, exact addresses), indirect identifiers (e.g., date of birth, postal code, rare diagnoses), or embedded identifiers (e.g., metadata in imaging files or text within images). These elements must be carefully reviewed and either removed or modified to protect privacy.  
  
➡️ According to [ARCHIMEDES Data Submission](https://docs.google.com/document/d/1gpxSvGPcu3ioSSPNFqOJJtC5vvxRFu2t/edit), **Date of Birth** (DOB) is required as it supports data validation, structuring, and analysis (e.g., age consistency and longitudinal tracking). While the full format **MM-DD-YYYY** is preferred, users may alternatively provide **MM-YYYY** or **YYYY** when full DOB is not available or cannot be shared. If the year is not available, users may provide **age** only. In these cases, the system applies a default setting that calculates a standardized DOB based on the available information (month/year or age) to ensure consistency within the database structure, while still treating DOB as an indirect identifier and maintaining privacy protections.

➡️ **Data preparation by CNMDP technical team**

The files will be plaved in the expected folder structure:

```
{base_path}/{ProjectName}/
├── project.json
├── deidentified-raw/
│   └── clinical/
│       └── redcap_data.csv
├── documentation/
│   └── data_dictionary/
│       └── data_dict.csv
│
```
➡️  **Data Dictionary File** (documentation/data_dictionary/)

This is the REDCap data dictionary exported from your REDCap project. It defines all the instruments and their fields. Place the CSV file in the data_dictionary folder. The pipeline will use it to install instruments into LORIS automatically.

➡️  For reference, the ARCHIMEDES Data Ingestion guidelines for behavioural data are available [here](https://docs.google.com/document/d/1QgkF85c_FDSzAINXeDtxiX6h1f8v9ZaD/edit).

### Data transfer 

To prepare data for ingestion into ARCHIMEDES, the data must be structured according to the specifications defined by the [ARCHIMEDES ingestion pipelines](https://github.com/aces/archimedes-pipelines) (available as a reference). Each data type (e.g., imaging, behavioural, biospecimen...) must be prepared separately and follow the specific formatting requirements for that data type.

Data ingestion refers to the process of importing and organizing the data within the ARCHIMEDES platform so that it can be securely stored, managed, and accessed. This step is managed by the CNMDP and ARCHIMEDES technical teams and is therefore transparent to the user. No action is required from the user at this stage.
