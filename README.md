# NVD CVE Tracker

A Flask-based web application that synchronizes with the National Vulnerability Database (NVD) to track and analyze Common Vulnerabilities and Exposures (CVEs).

## 🚀 Features

- **Data Synchronization**: Efficiently fetches CVE data from the NVD API (v2.0) and stores it in a MySQL database.
- **CVE Filtering**: Filter vulnerabilities by year and minimum CVSS score.
- **RESTful API**: Provides endpoints to retrieve all CVEs or specific details for a unique CVE ID.
- **Sorting Integration**: Sort results by publication date or other metadata.

## 🛠️ Tech Stack

- **Backend**: Python, Flask
- **Database**: MySQL, SQLAlchemy ORM
- **API Integration**: Requests library (NVD REST API v2.0)

## 📋 Prerequisites

- Python 3.8+
- MySQL Server
- `pip` (Python package manager)

## ⚙️ Installation & Setup

1. **Clone the repository**:

   ```bash
   git clone https://github.com/Pranesh003/NVD_PROJECT_TASK.git
   cd NVD_PROJECT_TASK
   ```

2. **Install dependencies**:

   ```bash
   pip install -r nvd_project/requirements.txt
   ```

3. **Database Configuration**:
   Update the database connection string in `app.py` or your configuration file to point to your MySQL instance.

4. **Initialize Database**:
   ```python
   # Run this in a python shell or add a migrations script
   from app import app, db
   with app.app_context():
       db.create_all()
   ```

## 🖥️ Usage

1. **Start the Flask Server**:

   ```bash
   python nvd_project/app.py
   ```

2. **Sync Data**:
   Navigate to `http:/localhost:5000/sync` to trigger the initial data fetch from NVD.

3. **Access Public API**:
   - Get all CVEs: `GET /api/cves`
   - Filter by year: `GET /api/cves?year=2023`
   - Filter by score: `GET /api/cves?min_score=7.0`
   - Sort by date (desc): `GET /api/cves?sort=published&order=desc`
   - Get specific CVE: `GET /api/cves/CVE-2023-XXXXX`

## 📂 Project Structure

```text
NVD_PROJECT_TASK/
├── nvd_project/
│   ├── app.py           # Application entry point & config
│   ├── models.py        # SQLAlchemy models for CVE data
│   ├── routes.py        # API endpoint definitions
│   └── requirements.txt  # Project dependencies
├── .gitignore           # Python-specific git exclusions
└── README.md            # Project documentation
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the MIT License.
