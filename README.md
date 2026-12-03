# Mediroza General Hospital — Black-Box Penetration Testing Report

A black-box penetration testing engagement conducted against **Mediroza General Hospital** (`https://medirozahospital.com`) as part of the **NetworkWalks Cybersecurity Program (Batch B084)**.

---

## Engagement Overview

| Detail | Information |
| :--- | :--- |
| **Author** | Bhavanasi Sreevathsa |
| **Program / Batch** | Cybersecurity Program — Batch B084 (NetworkWalks) |
| **Target** | Mediroza General Hospital (`https://medirozahospital.com`) |
| **Test Type** | Black-Box Penetration Test (Authorized Scope) |
| **Date** | 20 November 2026 |

---

## Attack Chain & Key Findings

1. **Reconnaissance & Enumeration**
   * Inspected `robots.txt` using `cURL` and uncovered three hidden directories: `/patient/`, `/staff/`, and `/old/`.
   * Identified valid user accounts on `/patient/login.php` via distinct error messages (`Username not found` vs. `Incorrect password`).

2. **Authentication Bypass (SQL Injection)**
   * Verified SQL injection on `/patient/login.php` by triggering a MySQL syntax error with a single quote (`admin'`).
   * Bypassed login authentication using the payload `admin' --` and downloaded three encrypted patient pathology reports.

3. **Password Cracking & Metadata Analysis**
   * Extracted password hashes from the three PDFs with `pdf2john` and cracked them via **John the Ripper** (`123456`, `password`, and `!@#$%^&`).
   * Decrypted the locked files using `qpdf` and inspected document metadata with `exiftool`, revealing an internal username (`j.malik`) and a comment pointing to a database backup in `/old/`.

4. **Database Backup Exposure**
   * Accessed `/old/` where directory listing was enabled, exposing `mediroza_db_backup_2019.sql`.
   * Downloaded and analyzed the plaintext SQL backup, extracting confidential staff salary records and shareholder details.

---

## Vulnerability Summary

| # | Vulnerability | Affected Endpoint / File | Severity |
| :- | :--- | :--- | :--- |
| 1 | SQL Injection (Authentication Bypass) | `/patient/login.php` | Critical |
| 2 | Directory Listing Enabled | `/old/` | Critical |
| 3 | Plaintext Database Backup Exposed | `mediroza_db_backup_2019.sql` | Critical |
| 4 | Weak PDF Encryption Passwords | `patient_report_*.pdf` | High |
| 5 | Username Enumeration | `/patient/login.php` | Medium |
| 6 | Sensitive Metadata Leakage | `patient_report_3.pdf` | Medium |

---

## Tools Used
