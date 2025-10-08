# 💡 TFE Ideas — Security Projects (EPHEC 2025)

This document presents three potential **TFE (Travail de Fin d’Études)** topics focused on **Cybersecurity**.  
Each project combines technical challenge, originality, and practical demonstration — fully aligned with EPHEC’s TFE expectations.

---

## 🔹 Idea 2 — Mini Pentesting Platform: Web Attack Simulation & Defense

### 🎯 Theme
Ethical Hacking / Web Security (OWASP Top 10)

### 🧩 Problem Statement
How can we provide a simple, educational platform to simulate and analyze common web vulnerabilities (XSS, SQL Injection, CSRF, etc.) for training and awareness purposes?

### 💡 Objective
Build a **web-based platform** that allows users to test, exploit, and fix simulated vulnerabilities in a safe environment.

### ⚙️ Implementation
- **Backend:** Node.js or Python Flask  
- **Frontend:** Basic web interface (HTML/React)  
- Simulate common vulnerabilities (XSS, SQLi, etc.)  
- Add a **logging system** to track all “attacks” (requests, payloads, user info)  
- Provide a “secured version” with explanations of applied mitigations

### 🧠 Added Value
- Educational and interactive environment  
- Helps students and SMEs understand basic security flaws  
- Combines development, security testing, and documentation

### 💪 Difficulty Level
🟧 Medium+ — requires understanding of OWASP Top 10 vulnerabilities and web security best practices

---

## 🔹 Idea 3 — IoT Network Intrusion Detection & Isolation System

### 🎯 Theme
Network Security / IoT / Defensive Cybersecurity

### 🧩 Problem Statement
How can we detect and automatically isolate a compromised IoT device in a small local network?

### 💡 Objective
Design and prototype a **lightweight IDS (Intrusion Detection System)** for home or small business networks integrating IoT devices.

### ⚙️ Implementation
- Use **Raspberry Pi** or virtual machines to simulate IoT devices  
- Sniff traffic (e.g., using **Scapy**, **Suricata**, or **Wireshark**)  
- Detect anomalies: suspicious IPs, excessive requests, abnormal packet patterns  
- Automatically isolate the compromised device (via firewall or VLAN)  
- Optional: small **dashboard** showing alerts in real time

### 🧠 Added Value
- Real-world IoT security concern  
- Combines network engineering, automation, and monitoring  
- Demonstrates ability to integrate open-source tools into a working prototype

### 💪 Difficulty Level
🟥 Advanced — networking and scripting knowledge required, but manageable for a motivated student

---

## 🔹 Idea 5 — Anti-Phishing Awareness Platform

### 🎯 Theme
Human Security / Awareness & Education

### 🧩 Problem Statement
How can we help company employees recognize phishing attempts through a controlled, educational simulation platform?

### 💡 Objective
Develop an **internal phishing training platform** that sends simulated phishing emails, tracks user interactions, and provides awareness feedback.

### ⚙️ Implementation
- **Backend:** Node.js or Flask  
- **Frontend:** Simple dashboard (HTML/React)  
- Send simulated phishing campaigns to test accounts  
- Track clicks, logins, and responses  
- Display statistics and personalized advice  
- Optional: short awareness quiz after each campaign

### 🧠 Added Value
- Practical and ethical project that addresses real company issues  
- Mixes technical development, UX, and social engineering prevention  
- Useful deliverable that can be reused for training

### 💪 Difficulty Level
🟨 Medium — mostly development and UI design, plus basic SMTP/email understanding

---

## 🧭 Summary Table

| # | Title | Domain | Complexity | Demo Style | Key Skills |
|---|--------|---------|-------------|-------------|-------------|
| 2 | Mini Pentesting Platform | Web / Ethical Hacking | 🟧 Medium+ | Web demo (attacks & fixes) | OWASP, Node/Python, frontend |
| 3 | IoT IDS & Isolation | Network / IoT | 🟥 Advanced | Real-time alert dashboard | Network, Scapy/Suricata, automation |
| 5 | Anti-Phishing Platform | Awareness / Education | 🟨 Medium | Email + dashboard | Node/Python, SMTP, UX |

---

### 🧾 Author
**Saad ZEBIRI**  
Bachelor 3 – IT Student, EPHEC Louvain-la-Neuve  
**Theme:** Cybersecurity & Applied Security Engineering  
**Year:** 2025

---

> _These ideas are open for refinement based on supervisor feedback.  
> Each can evolve into a complete TFE with theoretical analysis, methodology, and practical demonstration._
