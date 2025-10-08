# 💡 Idées de TFE – Sécurité Informatique (EPHEC 2025)

Ce document présente trois idées potentielles de **Travail de Fin d’Études (TFE)** orientées vers la **cybersécurité**.  
Chaque sujet combine un **défi technique**, une **valeur ajoutée réelle** et une **démonstration pratique** — en accord avec les attentes du TFE à l’EPHEC.

---

## 🔹 Idée 2 — Mini-plateforme de pentesting : simulation d’attaques web et défenses

### 🎯 Thème
Ethical Hacking / Sécurité des applications web (OWASP Top 10)

### 🧩 Problématique
Comment proposer une plateforme simple et éducative permettant de simuler et d’analyser les vulnérabilités web courantes (XSS, injection SQL, CSRF, etc.) à des fins de formation et de sensibilisation ?

### 💡 Objectif
Développer une **plateforme web d’entraînement** qui permet aux utilisateurs de :
- tester des failles courantes,  
- comprendre leur fonctionnement,  
- appliquer des correctifs,  
- visualiser les attaques via un module de logs.

### ⚙️ Mise en œuvre
- **Backend :** Node.js ou Python Flask  
- **Frontend :** interface web simple (HTML/React)  
- Simulation de failles connues (XSS, SQLi, etc.)  
- Ajout d’un **système de logs** pour tracer les tentatives d’attaque (requêtes, payloads, IP)  
- Fournir une version “corrigée” avec explications techniques

### 🧠 Valeur ajoutée
- Plateforme éducative et interactive  
- Outil concret de démonstration et de sensibilisation  
- Combine développement, sécurité et pédagogie

### 💪 Niveau de difficulté
🟧 Moyen+ — nécessite de bonnes bases en développement web et en sécurité (OWASP Top 10)

---

## 🔹 Idée 3 — Système de détection et d’isolation d’intrusion dans un réseau IoT

### 🎯 Thème
Sécurité réseau / Internet des objets (IoT) / Cybersécurité défensive

### 🧩 Problématique
Comment détecter et isoler automatiquement un objet connecté compromis dans un petit réseau local ?

### 💡 Objectif
Concevoir et prototyper un **mini système IDS (Intrusion Detection System)** capable de surveiller le trafic réseau d’appareils IoT et d’isoler ceux dont le comportement devient suspect.

### ⚙️ Mise en œuvre
- Utilisation de **Raspberry Pi** ou de machines virtuelles pour simuler des objets connectés  
- Analyse du trafic réseau (via **Scapy**, **Suricata** ou **Wireshark**)  
- Détection d’anomalies : connexions inhabituelles, trafic vers IP douteuses, suractivité réseau  
- Isolement automatique de l’appareil compromis (via pare-feu ou VLAN)  
- Optionnel : tableau de bord web affichant les alertes en temps réel

### 🧠 Valeur ajoutée
- Sujet d’actualité : sécurité des objets connectés  
- Allie réseau, cybersécurité et automatisation  
- Montre la capacité à intégrer des outils open-source dans un prototype fonctionnel

### 💪 Niveau de difficulté
🟥 Avancé — bonnes connaissances en réseau et scripting nécessaires, mais réalisable avec motivation et planification

---

## 🔹 Idée 5 — Plateforme de sensibilisation au phishing

### 🎯 Thème
Sécurité humaine / Sensibilisation & formation

### 🧩 Problématique
Comment aider les employés d’une entreprise à reconnaître les tentatives de phishing à travers une plateforme de simulation contrôlée et éducative ?

### 💡 Objectif
Créer une **plateforme interne de formation** permettant :
- d’envoyer de faux e-mails de phishing,  
- d’observer les réactions (clics, saisies, signalements),  
- d’analyser les résultats,  
- et de proposer des conseils ou mini-quizz de sensibilisation.

### ⚙️ Mise en œuvre
- **Backend :** Node.js ou Flask  
- **Frontend :** tableau de bord simple (HTML/React)  
- Envoi d’e-mails simulés à des comptes de test  
- Suivi des clics et des interactions  
- Génération de statistiques et de recommandations  
- Option : quiz interactif à la fin de chaque campagne

### 🧠 Valeur ajoutée
- Projet concret, éthique et utile pour les entreprises  
- Allie technique, interface utilisateur et pédagogie  
- Résultat exploitable pour la formation continue

### 💪 Niveau de difficulté
🟨 Moyen — principalement du développement web et de la logique applicative, avec notions de mail (SMTP)

---

## 🧭 Tableau récapitulatif

| # | Titre | Domaine | Complexité | Type de démo | Compétences clés |
|---|--------|----------|-------------|---------------|------------------|
| 2 | Mini-plateforme de pentesting | Web / Ethical Hacking | 🟧 Moyen+ | Web (attaques & correctifs) | OWASP, Node/Python, frontend |
| 3 | IDS & Isolation IoT | Réseau / IoT | 🟥 Avancé | Dashboard temps réel | Réseaux, Scapy/Suricata, automatisation |
| 5 | Plateforme anti-phishing | Sensibilisation / Éducation | 🟨 Moyen | Email + dashboard | Node/Python, SMTP, UX |

---

### ✍️ Auteur
**Saad ZEBIRI**  
Étudiant en 3e année – Bachelier en Informatique, EPHEC Louvain-la-Neuve  
**Thématique :** Cybersécurité & Sécurité appliquée  
**Année :** 2025

---

> _Ces idées sont ouvertes à l’adaptation selon les retours du promoteur.  
> Chacune peut être développée en TFE complet avec analyse théorique, méthodologie et démonstration pratique._
