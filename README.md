# Team Name
Sheruu🦁
# Team Members
Eshwar B D, Yashwanth Gowda H K, Devraj Lambani, Ali Akbar
# 🔍 VERIFY IT – Digital Forensic Investigation Platform

<p align="center">
  <h2>VERIFY IT</h2>
  <b>Digital Evidence Management | Forensic Analysis | Evidence Integrity</b>
</p>

<p align="center">
  A Full-Stack Digital Forensic Investigation Platform
</p>

---

## 📌 About the Project

VERIFY IT is a digital forensic investigation and evidence management platform designed to help forensic departments manage investigation cases, examine digital evidence, verify file integrity, and maintain investigation records.

The platform provides a centralized system for registering cases, uploading digital evidence, generating SHA-256 hashes, checking evidence integrity, and accessing case reports.

## 🎯 Objectives

- Digitize forensic department workflows.
- Simplify investigation case management.
- Securely organize digital evidence.
- Verify evidence integrity using SHA-256.
- Maintain evidence activity records.
- Support AI-assisted forensic examination.
- Generate organized investigation reports.

## ✨ Features

### 1. Case Management
- Create and register investigation cases.
- Store case descriptions and categories.
- Search and view registered cases.
- Access individual case details.

### 2. Digital Evidence Management
- Upload digital evidence files.
- Associate evidence with investigation cases.
- Record submitter information.
- Display basic file information.

### 3. SHA-256 Integrity Verification
- Generate SHA-256 hashes for uploaded files.
- Compare files against previously recorded hashes.
- Identify matching and mismatching files.
- Support digital evidence integrity checking.

### 4. Image Metadata Analysis
- Extract basic image information.
- Display available image metadata.
- Support preliminary image examination.

### 5. Activity Logging
- Record case-related activities.
- Maintain evidence event records.
- Improve investigation traceability.

### 6. Case Reports
- Retrieve investigation summaries.
- View evidence information.
- Export case information in JSON format.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend |
| Vite | Frontend development |
| JavaScript | Application logic |
| CSS | User interface styling |
| Python | Backend |
| FastAPI | REST API |
| SQLite | Database |
| Pillow | Image metadata |
| hashlib | SHA-256 hashing |

---

## 🏗️ Project Structure

```text
VERIFY-IT/
│
├── backend/
│   ├── __init__.py
│   └── main.py
│
├── frontend/
│   ├── index.html
│   ├── package.json
│   ├── .env.example
│   └── src/
│       ├── App.jsx
│       ├── main.jsx
│       └── styles.css
│
├── requirements.txt
├── .gitignore
└── README.md
