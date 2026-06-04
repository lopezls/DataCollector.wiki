## 💿 | Use Cases
* **UC-1:** Add a data collection entry
    * A user can fill out a form to log a specialty medication interaction including drug name, counseling, surveys administered, and any ADEs reported.
    * **[FR-1:](https://github.com/lopezls/DataCollector/issues/1)**  The system shall provide a data entry form that captures the following fields: drug name, counseling given, depression survey, adherence survey, food insecurity survey, ADEs reported, and ADE details.

* **UC-2:** Collect and Display Raw Data
    * A user will be able to have their data collected and displayed as raw data for viewing.
    * **[FR-2:](https://github.com/lopezls/DataCollector/issues/2)** The system shall save all submitted form entries to a SQL file.
    * **[FR-3:](https://github.com/lopezls/DataCollector/issues/3)** The system shall display the collected data as a raw data table within the dashboard and make it available for download.
    * **[FR-4:](TBR)** The system will collect the date and time for each interaction submitted.

* **UC-3:** Categorization of Drug Data
    * A user will be able to view drug categories auto assigned by the system
    * **[FR-5:](TBR)** The system will assign a drug category to each drug in each entry submitted.
    * **[FR-6:](TBR)** The system shall categorize side effects by Mild, Moderate, Severe.

* **UC-4:** Data Analysis
    * A user will be able to view drug charts and metric cards for data analysis
    * **[FR-7:](TBR)** The system will be able to group drug data by drug name and produce a pie chart to show distribution of drugs serviced..
    * **[FR-8:](TBR)** The system shall categorize side effects by Mild, Moderate, Severe and produce a pie chart for each drug to show side effect severity distribution
   * **[FR-9:](TBR)** The system shall produce KPI metrics cards to get an overall picture the impact 


## 📍 | Constraints
* **CON-1:** The dashboard is designed for a single user and does not support multiple users or user authentication.
* **CON-2:** Data is stored locally in a CSV file and is not connected to a database or cloud storage.
