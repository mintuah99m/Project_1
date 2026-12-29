# 🛡️ Vulnerability Assessment & Penetration Testing (VAPT) Report
**Target Application:** Altoro Mutual Bank (`http://testfire.net/`)  
**Assessment Type:** Web Application VAPT  
**Methodology:** OWASP Web Security Testing Guide (WSTG) & OWASP Top 10  
**Submission Date:** December 31, 2026  

---

## 📑 Table of Contents
1. [Introduction](#1-introduction)
2. [Reconnaissance & Information Gathering](#2-reconnaissance--information-gathering)
3. [Vulnerability Analysis](#3-vulnerability-analysis)
4. [Exploitation & Proof of Concept (PoC)](#4-exploitation--proof-of-concept-poc)
5. [Risk Rating](#5-risk-rating)
6. [Recommendations](#6-recommendations)
7. [Conclusion](#7-conclusion)

---

## 1. Introduction

### 1.1 Assessment Objective
এই Vulnerability Assessment and Penetration Testing (VAPT) প্রজেক্টের মূল উদ্দেশ্য হলো **Altoro Mutual Bank (`http://testfire.net/`)** ওয়েব অ্যাপ্লিকেশনের বিদ্যমান নিরাপত্তা দুর্বলতাগুলো চিহ্নিত করা, সেগুলোর সম্ভাব্য ব্যবসায়িক ও কারিগরি প্রভাব (Impact) বিশ্লেষণ করা এবং সিস্টেমটিকে সুরক্ষিত করার জন্য কার্যকর সমাধান (Remediation) প্রদান করা।

### 1.2 Scope & Methodology
* **Target Scope:** `http://testfire.net/` (Web Application & Public Endpoints)
* **Testing Approach:** Black-Box এবং Grey-Box টেস্টিং পদ্ধতি।
* **Methodology:** আন্তর্জাতিকভাবে স্বীকৃত **OWASP Web Security Testing Guide (WSTG)** এবং **OWASP Top 10** স্ট্যান্ডার্ড অনুসরণ করে ধাপে ধাপে ইনফরমেশন গ্যাদারিং, ভালনারেবিলিটি অ্যানালাইসিস এবং রিস্ক রেটিং সম্পন্ন করা হয়েছে।

### 1.3 Assumptions & Limitations
* সম্পূর্ণ অ্যাসেসমেন্টটি একটি অনুমোদিত ডেমো এনভায়রনমেন্টে (HCL AppScan Demo Site) পরিচালিত হয়েছে।
* সিস্টেমের স্থিতিশীলতা বজায় রাখতে কোনো ধরনের Denial of Service (DoS) বা ডেটা ধ্বংসকারী (Destructive) পরীক্ষা চালানো হয়নি।

---

## 2. Reconnaissance & Information Gathering

### 2.1 Technologies Used
* **Web Server & Runtime:** Apache Tomcat / Java Servlet & JSP (AltoroJ Open-Source Architecture)
* **Frontend:** HTML, CSS, JavaScript
* **Transport Protocol:** HTTP (Port 80 - Unencrypted)
* **Assessment Tools:** Web Browser Developer Tools, Burp Suite, Wappalyzer

### 2.2 Visible Entry Points
অ্যাপ্লিকেশনটি পর্যবেক্ষণ করে নিচের ইনপুট ও ইন্টারঅ্যাকশন পয়েন্টগুলো চিহ্নিত করা হয়েছে:
* **Online Banking Login:** `/login.jsp` (ইউজারনেম ও পাসওয়ার্ড ইনপুট ফিল্ড)
* **Global Search Bar:** `/search.jsp` (`query` প্যারামিটার)
* **Feedback & Contact Form:** `/feedback.jsp`
* **Account Management:** `/bank/showAccount` ও `/bank/transfer.jsp`
* **API & Status Endpoints:** `/api/` (REST API) এবং সার্ভার স্ট্যাটাস চেক পেজ

### 2.3 Enumerated Information
* ওয়েবসাইটটি এনক্রিপশন ছাড়াই `HTTP` প্রোটোকলে চলছে।
* অ্যাপ্লিকেশনটির ফুটারে উল্লেখ রয়েছে যে এটি HCL Technologies দ্বারা প্রকাশিত ওপেন-সোর্স AltoroJ অ্যাপ্লিকেশন।
* অ্যাকাউন্ট হিস্ট্রি পেজে ক্রমিক সংখ্যাভিত্তিক অ্যাকাউন্ট আইডি (যেমন: `800003`) ব্যবহৃত হচ্ছে।

---

## 3. Vulnerability Analysis

### 3.1 [VULN-01] SQL Injection (Authentication Bypass)
* **Affected Endpoint:** Login Portal (`/login.jsp`)
* **Severity:** **Critical**
* **CVSS v3.1 Score:** `9.8` (`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`)
* **Description:** লগইন ফর্মের ইনপুট ফিল্ডগুলোতে সার্ভার-সাইড ইনপুট স্যানিটাইজেশন এবং Parameterized Queries ব্যবহার করা হয়নি। ইউজার ইনপুট সরাসরি ব্যাকএন্ড SQL কুয়েরির সাথে যুক্ত হওয়ার কারণে অথেনটিকেশন যাচাইকরণ প্রক্রিয়াটি বাইপাস করা সম্ভব হচ্ছে।
* **Impact:** বৈধ ক্রেডেনশিয়াল ছাড়াই অ্যাডমিনিস্ট্রেটিভ অ্যাকাউন্টে (`Edit Users` অ্যাক্সেসসহ) প্রবেশ, গ্রাহকের ব্যালেন্স দেখা এবং ফান্ড ট্রান্সফারের মাধ্যমে সম্পূর্ণ অ্যাকাউন্ট টেকওভারের ঝুঁকি তৈরি হয়েছে।

### 3.2 [VULN-02] Insecure Direct Object Reference (IDOR)
* **Affected Endpoint:** Account History (`/bank/showAccount?listAccounts=800003`)
* **Severity:** **High**
* **CVSS v3.1 Score:** `7.5` (`CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:N`)
* **Description:** অ্যাপ্লিকেশনটি অ্যাকাউন্টের তথ্য দেখানোর সময় URL-এর `listAccounts` প্যারামিটারের মাধ্যমে সরাসরি অ্যাকাউন্ট আইডি গ্রহণ করে, কিন্তু সার্ভার-সাইডে যাচাই করে না যে লগইন করা ইউজারটি উক্ত অ্যাকাউন্টের প্রকৃত মালিক কি না।
* **Impact:** যেকোনো সাধারণ ইউজার প্যারামিটারের সংখ্যা পরিবর্তন করে অন্য গ্রাহকের ব্যাংক অ্যাকাউন্ট নম্বর, বর্তমান ব্যালেন্স এবং লেনদেনের ইতিহাস দেখতে পারবে।

### 3.3 [VULN-03] Cross-Site Scripting (Reflected XSS)
* **Affected Endpoint:** Search Portal (`/search.jsp`)
* **Severity:** **Medium**
* **CVSS v3.1 Score:** `6.1` (`CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N`)
* **Description:** ওয়েবসাইটের সার্চ ফাংশনালিটিতে ইউজার ইনপুট (`query` প্যারামিটার) কোনো ধরনের স্যানিটাইজেশন বা আউটপুট এনকোডিং ছাড়াই সরাসরি ওয়েব পেজের HTML রেসপন্সে প্রদর্শন করা হয়।
* **Impact:** আক্রমণকারী ক্ষতিকর জাভাস্ক্রিপ্ট কোড চালিয়ে ভিকটিমের সেশন কুকি চুরি (Session Hijacking) এবং ফিশিং আক্রমণ পরিচালনা করতে পারে।

### 3.4 [VULN-04] Sensitive Data Exposure over Cleartext HTTP
* **Affected Endpoint:** Entire Application (`http://testfire.net/`)
* **Severity:** **Medium**
* **CVSS v3.1 Score:** `5.9` (`CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:N/A:N`)
* **Description:** সম্পূর্ণ ব্যাংকিং ওয়েব অ্যাপ্লিকেশনটি এনক্রিপ্টেড `HTTPS` প্রোটোকলের পরিবর্তে প্লেইনটেক্সট `HTTP` প্রোটোকলে পরিচালিত হচ্ছে।
* **Impact:** Man-in-the-Middle (MitM) আক্রমণের মাধ্যমে নেটওয়ার্ক ট্রাফিক স্নিফিং করে ইউজারনেম, পাসওয়ার্ড এবং সেশন টোকেন চুরি হওয়ার ঝুঁকি রয়েছে।

---

## 4. Exploitation & Proof of Concept (PoC)

### 4.1 Safe Verification & Evidence
* **Authentication Bypass & Privilege Escalation:** লগইন ফর্মে ইনপুট ভ্যালিডেশনের অনুপস্থিতি যাচাই করার পর কোনো বৈধ পাসওয়ার্ড ছাড়াই অ্যাডমিনিস্ট্রেটিভ ড্যাশবোর্ডে প্রবেশ করা সম্ভব হয়েছে, যেখানে বাম পাশের মেনুতে `ADMINISTRATION -> Edit Users` অপশন এবং `800003 Checking` অ্যাকাউন্টের ব্যালেন্স ও লেনদেনের তথ্য দৃশ্যমান হয়।
* **Screenshots / Supporting Evidence:**
  > ![Authentication Bypass & Admin Access PoC](screenshots/sqli_admin_bypass.png)  
  > *Figure 1: Successful Authentication Bypass showing Administrative privileges and Account History (`listAccounts=800003`).*

### 4.2 Ethical Testing Practices
* শনাক্তকৃত দুর্বলতাগুলো শুধুমাত্র রিড-অনলি এবং নন-ডেস্ট্রাকটিভ পদ্ধতির মাধ্যমে যাচাই করা হয়েছে।
* অ্যাপ্লিকেশনের মূল ডেটাবেস বা অন্য কোনো ব্যবহারকারীর তথ্যে কোনো পরিবর্তন করা হয়নি এবং কোনো সংবেদনশীল ডেটা সংরক্ষণ করা হয়নি।

---

## 5. Risk Rating

### 5.1 CVSS-Based Severity Summary

| ID | Vulnerability Name | Severity | CVSS v3.1 Score | Affected Component |
| :--- | :--- | :---: | :---: | :--- |
| **VULN-01** | SQL Injection (Authentication Bypass) | **Critical** | **9.8** | Login Portal (`/login.jsp`) |
| **VULN-02** | Insecure Direct Object Reference (IDOR) | **High** | **7.5** | Account History (`/bank/showAccount`) |
| **VULN-03** | Cross-Site Scripting (Reflected XSS) | **Medium** | **6.1** | Search Bar (`/search.jsp`) |
| **VULN-04** | Cleartext Transmission of Sensitive Info | **Medium** | **5.9** | Entire Web Application (`HTTP`) |

### 5.2 Business Impact Assessment
* **Financial & Operational Loss:** অননুমোদিত ফান্ড ট্রান্সফার ও অ্যাকাউন্ট টেকওভারের কারণে ব্যাংক এবং গ্রাহকদের সরাসরি আর্থিক ক্ষতির সম্মুখীন হতে হবে।
* **Regulatory & Legal Compliance:** গ্রাহকের ব্যক্তিগত ও আর্থিক তথ্য ফাঁস হওয়ায় ব্যাংকিং নিরাপত্তা নীতিমালা লঙ্ঘন ও আইনি জটিলতা তৈরি হতে পারে।
* **Reputational Damage:** নিরাপত্তা ত্রুটির কারণে গ্রাহকদের আস্থা নষ্ট হবে এবং প্রতিষ্ঠানের সুনাম ক্ষুণ্ণ হবে।

---

## 6. Recommendations

| Vulnerability | Remediation & Security Best Practices |
| :--- | :--- |
| **SQL Injection** | জাভা/JSP ব্যাকএন্ডে ডায়নামিক স্ট্রিং কনক্যাটেনেশনের পরিবর্তে অবশ্যই **Prepared Statements (Parameterized Queries)** ব্যবহার করতে হবে এবং ইনপুট ফিল্ডে স্ট্রিক্ট হোয়াইটলিস্টিং প্রয়োগ করতে হবে। |
| **IDOR** | প্রতিটি রিকোয়েস্ট প্রসেস করার আগে সার্ভার-সাইডে যাচাই করতে হবে যে অনুরোধকৃত `listAccounts` আইডিটি বর্তমান লগইন করা ইউজারের সাথে যুক্ত কি না। পাশাপাশি ক্রমিক নম্বরের বদলে র‍্যান্ডম UUID ব্যবহার করতে হবে। |
| **Reflected XSS** | ওয়েব পেজে ইউজার ইনপুট দেখানোর আগে **Context-Aware Output Encoding** প্রয়োগ করতে হবে, `Content-Security-Policy (CSP)` হেডার যুক্ত করতে হবে এবং সেশন কুকিতে `HttpOnly` ফ্ল্যাগ সেট করতে হবে। |
| **Cleartext HTTP** | সম্পূর্ণ ওয়েবসাইটে **HTTPS (TLS 1.2/1.3)** বাধ্যতামূলক করতে হবে, সকল HTTP ট্রাফিক HTTPS-এ রিডাইরেক্ট করতে হবে এবং `Strict-Transport-Security (HSTS)` ও `Secure` কুকি ফ্ল্যাগ সক্রিয় করতে হবে। |

---

## 7. Conclusion

### 7.1 Summary of Findings
Altoro Mutual Bank ওয়েব অ্যাপ্লিকেশনটির উপর পরিচালিত VAPT অ্যাসেসমেন্টে মোট **৪টি উল্লেখযোগ্য নিরাপত্তা দুর্বলতা** চিহ্নিত হয়েছে—যার মধ্যে ১টি **Critical**, ১টি **High** এবং ২টি **Medium** ঝুঁকিপূর্ণ।

### 7.2 Overall Security Posture
বর্তমানে অ্যাপ্লিকেশনটির সামগ্রিক নিরাপত্তা অবস্থা **অত্যন্ত ঝুঁকিপূর্ণ (Critical Risk Posture)** পর্যায়ে রয়েছে। ইনপুট ভ্যালিডেশনের অভাব, দুর্বল অ্যাক্সেস কন্ট্রোল এবং এনক্রিপশনবিহীন যোগাযোগ ব্যবস্থার কারণে যেকোনো আক্রমণকারী সহজেই সম্পূর্ণ সিস্টেমের নিয়ন্ত্রণ নিতে সক্ষম।

### 7.3 Final Assessment
উৎপাদন পরিবেশে (Production Environment) এই অ্যাপ্লিকেশনটি ব্যবহারের পূর্বে অবিলম্বে সকল ডেটাবেস কুয়েরিতে **Prepared Statements** প্রয়োগ, সার্ভার-সাইড **Authorization Check** নিশ্চিতকরণ, **Output Encoding** যুক্ত করা এবং সম্পূর্ণ সাইটে **HTTPS** বাধ্যতামূলক করার সুপারিশ করা হচ্ছে। ফিক্সগুলো বাস্তবায়নের পর একটি পুনঃমূল্যায়ন (Re-test) পরিচালনা করা জরুরি।

