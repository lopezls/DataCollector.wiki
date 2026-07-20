## Overview🚀 | Deployment Documentation

## 🔗| Live Application
Link to be added upon Streamlit Community Cloud deployment

## 💿 | Tech Stack

| Layer | Technology | 
| ------------- | ---------- | 
| Frontend / App | Streamlit|
| Backend | Python 3.11 | 
| Database | SQLite (local) → PostgreSQL (planned)|
| Visualization | Plotly | 
| Data Processing |Pandas |
| Hosting | Streamlit Community Cloud|

## 💿 | Local Development Setup
**Prerequisites**

* Python 3.11+
* Git

**Installation**

```
bash

# Clone the repository
git clone https://github.com/lopezls/DataCollector.git
cd DataCollector

# Create virtual environment
python -m venv .venv

# Activate virtual environment
# Windows:
.venv\Scripts\activate
# Mac/Linux:
source .venv/bin/activate

# Install dependencies
pip install streamlit pandas plotly
```
**Run the App**
```
streamlit run Home.py
```

## 🚧 | Project Structure

```
DataCollector/
│
├── Home.py                   # Main entry point and navigation
├── pharmacy_data.db          # SQLite database (auto-created on first run)
├── requirements.txt          # Python dependencies
│
└── pages/
    ├── CollectionForm.py     # Clinical data entry form
    ├── Analytics.py          # KPI dashboard and charts
    ├── RawData.py            # Data table and CSV export
    ├── drug_catalog.py       # Drug to therapeutic category mapping
    └── info.py               # Project information page
```