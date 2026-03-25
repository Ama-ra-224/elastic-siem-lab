# 🔐 Elastic SIEM Project – Detection & Incident Response Lab

## 📌 Overview
This project demonstrates a hands-on implementation of a Security Information and Event Management (SIEM) solution using **Elastic SIEM**.  

The objective was to simulate real-world security operations by collecting logs, detecting suspicious activity, and responding to a potential security incident.

---

## 🎯 Objectives
- Deploy and configure a SIEM environment  
- Ingest and analyze cloud-based log sources  
- Integrate threat intelligence feeds  
- Detect and respond to unauthorized access attempts  
- Document the incident response lifecycle  

---

## ⚙️ Tools & Technologies
- **Elastic SIEM**  
- **Amazon Web Services (AWS)** (EC2, CloudTrail, VPC Flow Logs)  
- **AlienVault OTX**  
- Elastic Defend  

---

## 🛠️ Implementation Steps

### 1. SIEM Deployment & Configuration
- Deployed and configured Elastic SIEM for centralized log monitoring  
- Set up dashboards and ensured proper data visibility  
![cloudtrail](screenshots/img1.jpg)

### 2. Log Ingestion
- Integrated multiple log sources including:
  - AWS EC2 instance logs  
  - CloudTrail logs for API activity  
  - VPC Flow Logs for network traffic monitoring  
![logevents](screenshots/img2.jpg)
![vpcflow](screenshots/img3.jpg)

### 3. Threat Intelligence Integration
- Connected AlienVault OTX to enrich detection capabilities  
- Enabled correlation of logs with known malicious indicators  


### 4. Detection Engineering
- Created a custom detection rule to identify unauthorized SSH login attempts  
- Tuned the rule to reduce false positives and improve accuracy  
![detectionrule](screenshots/img4.jpg)

### 5. Attack Simulation & Detection
- Simulated an SSH login event to mimic unauthorized access  
- Successfully detected the activity within Elastic SIEM  
![simulation](screenshots/img5.jpg)

### 6. Incident Response & Containment
- Investigated the alert through SIEM dashboards  
- Performed containment actions using:
  - Elastic Defend (endpoint-level response)  
  - AWS security controls (access restriction / mitigation)  

### 7. Incident Documentation
- Produced a structured incident report covering detection, triage, response actions, and key findings  

---

## 🚨 Key Skills Demonstrated
- SIEM deployment & configuration  
- Log analysis and correlation  
- Threat intelligence integration  
- Detection rule creation  
- Incident response and containment  
- Cloud security monitoring  

---

## 📊 Project Outcome
The simulated attack was successfully detected and contained, demonstrating the effectiveness of a properly configured SIEM in identifying and responding to security threats in real time.

---

---

## 🧠 What I Learned
- How to integrate multiple log sources into a centralized SIEM  
- The importance of threat intelligence in detection accuracy  
- Practical experience in detecting and responding to SSH-based attacks  
- Real-world incident response workflow
