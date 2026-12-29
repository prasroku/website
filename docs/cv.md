# Rohith Kumar Prasanna Kumar

**[rohith@rohithkumar.dev](mailto:rohith@rohithkumar.dev)** | **Gdańsk, Poland**

<p align="left">
  <a href="https://github.com/prasroku">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
  </a>
  <a href="https://linkedin.com/in/rohith-kumar-prasanna-kumar">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
  </a>
</p>

---

## Professional Summary

Award-winning engineer who thrives where hardware meets software. **Intel Division Recognition Award** winner. 9+ years across cybersecurity, networking, and test engineering.

Currently a **Senior AI Engineer at Adtran** – building and shipping LLM/agentic systems, evaluation harnesses, and the Python services around them. Previously focused on **AI-powered test automation** at WithSecure – building intelligent **Claude Agents** that autonomously maintained browser environments, optimized prompt usage to reduce API costs, and scaled cloud testing frameworks.

---

## Technical Competencies

| Level | Technologies |
| :--- | :--- |
| **EXPERT** | Python, AWS (EC2, S3, Route53, CloudFront, **Bedrock**), **Claude Agents**, **Claude Skills**, **Claude Hooks**, Prompt Engineering, Cost Optimization |
| **ADVANCED** | C, C++, C#, P4, Docker, Kubernetes, Terraform, nginx, LiteLLM, ContextForge, Azure AI Foundry, Robot Framework, Selenium, Jenkins, Git, Kali Linux |

### 🤖 AI & Agentic Automation
- **Claude Agents** – Built autonomous agents for browser update automation
- **Claude Skills** – Created reusable skills for test environment setup, log analysis, and report generation
- **Claude Hooks** – Implemented pre-processing and post-processing hooks to inject context, validate outputs, and enforce cost limits
- **AWS Bedrock** – Claude model integration (Haiku, Sonnet, Opus)
- **Prompt Optimization** – Token usage reduction, cost per prompt analysis
- **Cost Optimization** – Reduced API spend by ~20% through prompt caching, response streaming, and efficient hook design

### ☁️ Cloud & DevOps
- **AWS:** EC2, S3, Route53, CloudFront, Bedrock
- **CI/CD:** Jenkins, Git, GitLab CI
- **Containers:** Docker, Kubernetes

### 🔐 Security & Networking
- EDR/XDR, Kali Linux, Metasploit
- P4, Tofino family (12.8–25.6 Tbps)
- Scapy, IXIA, Wireshark

---

## Work Experience

### Adtran (12.2026 – Present)
*Senior AI Engineer*

- Build and ship LLM/agentic systems, evaluation harnesses, and the Python services around them
- Work with LLM and MCP gateways (LiteLLM, ContextForge)
- Built a fail-closed, team-based authorization plugin (Python) and hardened security for an enterprise MCP gateway (IBM ContextForge)
- Worked on MCP server integrations for security tools (read-only, lab-validated), Salesforce and Workday
- Lab-tested Claude Desktop in third-party (3P) mode on AWS Bedrock for C-suite use, with a 260+ test pytest suite through a LiteLLM gateway
- Designed a self-service LLM access platform on AWS Bedrock with budgets and chargeback, with its Terraform foundation started

**Environment:** Python, LiteLLM, ContextForge, AWS Bedrock, Azure AI Foundry, nginx, Terraform, Kubernetes, Docker

---

### WithSecure (07.2022 – 12.2026)
*Senior Software Engineer in Test – EDR/XDR/EPP Cloud Solution*

- Built a **QA bot** that fetches the ticket number, analyzes the developer's changes, and builds the test automation and manual testing strategy for the changed features
- Orchestrated **release testing** with **Claude Agents** that prepare the environment and run the scripts to set up Windows machines with EPP installed, taking screenshots along the way, so manual checks are needed only for confirmation
- Built **Claude Agents** on AWS Bedrock that autonomously update browser environments for OLS testing – eliminated manual intervention and saved ~10 engineer hours/month
- Developed **Claude Skills** for reusable test automation (environment setup, log parsing, regression summaries) – reduced agent code duplication by ~40%
- Implemented **Claude Hooks** for pre-processing (inject test data, enforce prompt templates) and post-processing (validate JSON output, cap token usage) – improved reliability and prevented runaway costs
- Designed **cost-aware prompt templates** that select the Claude model by task complexity (Haiku for simple tasks, Sonnet for complex analysis), cutting API spend by ~20% together with prompt caching and response streaming
- Created an **automated prompt evaluation pipeline** tracking token usage, cost per test run and output quality across all test agent workflows
- Developed and deployed **AI-driven predictive quality analysis** models using machine learning to identify potential defects before production, reducing critical bugs by 15%

**Cloud Testing & Infrastructure:**

