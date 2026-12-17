<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
    <img alt="Max Jeison Prass — Solutions Architect & Platform Engineer" src="./assets/hero-dark.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/max-jeison-prass/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://github.com/maxjeison"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://backforend.com.br"><img src="https://img.shields.io/badge/Backforend-1B365D?style=flat-square&logo=googlechrome&logoColor=white" alt="Backforend Website" /></a>
  <a href="https://github.com/backforend"><img src="https://img.shields.io/badge/%40backforend-0F2544?style=flat-square&logo=github&logoColor=white" alt="Backforend GitHub" /></a>
  <a href="https://github.com/eklus"><img src="https://img.shields.io/badge/%40eklus-2E5E8A?style=flat-square&logo=github&logoColor=white" alt="Eklus GitHub" /></a>
  <a href="mailto:maxjeison@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

---

### About Me

**Solutions Architect & Platform Engineer** with **13+ years** helping large enterprises build resilient, observable, and scalable platforms across banking, payments, retail, and logistics.

I architect and lead the delivery of distributed systems — payment gateways, microservices platforms, cloud data pipelines, and governed AI agents. My work sits where **software engineering, DevOps, data, and AI** meet: identifying trade-offs early, reducing cognitive load for teams, and shipping platforms that stay up, scale cleanly, and control costs.

- Currently leading **[Backforend](https://backforend.com.br)** ([@backforend](https://github.com/backforend)) and evolving the **[Eklus Engine](https://github.com/eklus)** *(formerly `ralph-engine`)* — governed autonomous software engineering with FinOps-aware LLM routing, prompt caching, and hard-sandboxed execution.
- Daily stack: **Java, Go, Python, Node.js, C#, Terraform, AWS, Azure, Apache Iceberg, Delta Lake, Docker/Kubernetes**.
- Ask me about: **platform engineering, cloud data lakehouses, CI/CD security gates (SAST/DAST), IAM (OAuth2/Keycloak), LGPD governance, and AI FinOps**.
- Languages: **Portuguese** (native) · **Spanish** (intermediate, B1/B2 — led distributed Brazil/Madrid tech teams) · **English** (A2 speaking / advanced technical reading).

---

### How I Deliver Value

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/value-architecture-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/value-architecture-light.svg" />
    <img alt="How I Deliver Value — Software, DevOps & Cloud, Data & Lakehouse, AI & FinOps" src="./assets/value-architecture-dark.svg" width="100%" />
  </picture>
</p>

---

### What I Build

#### Backforend & Eklus Ecosystem

Website: **[backforend.com.br](https://backforend.com.br)** · Organizations: **[github.com/backforend](https://github.com/backforend)** · **[github.com/eklus](https://github.com/eklus)**

- **Eklus Engine** *(formerly `ralph-engine` · [@eklus](https://github.com/eklus))* — governed autonomous software engineering engine built in Go and Python: multi-agent orchestration, dynamic skill hierarchy, TDD-driven workflows, FinOps-aware model routing (`1.14B+` tokens processed/optimized as of Sep/2026), and config-driven onboarding. Installable via the [public installer](https://github.com/backforend/ralph-engine-installer).
- **Monia** — multi-repo personal finance suite spanning mobile (Flutter), APIs (Node.js/TypeORM), an AWS data platform (S3/Glue/Athena/Iceberg), IAM, and an SDK.
- **Liquidus** — market-making infrastructure focused on low-latency execution.

#### Public Engineering Work

- **[NKE0.8a](https://github.com/maxjeison/NKE0.8a)** — ARM LPC2378 real-time nanokernel in C featuring custom memory allocators (**Smalloc** & TLSF); advanced from v0.7d to v0.8a *(forked from `Guidebom/NKE0.7d`)*.
- **[mindb](https://github.com/maxjeison/mindb)** — relational DBMS built from scratch to explore database engine internals.
- **[sfdxclient](https://github.com/maxjeison/sfdxclient)** — Node.js library integrating Cypress end-to-end automated testing with Salesforce Scratch Orgs inside CI/CD pipelines.

---

### Selected Experience

| Client / Domain | Problem & Engineering Delivery |
| :--- | :--- |
| **RumoLog** *(Logistics · via Semantix / GAVB / Grupo Boticário)* | Enterprise HCM data ingestion for **8,000+ employees**: SAP Datasphere → AWS S3 (Lambda, Glue/PySpark, EventBridge, Athena) under **LGPD**. Built a declarative Python framework (`SchemaBase ABC`) across Raw / Trusted / Refined / Analytics and led the **Blue-Green zero-downtime migration of 44 SAP tables** from Delta Lake to **Apache Iceberg**, backed by Config-Driven Terraform & GitHub Actions. |
| **Banco Topázio** *(Banking)* | Restructured on-premise microservices with **Docker Swarm** and **Ansible**, layered service isolation, **Disaster Recovery**, and end-to-end observability (**Datadog, Grafana, Graylog, AlertManager**). Designed centralized **Keycloak / OAuth2** IAM architecture with a Node.js HTTP interceptor to eliminate hardcoded credentials and enable API-driven key rotation. |
| **Santander Getnet / PagoNxt** *(Payments)* | Built global CI/CD pipelines on **Azure DevOps** with **SAST + DAST** security gates and distributed Gitflow across Brazil and Madrid Salesforce teams (conducting technical sessions in Spanish). Engineered resilient **Java (Spring Boot)** microservices with Eureka, Keycloak, and Hystrix. |
| **Saque e Pague** *(Financial Networks)* | Migrated legacy **C++ (ISO 8583 sockets/multithreading)** payment gateways to distributed **Java** microservices on **AWS** using Docker, **Apache Kafka**, ActiveMQ, and Consul. |

---

### Academic Publications

- PRASS, M.; MATOS, D.; COSTA, C. *Smalloc – Um Alocador Dinâmico de Memória para Sistemas Embarcados de Tempo Real.* **SBESC**, 2016.
- MATOS, D.; KREUTZ, M.; PRASS, M.; CARRO, L.; SUSIN, A. *Performance Evaluation of Hierarchical NoC Topologies for Stacked 3D ICs.* **IEEE ISCAS**, 2015.

---

### Tech Stack

- **Languages:** Java · Go · Python · Node.js · C# (.NET) · C/C++ · SQL
- **Cloud & IaC:** AWS (S3, Glue, Lambda, EventBridge, Athena) · Azure · Terraform (Config-Driven) · Ansible
- **DevOps & Security:** Docker · Docker Swarm · Kubernetes · GitHub Actions · Azure DevOps · Jenkins · SAST/DAST · Keycloak / OAuth2
- **Data & Messaging:** Apache Iceberg · Delta Lake · PySpark · Apache Kafka · ActiveMQ · PostgreSQL · SQL Server · MySQL
- **AI & Observability:** Agentic Workflows · LLM Orchestration · AI FinOps / Prompt Caching · Datadog · Grafana · Graylog · AlertManager

---

<details>
  <summary><b>GitHub Stats</b></summary>
  <br />
  <p align="center">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=maxjeison&show_icons=true&hide_border=true&theme=tokyonight" />
      <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=maxjeison&show_icons=true&hide_border=true&theme=default" />
      <img src="https://github-readme-stats.vercel.app/api?username=maxjeison&show_icons=true&hide_border=true&theme=tokyonight" alt="Max Jeison Prass's GitHub Stats" />
    </picture>
  </p>
</details>
