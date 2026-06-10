# SQL Injection and Password Cracking Lab

## Overview

This repository documents a hands-on cybersecurity laboratory focused on exploiting a SQL Injection vulnerability in DVWA (Damn Vulnerable Web Application), extracting password hashes from a database, and performing offline password cracking using John the Ripper.

The project demonstrates how insecure web applications and weak password storage mechanisms can lead to complete credential compromise.

In addition, the repository includes security analysis related to ransomware incident response and a Slowloris-like denial-of-service simulation performed in a controlled environment.

---

## Project Objectives

- Identify and exploit a SQL Injection vulnerability
- Enumerate database structure using UNION-based techniques
- Extract usernames and password hashes
- Analyze password storage mechanisms
- Perform offline password cracking
- Understand the risks of weak hashing algorithms
- Explore ransomware containment strategies
- Simulate HTTP service degradation through Slowloris-like behavior

---

## Laboratory Environment

### Attacker Machine
- Kali Linux

### Target Application
- DVWA (Damn Vulnerable Web Application)

### Target IP
- 192.168.50.101

### Security Level
- Low

### Tools Used
- DVWA
- Kali Linux
- John the Ripper
- SQL Injection Payloads
- Netcat
- Curl
- Python
- Linux Terminal Utilities

---

## Project 1 – SQL Injection Exploitation

### Initial Vulnerability Assessment

The SQL Injection module of DVWA was analyzed to verify improper input sanitization.

Initial payload testing confirmed that user input was directly processed by the backend SQL query, allowing manipulation of database operations.

Activities performed:

- SQL Injection validation
- Error-based testing
- UNION-based enumeration
- Column discovery
- Data extraction

---

### Database Enumeration

The vulnerable query structure was analyzed using ORDER BY techniques to determine the number of available columns.

This allowed successful UNION-based SQL Injection attacks and identification of reflected output fields.

Activities performed:

- Column enumeration
- UNION SELECT testing
- Database structure analysis

---

### Credential Extraction

After identifying the query structure, user accounts and password hashes were extracted directly from the backend database.

Recovered information included:

- Usernames
- MD5 password hashes

The extracted hashes were exported into a local file for offline analysis.

---

## Project 2 – Password Cracking with John the Ripper

### Hash Analysis

The extracted credentials were analyzed and identified as MD5 hashes.

Characteristics:

- 32-character hexadecimal format
- Fast hashing algorithm
- Weak against modern cracking techniques

---

### Offline Password Cracking

John the Ripper was used to perform offline password recovery.

Techniques involved:

- Dictionary attacks
- Rule-based transformations
- Automatic candidate generation

The exercise demonstrated how weak password choices combined with outdated hashing algorithms can lead to rapid credential compromise.

---

## Security Lessons Learned

### Risks Identified

- SQL Injection vulnerabilities
- Improper input validation
- Weak password hashing
- Credential exposure
- Insecure application design

### Recommended Mitigations

- Parameterized queries
- Input validation and sanitization
- Secure password storage
- Argon2
- bcrypt
- scrypt
- Principle of least privilege
- Security testing and code review

---

## Additional Security Exercise – WannaCry Incident Response

A separate analysis was conducted on the secure handling of a system infected by WannaCry ransomware.

Topics covered:

- Incident containment
- Host isolation
- Backup recovery strategies
- System reinstallation considerations
- Security hardening
- SMBv1 mitigation
- Post-incident recovery planning

This section focuses on defensive cybersecurity practices and incident response methodology.

---

## Additional Security Exercise – Slowloris-like Simulation

A controlled laboratory simulation was performed to observe the effects of slow HTTP connection saturation against a Metasploitable web service.

Activities included:

- HTTP availability testing
- TCP service monitoring
- Slowloris-like connection simulation
- Application-layer behavior analysis
- Service degradation observation

Key concepts demonstrated:

- Difference between TCP availability and HTTP responsiveness
- Application-layer denial-of-service behavior
- Resource exhaustion techniques
- Web service resilience testing

---

## Skills Demonstrated

- Web Application Security
- SQL Injection Testing
- Database Enumeration
- Password Hash Analysis
- John the Ripper
- Credential Security Assessment
- Incident Response Fundamentals
- Ransomware Containment
- Network Service Analysis
- Security Documentation
- Ethical Hacking Methodology

---

## Key Learning Outcomes

This project demonstrates the complete attack chain from web application exploitation to credential compromise.

By combining SQL Injection techniques, database extraction, password cracking, and security analysis, the laboratory highlights the importance of secure coding practices, modern password protection mechanisms, and effective defensive security controls.

---

## Disclaimer

All activities documented in this repository were performed exclusively in a controlled educational laboratory environment for cybersecurity training, research, and authorized testing purposes.

---

## Author

Nouman Javed Nizami

Cybersecurity Analyst | Web Application Security & Offensive Security Laboratory
