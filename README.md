<div align="center">

# Ammar Abdelhady

**DevOps Engineer · Cloud Infrastructure · Kubernetes & HashiCorp · ex-MLOps**

I build and run the infrastructure that development teams ship to: AWS, Oracle Cloud and DigitalOcean provisioned with Terraform, apps on Kubernetes and Nomad, and monitoring that shows what's happening in production.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ammar_Abdelhady-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/ammar-abdelhady-ab1b121b3/)
[![Email](https://img.shields.io/badge/Email-Contact_me-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ammarabdelhady8@gmail.com)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-Spaces-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/spaces/MoRa2001/Job-Matcher-Intelligent)

![AWS Certified Solutions Architect – Associate](https://img.shields.io/badge/AWS_Certified-Solutions_Architect_Associate-232F3E?style=flat-square)
![OCI Certified Architect Associate](https://img.shields.io/badge/Oracle_Cloud-Certified_Architect_Associate-C74634?style=flat-square)
![Location](https://img.shields.io/badge/Based_in-Cairo,_Egypt-555?style=flat-square&logo=googlemaps&logoColor=white)
![Open to](https://img.shields.io/badge/Open_to-DevOps_·_SRE_·_Platform_roles-2EA44F?style=flat-square)

</div>

---

## 👋 About me

- 🏢 **DevOps Engineer at Dafa** (since Apr 2025): AWS and OCI infrastructure, Kubernetes and Nomad workloads, Terraform and Ansible, CI/CD pipelines, Prometheus / Grafana / Loki monitoring.
- 🔧 **Part-time DevOps Engineer at Snaporder** (since May 2026): DigitalOcean infrastructure on the HashiCorp stack, with Nomad for orchestration, Vault for secrets, Consul for service discovery and Traefik for routing.
- 🤖 **Previously MLOps Engineer at Arkedia** (2023–2024): I built Kubernetes clusters with kubeadm and Ansible, served ML and LLM models with FastAPI, and automated delivery with GitHub Actions.
- 🎓 **B.Sc. in Artificial Intelligence** (Kafr El-Sheikh University) and the **DevOps & Automation** track at NTI.
- 🚀 **Notable delivery:** the Kubernetes platform for a Saudi Ministry of Sports ticketing system, with replicated SQL Server, autoscaling, Ingress and full observability.

## 🔁 How I ship software

This is the delivery flow I build and run, from a commit to production:

```mermaid
flowchart LR
    A[git push] --> B[CI<br/>GitHub Actions · Jenkins]
    B --> C[Build & scan<br/>Docker · Trivy · SonarQube]
    C --> D[Registry<br/>ECR · Nexus · Docker Hub]
    D --> E[Deploy<br/>Helm · Nomad jobs · GitOps]
    T[Terraform · Ansible] -.provisions.-> F
    E --> F[Runtime<br/>Kubernetes · Nomad<br/>AWS · OCI · DigitalOcean]
    V[Vault · Consul · Traefik] -.secrets · discovery · routing.-> F
    F --> G[Observe<br/>Prometheus · Grafana · Loki]
    G -.alerts and feedback.-> A
```

My rules for every setup:

- **Everything as code.** If a server or pipeline can't be recreated from a repo, it isn't finished.
- **Secrets stay out of git.** They go in Vault or the cloud's secret manager, never in a committed `.env` file.
- **Measure first.** Dashboards and alerts go in before "it feels slow" turns into an incident.

## 🛠️ Tech stack

**Cloud**
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![Oracle Cloud](https://img.shields.io/badge/Oracle_Cloud-C74634?style=flat-square)
![DigitalOcean](https://img.shields.io/badge/DigitalOcean-0080FF?style=flat-square&logo=digitalocean&logoColor=white)

**Containers & orchestration**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![Nomad](https://img.shields.io/badge/Nomad-00CA8E?style=flat-square&logo=nomad&logoColor=white)

**Infrastructure as code & HashiCorp**
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Vault](https://img.shields.io/badge/Vault-FFEC6E?style=flat-square&logo=vault&logoColor=black)
![Consul](https://img.shields.io/badge/Consul-F24C53?style=flat-square&logo=consul&logoColor=white)

**CI/CD & quality**
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?style=flat-square&logo=sonarqubeserver&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy-1904DA?style=flat-square&logo=trivy&logoColor=white)

**Observability & networking**
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Loki](https://img.shields.io/badge/Loki-F46800?style=flat-square&logo=grafana&logoColor=white)
![Traefik](https://img.shields.io/badge/Traefik-24A1C1?style=flat-square&logo=traefikproxy&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)

**Languages & OS**
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

**MLOps**
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
![DVC](https://img.shields.io/badge/DVC-13ADC7?style=flat-square&logo=dvc&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)

## 📂 Featured projects

### ☁️ DevOps & cloud

| Project | What it does | Stack |
| --- | --- | --- |
| [**GitOps**](https://github.com/Ammar-Abdelhady-ai/GitOps) | Terraform builds an AWS VPC and EKS cluster through GitHub Actions. A separate `deployment` branch ships the app with Helm and Ansible. | Terraform · EKS · Helm · Ansible · GitHub Actions |
| [**FinalProject_NTI**](https://github.com/Ammar-Abdelhady-ai/FinalProject_NTI) | My NTI graduation project: a MERN app built by Jenkins, scanned with Trivy, pushed to ECR and deployed to Kubernetes. Terraform builds the AWS side and Ansible installs Jenkins, Nexus and SonarQube. | Jenkins · Trivy · ECR · EKS · Terraform · Ansible |
| [**KubeDock**](https://github.com/Ammar-Abdelhady-ai/KubeDock) | A multi-tier Java app (Tomcat, MySQL, Memcached, RabbitMQ, Nginx) taken from Docker Compose to Kubernetes manifests, with a Jenkins pipeline for tests, SonarQube analysis and Nexus publishing. | Docker Compose · Kubernetes · Jenkins · SonarQube · Nexus |

### 🤖 MLOps & AI

| Project | What it does | Stack |
| --- | --- | --- |
| [**Heartbeat Classification MLOps**](https://github.com/Ammar-Abdelhady-ai/Dangerous-Heartbeat-Classification-MLOps) | An ML model served as a FastAPI API, containerized and deployed to Kubernetes. | FastAPI · Docker · Kubernetes |
| [**License Plate Recognition**](https://github.com/Ammar-Abdelhady-ai/Licence-Plate-Detection-and-Recognition-using-YOLO-V8) ⭐ 17 | Detects cars and license plates with YOLOv8, reads plates with OCR, and is optimized for deployment with OpenVINO. | YOLOv8 · OCR · OpenVINO |
| [**JobMatcher**](https://github.com/Ammar-Abdelhady-ai/JobMatcher-Intelligent-Job-Matching-System) | Scrapes LinkedIn, Indeed, Bayt and Wuzzuf, summarizes a CV with transformer models, and ranks jobs by cosine similarity. [Live demo ↗](https://huggingface.co/spaces/MoRa2001/Job-Matcher-Intelligent) | Transformers · Selenium · Streamlit · FastAPI |

<details>
<summary><b>📜 Certifications</b></summary>

<br/>

- AWS Certified Solutions Architect – Associate
- Oracle Cloud Infrastructure Certified Architect Associate
- Oracle Cloud Infrastructure Certified Foundations Associate
- HashiCorp Nomad (Udemy)
- MLOps Tools (Udemy)
- Data Scientist (Epsilon AI)
- Artificial Intelligence and Big Data (Huawei)

</details>

<details>
<summary><b>🗂️ Career timeline</b></summary>

<br/>

| When | Role |
| --- | --- |
| May 2026 – now | DevOps Engineer (part-time) · Snaporder · Remote |
| Apr 2025 – now | DevOps Engineer · Dafa · 6th of October, Egypt |
| 2024 | DevOps & Automation track · NTI |
| Nov 2023 – Sep 2024 | MLOps Engineer · Arkedia Development · Remote |
| 2019 – 2023 | B.Sc. Artificial Intelligence · Kafr El-Sheikh University |
| Aug – Nov 2020 | Data Science Trainee · Epsilon AI |

</details>

---

<div align="center">

**Hiring for DevOps, SRE or Platform work? Let's talk.**
[LinkedIn](https://www.linkedin.com/in/ammar-abdelhady-ab1b121b3/) · [ammarabdelhady8@gmail.com](mailto:ammarabdelhady8@gmail.com)

</div>
