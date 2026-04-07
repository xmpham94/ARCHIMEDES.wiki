As a [CNMDP](https://www.theroyal.ca/research-facilities/cardio-neuro-mind-data-platform/) user, the data originates from a structured database. Data preparation and transfer are handled automatically on the back end through coordination between the CNMDP and ARCHIMEDES technical teams. Researchers are therefore only required to focus on data collection, while the technical teams manage the preparation and secure transfer of the data to the defined project site.

#### Data capture

The CNMDP supports diverse research data types using specialized tools, such as those for behavioral assessments, imaging, and biospecimen tracking. The tools listed below are the most frequently used across studies in the CNMDP.

* [REDCap ](https://edc.camhx.ca/redcap/)– Behavioral and survey questionnaires; neuropsychological assessments
* [LabKey ](https://labkey.camh.ca/home/wiki-page.view?name=default)– Biological and biospecimen data management
* XNAT 
  - Imaging: MRI, CT, PET, fNIRS
  - Electrophysiology: EEG, EKG, MEG, eye-tracking 
* Wearables – High-frequency time-series data (sensor, wearable, physiological streams)
* [Superset](https://superset-cnmdp.camh.ca/login/)

#### Data transfer 

To prepare data for ingestion into ARCHIMEDES, the data must be structured according to the specifications defined by the [ARCHIMEDES ingestion pipelines](https://github.com/aces/archimedes-pipelines) (available as a reference). Each data type (e.g., imaging, behavioural, biospecimen...) must be prepared separately and follow the specific formatting requirements for that data type.

Data ingestion refers to the process of importing and organizing the data within the ARCHIMEDES platform so that it can be securely stored, managed, and accessed. This step is managed by the CNMDP and ARCHIMEDES technical teams and is therefore transparent to the user. No action is required from the user at this stage.

For reference, the ARCHIMEDES Data Ingestion guidelines for behavioural data are available [here](https://docs.google.com/document/d/1QgkF85c_FDSzAINXeDtxiX6h1f8v9ZaD/edit).