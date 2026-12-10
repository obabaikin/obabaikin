# 👨‍💻 Oleksii Babaikin

**DE:** Backend-Entwickler (Java, Kotlin, Spring Boot) in Mannheim. Mein Schwerpunkt sind verteilte Systeme,
bei denen Korrektheit unter Last zählt: Kafka, Idempotenz, Transactional Outbox, Abgleich (Reconciliation)
und Integrationstests mit Testcontainers.

**EN:** Backend developer (Java, Kotlin, Spring Boot) based in Mannheim. I focus on distributed systems where
correctness under load matters: Kafka, idempotency, transactional outbox, reconciliation, and integration
tests with Testcontainers.

---

## 🚧 Aktuelles Projekt / Current project

## [Ledger Lab](https://github.com/obabaikin/ledger-lab) · live: [ledger-lab.de](https://ledger-lab.de)

**EN:** Event-driven double-entry ledger, running 24/7 under load since 16 Nov 2026.

- **900M+ transfers**
- **100K+** accounts · **30%** of transactions to 5 hot accounts
- **200–800 transfers/s** around the clock, visitor spikes up to 2,000/s
- **p50 110 ms / p99 400 ms** from acceptance to posting (24 h)
- **99.99 %** availability · **99.997 %** posted within 3 s (30 days; SLO 99.9 % / 95 %)
- **0 discrepancies**: every hourly reconciliation balanced through crashes and deploys
- **25 ADRs** · deploys without downtime · automatic rollback

Java 25 · Spring Boot 4 · Kafka · PostgreSQL · Testcontainers · k3s · Helm · Flux · Prometheus · Terraform

**DE:** Eine Bank, die nie stillsteht: über 100K Konten und eine Last, die dem Tagesverlauf folgt:
von Mitternacht bis 6 Uhr 200 Überweisungen pro Sekunde, tagsüber 300–800 in Schritten von 100.
Jede Stunde wird centgenau abgeglichen – auch bei Abstürzen, Deployments und Lastspitzen.

- Läuft seit 16. Nov. 2026 rund um die Uhr: über 900M Überweisungen, über 9 Mrd. € bewegt,
  die Gesamtsumme der Bank von 1,1 Mrd. € centgenau unverändert
- 30-Tage-SLOs, live gemessen: 99,99 % der Anfragen beantwortet (Ziel 99,9 %),
  99,997 % der Überweisungen innerhalb von 3 s gebucht (Ziel 95 %)
- Besucher können die Last für bis zu 30 s auf 900–2.000/s erhöhen oder das Hauptbuch
  abschießen – die nächste Stunde muss trotzdem aufgehen
- Deployments über Flux ohne Wartungsfenster, automatischer Rollback bei Regression

🔧 Java 25, Kotlin, Spring Boot 4, Kafka, PostgreSQL, Flyway, Testcontainers, k3s, Helm, Flux,
Prometheus, Alertmanager, Terraform, GitHub Actions · *next:* Grafana, property-based testsuns

---

## 🛠️ Technologiestack

**Sprachen & Kerntechnologien**  
![Java](https://img.shields.io/badge/Java_17--25-007396?style=for-the-badge&logo=openjdk)  ![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)  ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot)  ![Spring Modulith](https://img.shields.io/badge/Spring_Modulith-6DB33F?style=for-the-badge&logo=spring)  ![Spring Security](https://img.shields.io/badge/Spring_Security_(OAuth2)-6DB33F?style=for-the-badge&logo=springsecurity)  ![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka)  ![REST API](https://img.shields.io/badge/REST_/_OpenAPI-6BA539?style=for-the-badge&logo=openapiinitiative)  ![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens)

**AI Engineering**  
![Spring AI](https://img.shields.io/badge/Spring_AI-6DB33F?style=for-the-badge&logo=spring)  ![Ollama](https://img.shields.io/badge/Ollama_(local_LLM)-000000?style=for-the-badge&logo=ollama)  ![pgvector](https://img.shields.io/badge/pgvector-336791?style=for-the-badge&logo=postgresql)

**Testing & Qualität**  
![JUnit](https://img.shields.io/badge/JUnit_5-25A162?style=for-the-badge&logo=junit5&logoColor=white)  ![Mockito](https://img.shields.io/badge/Mockito-4B8BBE?style=for-the-badge)  ![Testcontainers](https://img.shields.io/badge/Testcontainers-291A3F?style=for-the-badge&logo=linuxcontainers)  ![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?style=for-the-badge&logo=sonarqube)

**Datenbanken**  
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql)  ![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=for-the-badge&logo=flyway)  ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb)  ![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis)

**DevOps & Cloud**  
![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge)  ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform)  ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker)  ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes)  ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions)  ![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins)

---

## 📂 Weitere Projekte / More projects

- [**url-shortener**](https://github.com/obabaikin/url-shortener) — a small URL shortener:
  Spring Boot, Spring Data JPA, Redis, PostgreSQL.
