# Automated-SOC-Incident-Response-Threat-Intelligence-Pipeline-
Built an automated SOC pipeline using Wazuh, Shuffle, and TheHive for real-time threat detection, IOC enrichment, and response. Improves alert handling, reduces manual effort, and simulates modern SOC operations.
🔐 End-to-End SOC Automation with Threat Intelligence Integration
📌 Overview

This project demonstrates the implementation of an automated Security Operations Center (SOC) pipeline that integrates SIEM, SOAR, and incident response platforms. It enables real-time threat detection, alert enrichment, and automated response, simulating a modern SOC environment with minimal manual intervention.

🏗️ Architecture

The system follows a structured security workflow:

Windows endpoint generates logs via Wazuh Agent
Wazuh (SIEM) analyzes logs and triggers alerts
Shuffle (SOAR) automates workflows and enriches alerts using OSINT
Enriched alerts are sent to TheHive for case management
Email notifications are sent to SOC analysts
Analysts or automation trigger response actions
⚙️ Tech Stack
SIEM: Wazuh
SOAR: Shuffle
Incident Response: TheHive
Endpoint: Windows 10
Threat Intelligence: OSINT (IOC Enrichment)
Communication: SMTP (Email Alerts)
Networking: Router-based event flow
🚀 Features
Centralized log collection and monitoring
Real-time alert generation and correlation
Automated incident response workflows
IOC enrichment using threat intelligence
Case management integration with TheHive
Email-based alerting system
Human-in-the-loop response capability
📚 Learning Outcomes
Practical understanding of SOC architecture (SIEM + SOAR + IR)
Experience with log analysis and alert correlation
Hands-on integration of multiple security tools
Knowledge of incident response lifecycle
Working with Indicators of Compromise (IOCs)
Exposure to real-world blue team operations
📷 Project Diagram

(Add your architecture diagram image here)

![SOC Architecture](your-image-path.png)
🛠️ Setup (Basic Flow)
# Install and configure Wazuh Manager
# Deploy Wazuh Agent on Windows machine
# Configure Shuffle workflows
# Integrate TheHive API
# Setup SMTP for email alerts
🎯 Use Case

This project is ideal for:

Cybersecurity students
SOC analyst beginners
Blue team practice environments
Learning SIEM & SOAR integration
🤝 Contribution

Contributions, suggestions, and improvements are welcome.

📄 License

This project is for educational purposes.
