# 💿 | Data Collector for work 
## Problem
As a Clinical Specialty Pharmacist, I work with high cost medications that require a lot adherence and counseling. These medications if not taken appropriately or if discontinued due to side effects can leads tens of thousands of dollars lots. Not only is that a loss for the PBMs and manufacturers but it is also a loss for patients. Additionally, I would like to be apply for board certification. Although, when applying proof if not required, at any moment one can be audited and proof would need to be readily available. This data collector will be used to quantify my impact and collect data for board certification.

## 📍 |Business Requirement
Develop a data analytics dashboard that allows the user to easily track specialty medication metrics such as counseling provided, surveys administered, and ADEs reported. This will help the user monitor their clinical impact and provide readily available data to serve as supporting evidence for board certification.


## 💿 | Use Cases
* **UC-1:** Add a data collection entry
    * A user can fill out a form to log a specialty medication interaction including drug name, counseling, surveys administered, and any ADEs reported.
    * **[FR-1:](https://github.com/lopezls/DataCollector/issues/1)**  The system shall provide a data entry form that captures the following fields: drug name, counseling given, depression survey, adherence survey, food insecurity survey, ADEs reported, and ADE details.

* **UC-2:** Collect and Display Raw Data
    * A user will be able to have their data collected and displayed as raw data for viewing.
    * **[FR-2:](https://github.com/lopezls/DataCollector/issues/2)** The system shall save all submitted form entries to a CSV file.
    * **[FR-3:](https://github.com/lopezls/DataCollector/issues/3)** The system shall display the collected data as a raw data table within the dashboard and make it available for download.
## 📍 | Constraints
* **CON-1:** The dashboard is designed for a single user and does not support multiple users or user authentication.
* **CON-2:** Data is stored locally in a CSV file and is not connected to a database or cloud storage.
