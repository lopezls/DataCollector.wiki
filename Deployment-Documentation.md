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
Prerequisites

Python 3.11+
Git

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