- End-to-end testing and automation of corporate solutions: Exchange/SharePoint protection and network anomaly detection (EDR, XDR, EPP, Elements Cloud)
- Created and maintained testing domains for safe/unsafe environments (AWS: S3, CloudFront, Route53, EC2); tested online security, software updater and browser protection (OPSWAT) across Docker, Azure and vSphere
- CI/CD maintenance (Jenkins) and Python test frameworks (Pytest, Selenium)

**Environment:** Python, Claude Agents, Claude Skills, Claude Hooks, AWS Bedrock, Docker, Pytest, Jenkins, Git

---

### Intel Technologies Poland (01.2021 – 06.2022)
*ASIC SoC Design Engineer – Programmable Network Switches*

- Design verification of Ethernet switches on model, emulator (Veloce-Strato+), and actual silicon
- **Hitless Warm Reboot** (zero packet loss) on Tofino switching ASIC
- Tested **P4C compiler** by writing complex P4 programs – parser stress, fuzzer, nested checksum, FIFO occupancy, and ambiguities test
- Tested low-level device drivers (PCIe, DMA), Forwarding Pipeline setup (registers, memories) for Unicast and Multicast, Packet Parser (Tcams), Port bring-up (MAC), ASIC Model, Platform drivers, P4 programs, and GRPC-based testing framework
- Mentored cross-geo development teams – played a key role in accelerating on-boarding time for new hires
- Products: Tofino1, Tofino2 (12.8 Tbps), Tofino3 (25.6 Tbps), Tofino5 (Flat-rock)

**Achievements:** Intel Division Recognition Award (PHV bug fix, bit flip) + 2x Intel Recognition Award

**Environment:** Python (PTF), Git, C++, Linux, Scapy, IXIA, Wireshark, GDB, P4, P4C, gcc, Veloce-Strato+, EPGM, JIRA

---

### Aptiv Services Poland (09.2019 – 12.2020)
*Manufacturing Test Engineer – Test Team Lead*

- Test Team Lead – Peugeot Autonomous Cars Project
- Test Support Engineer – BMW Autonomous Cars Project
- Functional test (C#, LabVIEW, TestStand), IATF, ISO 26262
- Cybersecurity: Kali Linux, exploitation testing
- Communication: CAN, Vector Tools, SPI, I2C

**Environment:** C#, Python, LabVIEW, Kali Linux, CANoe, Git

---

### UST Global Poland (06.2018 – 09.2019)
*Associate Software Developer (Client: Intel)*

- Intel CAS (Cache Accelerated Storage) validation
- Test automation on CentOS, RHEL, Ceph

**Environment:** C#, Git, Gerrit, CentOS, RHEL

---

### Jabil Circuits (07.2017 – 10.2017)
*Test Engineer*

- Robot Framework + Selenium web testing
- Bronze certificate – Kaizen Six Sigma

**Environment:** C++, Robot Framework, Selenium, JIRA

---

### Bionix Division, IIT Madras (08.2013 – 06.2015)
*CEO & Co-Founder*

- Brain-wave controlled wheelchair – awarded by Ministry of India
- Gesture controlled robotic vehicles, EMG robotic arm, PCB design

**Environment:** Embedded C, Arduino, MATLAB, Eagle

---

## AI Projects (Selected)

| Project | Tech | Impact |
| :--- | :--- | :--- |
| **Claude Agent for Browser Automation** | AWS Bedrock, Claude 3 Haiku, Python | 100% reduction in manual OLS maintenance, ~10 engineer hours/month saved |
| **Prompt Cost Optimization Framework** | Claude API, Python, AWS Lambda | 20% reduction in API spend without quality loss |
| **AI-Driven Anomaly Detection** | Python, scikit-learn | 15% reduction in critical production defects |
| **Claude Skills & Hooks Library** | Python, Claude API | Reusable skills and hooks cut agent development time by 20% |

---

## Education

| Degree | Institution | Year |
| :--- | :--- | :--- |
| Postgraduate Studies in Cybersecurity | WSKZ (studia-online.pl) | 2026 |
| M.Sc. Electronics & Telecommunications | Gdansk University of Technology | 2017 |
| B.Tech Electronics & Communication | University of Kerala | 2014 |

---

## Certifications & Awards

| Award/Certification | Year |
| :--- | :--- |
| 🎓 [GitHub Certified: Agentic AI Developer (GH-600)](https://learn.microsoft.com/en-us/users/rohithkumarprasannakumar-8747/credentials/74433bd3cc8f74af) | 2026 |
| 🏆 Intel Division Recognition Award | 2022 |
| 🏆 Intel Recognition Award (2x) | 2021–2022 |
| Fortinet Network Security Expert – Level 1 | 2022 |
| HackerRank Python (Certified Programmer) | 2022 |
| IBM Cybersecurity Fundamentals | 2020 |
| VMware Cloud & Network Virtualization | 2020 |

---

## Languages

| Language | Proficiency |
| :--- | :--- |
| English | Native |
| Polish | Intermediate |