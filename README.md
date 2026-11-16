<div align="center">

# Le Minh Phuc

**Cybersecurity Research · Defensive Security Engineering · SOC / Blue Team**

*Build tools that help protect endpoints and connect device data to vulnerability context.*

[Research](#featured-research--cve-exploitation-risk-prediction) · [Projects](#selected-projects) · [Technology](#technical-focus) · [Principles](#engineering-principles)

[![GitHub](https://img.shields.io/badge/GitHub-MinhPhuc--git-181717?style=flat-square&logo=github)](https://github.com/MinhPhuc-git)
[![Focus](https://img.shields.io/badge/Focus-Defensive%20Security-2563eb?style=flat-square)](#technical-focus)
[![Research](https://img.shields.io/badge/Research-Vulnerability%20Risk-15803d?style=flat-square)](#featured-research--cve-exploitation-risk-prediction)

</div>

---

## About

I'm an Information Technology student at Saigon Technology University, focused on defensive security software and security engineering. I want to build tools that help teams monitor and manage endpoint devices, then connect what those devices run to vulnerability information such as CVE, CWE, and CVSS.

My current work combines endpoint telemetry, vulnerability data, and practical investigation workflows. I try to keep collected facts, model estimates, and verified results clearly separated.

## Featured research — CVE exploitation-risk prediction

**[Prioritize Vulnerability Exploitation](https://github.com/MinhPhuc-git/Prioritize_Vulnerability_Exploitation)**

*Machine Learning-Based Vulnerability Exploitation-Risk Prediction*

![Focus](https://img.shields.io/badge/Focus-Cybersecurity%20Research-2563eb?style=flat-square) ![Status](https://img.shields.io/badge/Status-Research%20completed%2C%20infrastructure%20optimization%20ongoing-15803d?style=flat-square)

University research project, 2026. The project uses vulnerability and CVE data to estimate exploitation risk and support vulnerability prioritization.

**Research and engineering work**

- Led a two-person team and designed the system architecture and data flow.
- Integrated Wazuh for endpoint security monitoring and connected vulnerability data to the model pipeline.
- Developed and evaluated machine-learning models; compared XGBoost with three other models using Precision, Recall, ROC-AUC, and PR-AUC.
- Built the surrounding application with NestJS and PostgreSQL.

**Stack:** Python · XGBoost · PostgreSQL · NestJS · Wazuh · NVD

The model produces research estimates to help prioritize review. A score alone does not confirm that a vulnerability has been exploited on a device.

## Selected projects

| Project | Focus | Stack |
| --- | --- | --- |
| [**CrystaL-Agent — PBRA**](https://github.com/MinhPhuc-git/CrystaL-Agent) | Active development of a Windows agent that collects event-log, process, and network observations and supports process timeline investigation. | Go · Windows Event Log · Sysmon · JSON |
| [**Prioritize Vulnerability Exploitation**](https://github.com/MinhPhuc-git/Prioritize_Vulnerability_Exploitation) | Research project for estimating vulnerability exploitation risk and supporting prioritization. | Python · XGBoost · PostgreSQL · NestJS · Wazuh |
| [**GreenFood**](https://github.com/MinhPhuc-git/GreenFood) | Computer-vision project for recognizing ingredients with Roboflow. | Computer Vision · Roboflow |

The current PBRA agent is a prototype. Its process and network history depends on the events collected and retained by the agent.

## Technical focus

| Area | Technologies and topics |
| --- | --- |
| **Defensive security** | Endpoint monitoring, Wazuh, security telemetry, SOC / Blue Team workflows |
| **Device and vulnerability management** | Endpoint data, CVE / CWE / CVSS mapping, vulnerability prioritization |
| **Machine learning and data** | Python, XGBoost, feature engineering, model evaluation, PostgreSQL, NVD |
| **Computer vision** | Ingredient recognition, Roboflow |
| **Backend and APIs** | TypeScript, Node.js, NestJS, REST APIs, JWT, SQL Server |
| **Systems and tooling** | Go, Windows, Ubuntu, Linux, shell scripting, Git, Docker, OpenSearch |

### Machine-learning model

[**Score Improvement Recommender**](https://github.com/MinhPhuc-git/Score-Improvement-Recommender) is a small, early-stage model that suggests ways a student could improve their score.

## Education

**Bachelor of Information Technology** · Saigon Technology University (STU)  
September 2023 – September 2027 (expected)

Relevant coursework: Cybersecurity, Computer Networks, Machine Learning, Database Systems, and Artificial Intelligence.

## Recognition and certifications

- Second Prize, University Student Scientific Research Competition (2026).
- Best Oral Presentation Award, ATED 2026 International Conference.
- ATED 2026 International Conference — Certificate of Participation, Oral Presentation.
- Google Cybersecurity Professional Certificate — currently studying.

## Engineering principles

- **Evidence before conclusions:** keep telemetry, model output, and confirmed findings distinct.
- **Context matters:** use device and vulnerability details to guide review instead of treating one score as a verdict.
- **Protect the data:** handle credentials, endpoint details, and research data carefully.
- **Make work reviewable:** document what is implemented, how it was checked, and what remains limited.

## Contact

[Email](mailto:pminh9350@gmail.com) · [GitHub](https://github.com/MinhPhuc-git)
