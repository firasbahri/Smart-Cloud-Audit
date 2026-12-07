# SmartAudit AI

A cloud security auditing platform that combines static analysis of AWS infrastructure with AI-powered security analysis and intelligent remediation recommendations.

Bachelor's Final Degree Project — Computer Engineering, University of Salamanca (2026).

## ✅ Implemented Features

- User authentication with email verification and password recovery.
- Secure connection to AWS accounts through STS AssumeRole using a read-only IAM role, with an integrated setup guide.
- Automated scanning of EC2, S3, and IAM resources, including automatic AWS region detection.
- Detection of security vulnerabilities and misconfigurations through rule-based static analysis (IAM, EC2, and S3).
- AI-powered security analysis using Google Gemini and user-provided business context, without duplicating findings from static analysis.
- Generation of remediation recommendations and AWS CLI commands for individual security findings.
- Asynchronous background scanning using Celery and RabbitMQ.
- Real-time scan progress updates through Server-Sent Events (SSE).
- Audit history for each AWS account, including comparisons between previous audits and a KPI dashboard.

## 🧠 Roadmap & Future Improvements

- Expand automated test coverage to controllers, services, scanners, and factories. Currently, only analyzers are covered.
- Extend cloud provider support to Microsoft Azure and Google Cloud Platform (GCP). The existing architecture is designed to support additional providers through the Factory design pattern, although their implementations are still pending.

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Backend | FastAPI, Celery, RabbitMQ |
| Frontend | Vue 3, PrimeVue, Pinia, Vue Router |
| Database | MongoDB |
| Cloud Integration | AWS, Boto3, STS AssumeRole |
| Artificial Intelligence | Google Gemini API |
| Real-time Communication | Server-Sent Events (SSE) |

## 🚀 Quick Start

Clone the repository:

```bash
git clone https://github.com/firasbahri/Smart-Cloud-Audit.git
cd Smart-Cloud-Audit
```

Refer to the Developer's Manual (Appendix V of the project documentation) for detailed environment variable configuration and local deployment instructions.

## 📄 Documentation

The complete project documentation is available in the Bachelor's Final Degree Project report and its appendices, covering:

- Requirements analysis
- System architecture and design
- Project estimation and planning
- Security plan
- Developer's manual
- User manual

## ⚠️ Project Status

Bachelor's Final Degree Project — Core functionality completed.

## 👤 Author

**Mohamed Firas Bahri**  
Computer Engineering — University of Salamanca, Spain

**Academic Supervisor:** Álvaro Lozano Murciego
