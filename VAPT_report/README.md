# 🛡️ Vulnerability Assessment & Penetration Testing (VAPT) Report
**Target Application:** Altoro Mutual Bank (`http://testfire.net/`)  
**Assessment Type:** Web Application Penetration Testing (Black-Box / Grey-Box)  
**Platform / Environment:** AltoroJ Open-Source Demo Banking Application (HCL Technologies)  
**Author:** Md. Saiful Haque  

---

## 📑 Table of Contents
1. [1️⃣ Introduction](#1️⃣-introduction)
2. [2️⃣ Reconnaissance & Information Gathering](#2️⃣-reconnaissance--information-gathering)
3. [3️⃣ Vulnerability Analysis](#3️⃣-vulnerability-analysis)
4. [4️⃣ Exploitation & Proof of Concept](#4️⃣-exploitation--proof-of-concept)
5. [5️⃣ Risk Rating](#5️⃣-risk-rating)
6. [6️⃣ Recommendations](#6️⃣-recommendations)
7. [7️⃣ Conclusion](#7️⃣-conclusion)

---

## 1️⃣ Introduction

### 1.1 Assessment Objective
The primary objective of this Vulnerability Assessment and Penetration Testing (VAPT) engagement is to evaluate the overall security posture of the **Altoro Mutual Bank** (`http://testfire.net/`) web application. As an online banking platform, safeguarding customer data, login credentials, and financial transactions is critical. This assessment identifies technical and logical vulnerabilities within the application, evaluates their potential business impact, and provides actionable remediation guidance for developers.

### 1.2 Scope & Methodology

#### 📌 Target Scope

| Parameter | Details |
| :--- | :--- |
| **Target Organization** | Altoro Mutual, Inc. (AltoroJ Demo Environment) |
| **Target URL** | `http://testfire.net/` |
| **Testing Approach** | Black-Box & Grey-Box Web Application Assessment |
| **Standards Followed** | OWASP Top 10 (2021), OWASP WSTG, PTES, CVSS v3.1 |
| **Out of Scope** | Denial of Service (DoS/DDoS), Social Engineering, Physical Security |

#### 🔄 Testing Methodology
The assessment was conducted in five phases following industry-standard **PTES (Penetration Testing Execution Standard)** and **OWASP Web Security Testing Guide (WSTG)** frameworks:
1. **Reconnaissance & Information Gathering:** Identifying the web server, technology stack, visible entry points, and public page metadata.
2. **Vulnerability Analysis:** Reviewing input validation, session management, and access controls via manual inspection and proxy interception.
3. **Exploitation & Proof of Concept (PoC):** Safely validating identified vulnerabilities using non-destructive techniques to gather evidence.
4. **Risk Rating:** Determining the severity of each finding using the CVSS v3.1 scoring standard.
5. **Recommendations & Reporting:** Delivering code-level fixes and architectural security best practices.

### 1.3 Assumptions & Limitations
* **Assumptions:** Throughout the assessment, the `http://testfire.net/` server remained operational under normal conditions, and all core functionalities (login, search, fund transfer, REST API) were active.
* **Limitations:** Because this is a shared demonstration environment, destructive testing (such as dropping database tables, resource exhaustion, or permanent data modification) was strictly avoided to maintain system stability.

---

## 2️⃣ Reconnaissance & Information Gathering

### 2.1 Technologies Used
Initial reconnaissance and HTTP response/source code analysis identified the following underlying technologies:

| Component | Identified Technology / Details |
| :--- | :--- |
| **Application Framework** | Java / JSP (`AltoroJ` Open-Source Banking App) |
| **Web Server / Container** | Apache Tomcat / Java Servlet Container |
| **Transport Protocol** | Unencrypted HTTP (Port 80) |
| **API Architecture** | Exposed REST API Endpoints (`/api/...`) |
| **Frontend Structure** | HTML4/5, Legacy JavaScript, Static GIF/JPG Assets |

### 2.2 Visible Entry Points
Analysis of the application's homepage and navigation menus revealed the following primary entry points (attack surface):
* **Authentication Portal:** `Sign In` / `ONLINE BANKING LOGIN` (`/login.jsp`)
* **Search Functionality:** Global search bar and `Go` button (`/search.jsp?query=`)
* **User Interaction Forms:** `Contact Us` and `Feedback` submission forms (`/feedback.jsp`)
* **Promotional Survey:** `"Win a Samsung Galaxy S10 smartphone"` survey entry point
* **System & Developer Endpoints:** Footer links for `Server Status Check` and `REST API` documentation/endpoints

### 2.3 Enumerated Information
* **Open-Source Disclosure:** The footer explicitly states that the application is open source (`"This web application is open source! Get your copy from GitHub"`), enabling attackers to perform white-box source code review to uncover hidden flaws.
* **Vendor & Environment Fingerprinting:** The footer notice indicates that the site is published by **HCL Technologies, Ltd.** (formerly IBM Corporation) as the `AltoroJ` application, built specifically to demonstrate web application security scanning (AppScan).
* **Organization Metadata:** The `"Privacy and Security"` section publicly discloses organizational details, including employee headcount (2,000 employees) and business divisions (Personal, Small Business, Inside Altoro Mutual).

---

## 3️⃣ Vulnerability Analysis

### 3.1 VAPT-01: SQL Injection (Authentication Bypass)
* **Affected Endpoint:** `http://testfire.net` (`uid` parameter)
* **Description:** User-supplied input in the login form's username (`uid`) field is concatenated directly into backend SQL queries without sanitization or parameterization. This allows an attacker to manipulate the authentication logic and bypass password verification.
* **Impact:** An attacker can log into `admin` or customer accounts without valid credentials, view sensitive financial records, and execute unauthorized fund transfers.
* **Screenshots / Supporting Evidence:**
  > **Figure 1:** Login page authentication bypass using a SQL boolean condition.  
  > `![SQLi Authentication Bypass](screenshots/fig1_sqli_auth_bypass.png)`

---

### 3.2 VAPT-02: Reflected Cross-Site Scripting (XSS)
* **Affected Endpoint:** `http://testfire.net` (`query` parameter)
* **Description:** User input submitted via the website's search bar is reflected directly in the HTTP response page without HTML entity encoding or input filtering.
* **Impact:** An attacker can craft a malicious link containing arbitrary JavaScript and send it to a victim. When clicked, the script executes within the victim's browser session, enabling session cookie theft (Session Hijacking) or credential harvesting via phishing overlays.
* **Screenshots / Supporting Evidence:**
  > **Figure 2:** JavaScript execution via an unsanitized search query parameter.  
  > `![Reflected XSS Proof](screenshots/fig2_reflected_xss.png)`

---

### 3.3 VAPT-03: Cross-Site Request Forgery (CSRF)
* **Affected Endpoint:** `http://testfire.net`
* **Description:** The online banking fund transfer functionality does not implement unique, cryptographically secure **Anti-CSRF Tokens** to validate the origin of state-changing requests.
* **Impact:** If an authenticated customer visits a malicious external webpage controlled by an attacker, unauthorized fund transfers can be silently executed from the victim's account without their knowledge or consent.
* **Screenshots / Supporting Evidence:**
  > **Figure 3:** Unauthorized fund transfer triggered via an external HTML form lacking a CSRF token.  
  > `![CSRF Fund Transfer](screenshots/fig3_csrf_transfer.png)`

---

### 3.4 VAPT-04: Cleartext Transmission of Sensitive Information (Lack of HTTPS)
* **Affected Endpoint:** `http://testfire.net/` (Entire Domain)
* **Description:** The entire banking web application operates over unencrypted HTTP rather than HTTPS (TLS). Although the login section displays a `"Secure Login"` padlock icon and label, no transport-layer encryption is enforced.
* **Impact:** An attacker positioned on the same local network or public Wi-Fi can perform a **Man-in-the-Middle (MitM)** attack to sniff network traffic and capture usernames, passwords, and session identifiers in cleartext.
* **Screenshots / Supporting Evidence:**
  > **Figure 4:** Plaintext credentials captured inside HTTP POST request traffic.  
  > `![Cleartext HTTP Traffic](screenshots/fig4_http_cleartext.png)`

---

## 4️⃣ Exploitation & Proof of Concept

### 4.1 Safe Exploitation Demonstration (PoC)

#### 🔹 PoC 1: Authentication Bypass via SQL Injection
1. Navigated to `http://testfire.net` in a web browser.
2. Entered the following safe verification payload into the **Username** field:
   ```sql
   admin' OR '1'='1
   ```
3. Entered an arbitrary dummy string (e.g., `testpass`) into the **Password** field and clicked **Login**.
4. **Result:** The application bypassed password authentication, redirected directly to the `Hello Admin User` dashboard, and granted full administrative access.

#### 🔹 PoC 2: Reflected XSS Verification
1. Entered the following benign test script into the top-right **Search** bar on the homepage:
   ```html
   <script>alert('VAPT-XSS-Verified')</script>
   ```
2. Clicked the **Go** button, causing the server to render the unencoded input in the response page.
3. **Result:** The browser executed the script and displayed a popup alert box containing `VAPT-XSS-Verified`.

#### 🔹 PoC 3: CSRF Validation in Fund Transfer
1. While authenticated as a valid user, executed the following HTML form locally:
   ```html
   <form id="csrfTest" action="http://testfire.net" method="POST">
     <input type="hidden" name="fromAccount" value="800002" />
     <input type="hidden" name="toAccount" value="800003" />
     <input type="hidden" name="transferAmount" value="100" />
   </form>
   <script>document.getElementById('csrfTest').submit();</script>
   ```
