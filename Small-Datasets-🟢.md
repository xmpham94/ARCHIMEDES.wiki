**How to use ARCHIMEDES to transfer small datasets**
* Use this method if your files are smaller. Ideal for datasets under `[size TBD]`
* No data preparation required
* Upload directly through your browser
* This is a simple, easy-to-use option
* BIDS uploader 
* Instrument manager (instrument uploader and behavioural uploader)

 `(feature to develop and should be the easiest user test case)`

<img width="359" height="240" alt="image" src="https://github.com/user-attachments/assets/d99ba682-ea84-4690-a35c-73006841430a" />

`One of the key differences is the permissions associated with these modules and the user role that would be associated with accessing each module. `
`Below is a screenshot of the various permissions for each module. `

 `there are four key roles that would be associated with imaging tasks. `
* `1. MRI expert & LORIS developer: This user would have access to the DICOM Archive and the violated scans to understand more about the imaging ingestion and failures. `
* `2. MRI Technologist at the scanning site: This user would have access to the imaging uploader. This is where they would first upload the scan after a session using the imaging uploader -- upload tab, and they can then use the imaging uploader - browse tab to confirm the scan has been transmitted and the processing status. `
* `3. Study coordinators: This user would have access to the imaging browser. They need to interact with the scans per se, but it is good for them to be able to confirm that their participants' scans have been uploaded and ingested properly. `
* `4. Radiologist and other MRI QC expert: This user would have access to the imaging browser to access the scans at any site & they would also have access to the imaging QC permission to perform quality control on the images. `
<img width="462" height="295" alt="Screenshot 2026-04-16 at 3 06 00 PM" src="https://github.com/user-attachments/assets/800866bd-2da0-4e07-9062-186ca5f67260" />

`What is the difference between Imaging Brower and Imaging Uploader browser tab: The imaging uploader - browse tab provides you information about your recent upload, such as the progress of the imaging processing and where files are located. The imaging browser provides you a more general overview for coordinators. No details about the processing steps, but you have the general information of what was ingested and when as well as accessing the images. `

`What is the difference between the DICOM Archive and the Imaging Uploader Browser tab: The Imaging uploader browse tab provides you with an overview of the processing steps for the file you uploaded. The DICOM Archive keeps a copy of all the files that were submitted to LORIS, whether they were properly inserted in the database or if they faced an issue and were flagged as violated scans. `


#### ➡️ 3.1.1. [[🖼️ Image uploader]]  

#### ➡️ 3.1.2. [[🛠️ Instrument Manager]]  

#### ➡️ 3.1.3. [[Electrophysiology]]

If your data are bigger than `TBD`, please visit the page on how to transfer [[Large Datasets 🔵]].