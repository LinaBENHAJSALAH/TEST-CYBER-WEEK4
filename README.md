# Networkwalks – Week 4 | Web Application Penetration Testing

**Project:** Mediroza General Hospital – Penetration Testing & Vulnerability Assessment  
**Program:** Cybersecurity & Ethical Hacking Internship  
**Organization:** Networkwalks  
**Batch:** B082  
**Week:** 04

---

## 📌 Project Overview

This project focused on conducting a **Black Box Penetration Testing assessment** against a simulated hospital web infrastructure, Mediroza General Hospital.

The objective was to assess the security of the web application, identify potential vulnerabilities, evaluate information exposure risks, and document findings with appropriate remediation recommendations.

The assessment followed three main milestones, covering initial access assessment, document security analysis, and deep reconnaissance.

## 🎯 Project Objectives

- Assess authentication mechanisms and identify weaknesses.
- Evaluate input validation and SQL injection risks.
- Review PDF encryption and document protection.
- Identify information disclosure through file metadata.
- Assess exposed directories and backup-related security risks.
- Document vulnerabilities and propose remediation measures.

## 🔍 Assessment Methodology

### M1 – Initial Access Assessment

- Web reconnaissance and analysis of `robots.txt`.
- Identification of the patient portal login interface.
- Username enumeration assessment.
- SQL injection vulnerability assessment.
- Evaluation of authentication and access-control weaknesses.

### M2 – Document Encryption & Protection

- Assessment of password-protected PDF documents.
- Evaluation of password strength.
- Review of document confidentiality and access-control mechanisms.
- Analysis of risks associated with weak document protection.

### M3 – Deep Reconnaissance

- PDF metadata analysis using ExifTool.
- Identification of information disclosure through document metadata.
- Assessment of directory listing misconfiguration.
- Identification of exposed legacy backup resources.
- Evaluation of potential sensitive information exposure.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| cURL | Web reconnaissance |
| Browser | Web application assessment |
| ExifTool | PDF metadata analysis |
| QPDF | Document security analysis |
| PDF analysis tools | Encryption assessment |
| Networkwalks utilities | Hash and password-strength assessment |

## ⚠️ Key Security Findings

The assessment identified several security weaknesses:

| Vulnerability | Risk Level |
|---|---|
| Username Enumeration | Medium |
| SQL Injection | Critical |
| Insufficient Document Access Control | High |
| Weak PDF Password Protection | High |
| Sensitive Metadata Disclosure | Medium |
| Directory Listing & Backup Exposure | Critical |

## 🖼️ Screenshots & Evidence

This repository contains screenshots documenting the assessment methodology, observations, and results.

### M1 – Initial Access Assessment

Add your screenshots here:

![M1 Screenshot](screenshots/M1/initial-access.png)

### M2 – Document Encryption & Protection

Add your screenshots here:

![M2 Screenshot](screenshots/M2/document-security.png)

### M3 – Deep Reconnaissance

Add your screenshots here:

![M3 Screenshot](screenshots/M3/metadata-analysis.png)

![M3 Backup Exposure](screenshots/M3/backup-exposure.png)

*Replace these example image paths with your actual screenshots.*

## 📄 Final Penetration Testing Report

The complete Week 4 technical report is available here:

**[Mediroza General Hospital – Pentest Report](report/Week_4_Networkwalks_Pentest_Report.docx)**

The report includes the assessment methodology, identified vulnerabilities, risk levels, security impacts, and remediation recommendations.

## 🛡️ Security Recommendations

- Implement parameterized SQL queries.
- Use consistent authentication error messages.
- Enforce server-side authorization checks.
- Strengthen document encryption and password policies.
- Remove sensitive metadata before document distribution.
- Disable directory listing.
- Store database backups outside public web directories.
- Monitor access to sensitive resources.

## 📚 Learning Outcomes

Through this practical exercise, I strengthened my understanding of:

- Black Box Penetration Testing methodology.
- Web application vulnerabilities and authentication security.
- SQL injection risks.
- Document encryption and password security.
- Metadata analysis and information disclosure.
- Vulnerability assessment and professional security reporting.

## ⚖️ Disclaimer

This project was conducted as part of the Networkwalks educational cybersecurity training program using an authorized simulated assessment environment.

All testing activities must be performed only on systems for which explicit authorization has been granted.

Sensitive credentials, personal information, and confidential database records are intentionally excluded from this repository.

---

**Author:** Lina BEN HAJ SALAH  
**Program:** Networkwalks – Cybersecurity & Ethical Hacking Internship  
**Week 4 | Batch B082**
