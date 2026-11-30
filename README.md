<h1 align="center">Hi, I'm Anderson 👋</h1>
<h3 align="center">Backend Software Engineer · Distributed Systems Enthusiast</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/anderson-carvalho-156a0425b">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="mailto:anderson.c.rms2005@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
</p>

---

## 🧑‍💻 About Me

I'm a **Software Engineer from Brazil 🇧🇷** focused on **backend development**. I enjoy building systems that are reliable, observable and ready to scale — from API design and event-driven architecture to the CI/CD pipelines and infrastructure that keep everything running.

I recently completed my **degree in Software Engineering (2022–2026)**, and I spend most of my time building real-world projects to explore how production systems actually work under the hood: database replication logs, message brokers, authentication flows, tracing and deployments.

I care a lot about **clean architecture and proven patterns** like Use Case, Repository, Outbox, Inbox, CQRS, DDD and Hexagonal Architecture — and I write about them on LinkedIn.

- 🔭 Currently working on a **CDC (Change Data Capture) pipeline** in Quarkus that reads the Postgres WAL through logical replication, with LSN tracking and idempotent writes
- 🌱 Currently learning **Go**, **Generative AI** and going deeper into **distributed systems**
- 👯 Looking to collaborate on **open source backend projects** (Java/Spring Boot, Go, .NET)
- 💬 Ask me about **Spring Boot, event-driven architecture, Outbox/Inbox, observability and CI/CD**
- 🎓 Planning a **master's degree** in distributed and scalable systems
- 📍 Based in Piauí, Brazil — **open to relocation and remote work**

---

## 🛠️ Tech Stack

**Languages**

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)

**Frameworks**

![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Quarkus](https://img.shields.io/badge/Quarkus-4695EB?style=flat-square&logo=quarkus&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Fiber](https://img.shields.io/badge/Fiber-00ACD7?style=flat-square&logo=go&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)

**Databases & Messaging**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)

**Cloud & DevOps**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white)

**Observability**

![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Jaeger](https://img.shields.io/badge/Jaeger-66CFE3?style=flat-square&logo=jaeger&logoColor=black)

---

## 📌 Featured Projects

### 🗓️ Kairos — Room Reservation API
`ASP.NET Core` `Entity Framework Core` `PostgreSQL` `Redis` `OpenTelemetry`

A modular room reservation API with Repository Pattern and transaction management.
- Social login with **OAuth 2** (Google, GitHub, Microsoft, Discord, Facebook, LinkedIn)
- **Passkeys / WebAuthn** as multi-factor authentication
- Full observability stack: **OpenTelemetry, Grafana, Tempo, Loki, Alloy and Jaeger**, plus exporters for Postgres, Redis and containers

### 🔗 URL Shortener — Event-Driven Architecture
`Spring Boot` `jOOQ` `Kafka` `PostgreSQL` `MongoDB` `AWS`

A URL shortener built with **CQRS**, using SQL for writes and MongoDB for reads.
- **Outbox** pattern to never lose events and **Inbox** pattern to process each event only once
- Separate notification service that reacts to events
- **API key authentication** integrated with Spring Security, with attribute-based authorization (ABAC)
- Deployed on **AWS** (EC2, RDS, S3, SNS, CloudWatch)

### 🔐 Janus IAM — Identity & Access Management
`Quarkus` `DDD` `Hexagonal Architecture`

An identity and access management service designed with Domain-Driven Design and Hexagonal Architecture.

### 🎫 Iris — Helpdesk Ticket System
`Laravel` `PHP` `Tailwind` `Alpine.js` `Jenkins`

A helpdesk system with tickets, categories, tags, priorities and permissions.
- Authorization with **Gates and Policies**
- **64-bit Snowflake IDs** generated by the application
- CI/CD with **Jenkins** running on Docker

### ⚙️ cicd-lab — CI/CD & GitOps Lab
`Jenkins` `Kubernetes` `Kaniko` `Trivy` `Argo CD`

A hands-on lab for a complete delivery pipeline: Jenkins with Kubernetes agents, container builds with **Kaniko**, vulnerability scanning with **Trivy** and GitOps deployments with **Argo CD**.
👉 [Andersoncrs5/cicd-lab](https://github.com/Andersoncrs5/cicd-lab)

### 🐹 Recodations API — NestJS to Go Migration
`Go` `Fiber`

Migrated an existing NestJS API to **Go + Fiber** together with a friend.

---

## 🚧 On the Roadmap

- 🔄 **CDC Pipeline** (Quarkus) — Postgres logical replication, LSN control and idempotent delivery
- 💬 **Real-time Chat** (Spring Boot) — WhatsApp/Telegram-style chat as a modular monolith with WebSocket, Kafka and Redis
- 💳 **Payment Gateway API** (Spring Boot) — a complete payment gateway microservice

---

## 📊 GitHub Stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Andersoncrs5&show_icons=true&theme=tokyonight&hide_border=true" alt="GitHub Stats"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Andersoncrs5&layout=compact&theme=tokyonight&hide_border=true" alt="Top Languages"/>
</p>

---

## 📫 Let's Connect

I'm always open to new opportunities, collaborations and conversations about backend and distributed systems.

- 💼 **LinkedIn:** [anderson-carvalho](https://www.linkedin.com/in/anderson-carvalho-156a0425b)
- 📧 **Email:** anderson.c.rms2005@gmail.com

<p align="center">⭐ Thanks for visiting my profile!</p>
