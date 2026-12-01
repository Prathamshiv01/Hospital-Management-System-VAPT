# Hospital Management System – Web Application VAPT

## Project Overview

This project involved conducting a Vulnerability Assessment and Penetration Testing (VAPT) exercise on a locally hosted Hospital Management System (HMS).

The objective was to identify security weaknesses, evaluate access controls, test application security, document findings, and provide remediation recommendations.

## Objectives

- Identify common web application vulnerabilities.
- Assess authentication and authorisation mechanisms.
- Test role-based access controls.
- Evaluate input validation and session management.
- Document security findings with supporting evidence.
- Recommend suitable remediation measures.

## Application Environment

- Application: Hospital Management System
- Environment: Local testing environment
- Server: Apache
- Backend: PHP
- Database: MariaDB
- Testing Tool: Burp Suite Professional

## Tools Used

- Burp Suite Professional
- Web Browser
- Manual HTTP Request Testing
- OWASP Top 10

## Security Testing Performed

The assessment covered areas including:

- SQL Injection
- Cross-Site Scripting (XSS)
- Cross-Site Request Forgery (CSRF)
- Broken Access Control
- Insecure Direct Object References (IDOR)
- Session Management
- Security Misconfiguration
- Information Disclosure
- Business Logic Testing

## User Roles Tested

- Patient
- Doctor
- Receptionist
- Administrator

## Project Documentation

- [Project Overview](01_Project_Documentation/Project_Overview.md)
- [Final VAPT Report (PDF)](04_Final_Report/HMS_VAPT_Final_Report_01.pdf)
- [HMS Vulnerability Findings Tracker](02_Findings/HMS_Findings_Tracker.xlsx)

The report provides the assessment overview, documented vulnerabilities, supporting observations, and remediation recommendations.

The Excel tracker provides a structured record of the identified security findings.

## Key Learning Outcomes

- Practical experience in web application security testing.
- Understanding of HTTP requests and responses.
- Hands-on experience with Burp Suite Proxy and Repeater.
- Identification and documentation of security vulnerabilities.
- Understanding of OWASP-based testing methodologies.
- Preparation of professional VAPT reports.

## Disclaimer

This project was conducted in a controlled local testing environment for educational and cybersecurity learning purposes. The findings and evidence are shared in sanitised form. No real patient information or production system credentials are included.
