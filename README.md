# 🔐 NVD CVE API — Vulnerability Intelligence Service

A RESTful backend service that fetches and exposes **Common Vulnerabilities and Exposures (CVE)** data from the **National Vulnerability Database (NVD)**.  
The API enables filtering, sorting, and querying vulnerabilities based on severity, year, and CVSS score.

This project demonstrates **backend API development, cybersecurity data processing, and endpoint design**, making it ideal for **Security Analyst and Backend Developer assessments**.

---

## 🚀 Features

✅ Fetch CVE vulnerability data from NVD  
✅ REST API with filtering & sorting support  
✅ CVSS v3 severity–based querying  
✅ Year-based vulnerability filtering  
✅ High-severity vulnerability detection  
✅ Lightweight and fast local API service  

---

## 🛠️ Tech Stack

* **Python / Flask** — Backend API  
* **NVD CVE API** — Vulnerability data source  
* **REST Architecture** — Endpoint design  
* **JSON Processing** — Data handling  

---

## 📦 Installation

### 1️⃣ Clone the Repository

```bash
git clone <your-repo-link>
cd <repo-name>
```

### 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 3️⃣ Run the Server

```bash
python app.py
```

Server will start at:

```
http://127.0.0.1:5000
```


---

## 🔎 API Endpoints

### 📌 Get All CVEs

```
GET /api/cves
```

Example:

```
http://127.0.0.1:5000/api/cves
```
<img width="1600" height="899" alt="image" src="https://github.com/user-attachments/assets/84f57d18-22d4-41f7-8619-010dbc81efbf" />

---

### 📌 Sort Vulnerabilities (Descending by CVSS v3 Score)

```
GET /api/cves?sort=score_v3&order=desc
```

Example:

```
http://127.0.0.1:5000/api/cves?sort=score_v3&order=desc
```
![WhatsApp Image 2026-02-25 at 1 43 58 PM](https://github.com/user-attachments/assets/c258e5fc-2ddc-45ce-9cea-4daf6b52ce94)

---

### 📌 Filter High-Severity Vulnerabilities

```
GET /api/cves?min_score=9
```

Example:

```
http://127.0.0.1:5000/api/cves?min_score=9
```
![WhatsApp Image 2026-02-25 at 1 44 47 PM](https://github.com/user-attachments/assets/bb474f38-4990-4ff1-8b2c-0d87e1c389bb)

---

### 📌 Filter by Year

```
GET /api/cves?year=<year>
```

Example:

```
http://127.0.0.1:5000/api/cves?year=1999
```
<img width="1600" height="899" alt="image" src="https://github.com/user-attachments/assets/75165afe-345b-4fd1-9a52-eaac948e9181" />

---

## 🎯 Use Cases

* Security analyst vulnerability triage  
* Threat intelligence dashboards  
* Risk prioritization automation  
* Cybersecurity research tools  
* SOC alert enrichment pipelines  

---

## 🧠 Learning Outcomes

This project demonstrates:

* API integration with real cybersecurity data  
* Backend filtering & sorting logic  
* Secure data processing  
* REST endpoint architecture  
* Practical vulnerability intelligence workflow  

---

## 📌 Future Improvements

🔹 Pagination for large CVE datasets  
🔹 Database caching for performance  
🔹 Authentication & rate limiting  
🔹 CVE visualization dashboard  
🔹 Real-time threat alert system  

---

## 👨‍💻 Author

**Pranesh**  
Game Developer • Cybersecurity Enthusiast • AR/AI Innovator  

---
