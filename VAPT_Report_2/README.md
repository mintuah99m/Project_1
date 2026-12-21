# 🛡️ Vulnerability Assessment and Penetration Testing (VAPT) Report

**Target Application:** Altoro Mutual Online Banking (`http://testfire.net/`)  
**Application Type:** Open-Source Demo Web Application (AltoroJ by HCL Technologies)  
**Assessment Date:** December 22, 2026  
**Prepared By:** `[Your Name]`  
**Document Version:** `1.0`  

---

## 📑 Table of Contents
1. [Introduction](#1️⃣-introduction)
2. [Reconnaissance & Information Gathering](#2️⃣-reconnaissance--information-gathering)
3. [Vulnerability Analysis](#3️⃣-vulnerability-analysis)
4. [Exploitation & Proof of Concept (PoC)](#4️⃣-exploitation--proof-of-concept-poc)
5. [Risk Rating & Impact Assessment](#5️⃣-risk-rating--impact-assessment)
6. [Recommendations & Remediation](#6️⃣-recommendations--remediation)
7. [Conclusion](#7️⃣-conclusion)

---

## 1️⃣ Introduction

### 🎯 Assessment Objective
The primary objective of this Vulnerability Assessment and Penetration Testing (VAPT) engagement is to evaluate the security posture of the **Altoro Mutual (`http://testfire.net/`)** web application, identify exploitable security flaws across its authentication, input handling, and API endpoints, and provide actionable remediation strategies to mitigate business and technical risks.

### 🔍 Scope & Methodology
* **In-Scope:**
  * Primary Web Application: `http://testfire.net/`
  * Authentication Portal (`/login.jsp`), Search Function (`/search.jsp`), Feedback Form (`/feedback.jsp`), Fund Transfer (`/bank/transfer.jsp`), and REST API endpoints (`/api/`).
* **Out-of-Scope:**
  * Denial of Service (DoS/DDoS) attacks, infrastructure-level hosting attacks, and automated brute-forcing that could degrade site availability.
* **Testing Methodology:**
  The assessment was conducted using a **Grey-Box** testing approach following industry-standard frameworks, including the **OWASP Web Security Testing Guide (WSTG)**, **OWASP Top 10**, and **PTES (Penetration Testing Execution Standard)**.

### ⚠️ Assumptions & Limitations
* **Assumptions:** `http://testfire.net/` is an intentionally vulnerable web application (AltoroJ) published by HCL Technologies for security testing and demonstration purposes. All tests were conducted under the assumption of authorized educational/assessment use.
* **Limitations:** Testing was restricted to non-destructive payloads to maintain application stability for concurrent users.

---

## 2️⃣ Reconnaissance & Information Gathering

### 🛠️ Technologies Used
Passive and active reconnaissance using browser inspection, `WhatWeb`, and `Wappalyzer` revealed the following technology stack:

| Component | Detected Technology & Details |
| :--- | :--- |
| **Application Name** | AltoroJ (Open-Source Banking Demo) |
| **Backend Language / Framework** | Java / JSP (`*.jsp` endpoints) |
| **Web / Application Server** | Apache Tomcat / Apache Coyote |
| **API Architecture** | REST API (Swagger/OpenAPI documentation exposed) |
| **Transport Protocol** | HTTP (Port 80 — Unencrypted) |

### 🚪 Visible Entry Points
* **Online Banking Login:** `http://testfire.net` (`uid` and `passw` parameters)
* **Global Search Bar:** `http://testfire.net` (`query` parameter)
* **Customer Feedback Form:** `http://testfire.net` (`name`, `email_addr`, `subject`, `comments` parameters)
* **Account & Fund Transfer Portal:** `http://testfire.net` (Post-authentication)
* **REST API & Server Status:** `/api/` and `/status_check.jsp`

### 📋 Enumerated Information
* **Public Endpoints & Directories:**
  * `/login.jsp` — User and Admin authentication portal.
  * `/feedback.jsp` — Interactive form vulnerable to client-side script injection.
  * `/search.jsp` — Unsanitized search parameter reflecting user input.
  * `/swagger/index.html` (or `/api/`) — Exposed API documentation detailing backend endpoints.
* **Default / Demo Credentials:**
  * Administrative and standard demo accounts (`admin`, `jsmith`) exist within the application backend.

---

## 3️⃣ Vulnerability Analysis

### 📌 Identified Vulnerabilities

| ID | Vulnerability Name | Affected Endpoint / Parameter | Severity | CVSS v3.1 Score |
| :--- | :--- | :--- | :--- | :--- |
| **VULN-01** | Authentication Bypass via SQL Injection (SQLi) | `/doLogin` (`uid` parameter) | 🔴 Critical | `9.8` |
| **VULN-02** | Reflected Cross-Site Scripting (XSS) | `/search.jsp` (`query` parameter) | 🟠 High | `7.1` |
| **VULN-03** | Stored Cross-Site Scripting (XSS) | `/sendFeedback` (`comments` parameter) | 🟠 High | `8.0` |
| **VULN-04** | Cross-Site Request Forgery (CSRF) | `/bank/doTransfer` | 🟠 High | `7.5` |
| **VULN-05** | Cleartext Transmission of Sensitive Data (No HTTPS) | Entire Application (`http://`) | 🟡 Medium | `5.9` |

---

### 🔎 Vulnerability Description & Impact

#### **[VULN-01] Authentication Bypass via SQL Injection**
* **Description:** The login handler (`/doLogin`) concatenates user-supplied input from the `uid` field directly into a backend SQL query without sanitization or parameterized queries.
* **Impact:** An unauthenticated attacker can bypass login authentication completely and gain full administrative access (`admin` dashboard), view sensitive financial records, and execute unauthorized transactions.
* **Supporting Evidence:**
  > ![SQL Injection Login Bypass](screenshots/vuln-01-sqli-login.png)
  > *Figure 1: Successful authentication into the Administrative Dashboard using a boolean-based SQL payload.*

#### **[VULN-02] Reflected Cross-Site Scripting (XSS)**
* **Description:** The search functionality at `/search.jsp` reflects the value of the `query` parameter directly into the HTML response without proper output encoding.
* **Impact:** An attacker can craft a malicious URL containing JavaScript and trick an authenticated user into clicking it, leading to session hijacking, credential harvesting, or unauthorized actions on behalf of the victim.
* **Supporting Evidence:**
  > ![Reflected XSS](screenshots/vuln-02-reflected-xss.png)
  > *Figure 2: Arbitrary JavaScript execution triggered via the search query parameter.*

#### **[VULN-03] Stored Cross-Site Scripting (XSS)**
* **Description:** The customer feedback submission form (`/sendFeedback`) stores user input in the application without sanitization and renders it unescaped when reviewed.
* **Impact:** Malicious scripts execute automatically in the browser of any administrator or user viewing the submitted feedback, resulting in privilege escalation or session takeover.
* **Supporting Evidence:**
  > ![Stored XSS](screenshots/vuln-03-stored-xss.png)
  > *Figure 3: Persistent script payload rendered inside the feedback response page.*

#### **[VULN-04] Cross-Site Request Forgery (CSRF) in Fund Transfer**
* **Description:** The fund transfer mechanism (`/bank/doTransfer`) relies solely on session cookies for authentication and lacks anti-CSRF tokens (`SameSite` cookie attributes or unique request tokens).
* **Impact:** If an authenticated user visits a malicious external webpage, that page can silently submit a forged fund transfer request from the victim's bank account.
* **Supporting Evidence:**
  > ![CSRF Transfer](screenshots/vuln-04-csrf.png)
  > *Figure 4: Unauthorized fund transfer executed via forged cross-origin request.*

#### **[VULN-05] Cleartext Transmission of Sensitive Information**
* **Description:** The entire web application operates over unencrypted HTTP (`http://testfire.net/`) without enforcing HTTPS/TLS.
* **Impact:** Usernames, passwords, session cookies, and financial details are transmitted in plaintext and can be intercepted by an attacker on the same network via Man-in-the-Middle (MitM) sniffing.
* **Supporting Evidence:**
  > ![HTTP Cleartext](screenshots/vuln-05-http.png)
  > *Figure 5: Plaintext credentials captured in transit over HTTP.*

---

## 4️⃣ Exploitation & Proof of Concept (PoC)

### 🧪 Safe Exploitation Demonstration

#### **PoC 1: SQL Injection Authentication Bypass (`VULN-01`)**
1. Navigate to `http://testfire.net`.
2. In the **Username** field, enter the following boolean payload:
   ```sql
   admin' OR '1'='1
   ```
3. Enter any random string (e.g., `password`) in the **Password** field and click **Login**.
4. **Result:** The application authenticates the session as `admin` and redirects to `/bank/main.jsp`.

#### **PoC 2: Reflected XSS (`VULN-02`)**
1. Navigate to the homepage (`http://testfire.net/`) and locate the top-right **Search** bar.
2. Submit the following benign JavaScript payload:
   ```html
   <script>alert('XSS-Verified: ' + document.domain)</script>
   ```
3. **Result:** The browser executes the script and displays an alert box containing `testfire.net`.

#### **PoC 3: Stored XSS (`VULN-03`)**
1. Navigate to `http://testfire.net`.
2. Fill in the required fields and insert the following payload into the **Question/Comment** field:
   ```html
   <script>alert('Stored-XSS')</script>
   ```
3. Click **Submit**.
4. **Result:** The payload is stored and executes immediately upon rendering the confirmation/view page.

### 🛡️ Ethical Testing Practices
* Only benign proof-of-concept payloads (`alert()`, `' OR '1'='1`) were utilized to confirm exploitability.
* No automated brute-force tools, destructive SQL commands (`DROP`, `DELETE`), or persistent defacement payloads were executed.
* All testing was strictly limited to verifying vulnerabilities for documentation and remediation purposes.

---

## 5️⃣ Risk Rating & Impact Assessment

### 📊 CVSS-based Severity Classification
Vulnerabilities were scored using the **Common Vulnerability Scoring System (CVSS v3.1)**:

* 🔴 **Critical (9.0 – 10.0):** Immediate threat allowing full system or administrative compromise without authentication (`VULN-01`).

