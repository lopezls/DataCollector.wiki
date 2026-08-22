# Specialty Pharmacy Clinical Documentation & Analytics Platform — Clinical Encounter Analysis

* **Author:** Lorelei Lee Lopez, PharmD MBA
* **Data Source:** Specialty Pharmacy Clinical Documentation & Analytics Platform
* **Period Covered:** June — July 2026
* **Total Encounters Analyzed:** 41

***


## **Overview**
Specialty pharmacy patient management programs generate thousands of clinical interactions annually that go undocumented at the aggregate level. This analysis examines clinical encounter data that was collected through a structured collection form via documentation platform over a two month period. This platform collected, stored, and displayed data from the patient encounters. Each encounter is performed by a licensed Senior Specialty Pharmacist working with a range of specialty biologics such as oncology, autoimmune, neuromuscular and more. This platform was created independently to address the absence of tracking encounters in the workflow once it was completed by the clinician. The data collected includes: drug name, therapeutic category, language of counseling, survey completion status, and adverse drug event reporting. This analysis applies descriptive analytics to surface patterns in drug volume, therapeutic category distribution, language access, and adverse event frequency.

***
## **Key Findings**
**Drug Volume**
The most frequently encountered specialty medication during this time frame was Jascayd. Jascayd is a PDE4 inhibitor that is use to treat patients with IPF (Idiopathic Pulmonary Fibrosis) and PFF (Progressive Pulmonary Fibrosis). The second most encountered specialty medication was Rezdiffra. Rezdiffra is a medication that acts THR-β receptors that helps decrease liver fat content to treat those afflicted with noncirrhotic MASH and fibrosis. These two drugs represent pulmonary and hepatology drug category, respectively.

***
**Therapeutic Category Distribution**
The largest therapeutic category represented was autoimmune. It is important to note that autoimmune covers a large variety of disease including but not limited to: arthritis, atopic dermatitis, bullous pemphigoid, Crohn's disease, psoriasis, psoriatic arthritis, ulcerative colitis, and more. This category covers a large number of diseases as well as includes a large number of drugs that are used to treat said disease. In contrast, the smallest category was Osteoporosis, a singular condition in its own unique category that is treated with a singular drug, Tymlos. The overwhelming large presence of autoimmune disease and accompanying drugs suggests that clinical training should prioritize thorough education for clinicians in this area in order to ensure patients are being adequately served. 

***
**Language Access**
All Clinicians in this department have access to a language line which provides live access to a medical interpreter with options for over 290 languages. One encounter was done in Mandarin using a medical interpreter. Communicating with a patient using an interpreter provides access but can still prove to be a barrier. This Clinician is bilingual native proficiency in both English and Spanish. This Clinician as well has adequately passed testing to allow them to communicate with Spanish speaking patients without the use of a medical interpreter. This is reflected in the 31.7% of encounters conducted in Spanish. This is important to note the impact and significance of removing a language barrier to allow for adequate patient care and the need for patient and Clinician resources to be written in Spanish. 


***
**Adverse Drug Event Reporting**
All adverse drug events collected was interpreted by the Clinician to standardize verbiage to ensure accurate tallying of events. Each adverse event reported was tied to the specific specialty drug being used by the patient. Jascayd was the most frequently encountered drug with an even tie (26.8%) of adverse drug events reported being depression and diarrhea. Rezdiffra was the second most encountered drug with the most reported side effect (33.3%) being diarrhea as well. This suggested that patient counseling on these drugs with new patients should focus on proper education of side effect management strategies to ensure patients can continue therapy for best patient outcomes. 


***
**Survey Completion**
Counseling and depression screenings, completed using PHQ-2 and PHQ-9, were the most prevalent surveys across the board. Food insecurity has a lower rate of completion, but it is important to remember this is only assessed once every 12 months, verses every 6 months for adherence and depression. Counseling should be performed on every call. 


***
## **Clinical Implications**
**Counseling-** Due to the large volume of autoimmune drug encounters, clinical training should focus on these disease states and their accompanying drugs since the majority of patients served would fall into this category.  
**Language Resources-** The large population served in Spanish supports the clinical value of providing written resources in Spanish for ease of understanding and transmission of patient education. Expansion of multilingual resources beyond English and Spanish can be considered once more data has been collected and prevalent groups are discovered. 
**ADE Monitoring-**Diarrhea being the most reported ADE across the top two drugs and as a potential  barrier to continuing treatment demonstrates that proactive counseling focus on diarrhea management strategies at the start of treatment may lead to better quality of life for the patient as well as continued treatment. 
**Survey Completion-** Depression screening using PHQ-2 and PHQ-9 tools was administered across the majority of encounters reflecting the clinical responsibility to assess psychosocial risk factors in patients managing complex chronic conditions. Adherence and food insecurity surveys showed variable completion rates consistent with the dynamic nature of patient management program calls as well as individual program requirements. Future data may look to see if a connection could be seen between food insecurity being assess, expression of experience food insecurity, and if connected to local resources. 


***
## **Limitations**
This analysis is based on a small single-pharmacist dataset over a short period of time. It should be noted that these findings should be treated as a starting part for further data collection, exploration,  and hypothesis generating rather than statistically definitive. A larger data covering the entire department of 40+ pharmacists over a longer period of time would help draw more concrete conclusions that could help support actual impactful department and workflow changes. 

***
## **Tools Used**
Python, SQL, SQLite, Plotly, Streamlit

**Platform:** Specialty Pharmacy Clinical Documentation & Analytics Platform
github.com/lopezls/DataCollector

***
# **Disclaimer**
This analysis was conducted using de-identified encounter data collected through an independently developed clinical documentation platform. No real patient identifying information was used or stored at any point in this project.

