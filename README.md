# 👨‍💻 Oleksii Babaikin

**DE:** Backend-Entwickler (Java, Kotlin, Spring Boot) in Mannheim. Mein Schwerpunkt sind verteilte Systeme,
bei denen Korrektheit unter Last zählt: Kafka, Idempotenz, Transactional Outbox, Abgleich (Reconciliation)
und Integrationstests mit Testcontainers.

**EN:** Backend developer (Java, Kotlin, Spring Boot) based in Mannheim. I focus on distributed systems where
correctness under load matters: Kafka, idempotency, transactional outbox, reconciliation, and integration
tests with Testcontainers.

---

## 🚧 Aktuelles Projekt / Current project

### [Ledger Lab](https://github.com/obabaikin/ledger-lab)

**EN:** An event-driven double-entry ledger built to answer one question properly: *how do you prove no money
was lost or duplicated when consumers crash?* A load generator plays the bank's clients, the gateway takes
transfers with idempotency keys through a transactional outbox into Kafka, the ledger posts them
idempotently in PostgreSQL, and every run ends with a verdict from cross-checking what the clients were told,
what the gateway accepted, what Kafka carried and what the ledger posted.
Design decisions are written up as [ADRs](https://github.com/obabaikin/ledger-lab/tree/main/docs/adr).

**DE:** Ein ereignisgesteuertes Hauptbuch mit doppelter Buchführung, gebaut, um eine Frage gründlich zu
beantworten: *Wie beweist man, dass kein Geld verloren geht oder doppelt gebucht wird, wenn Consumer abstürzen?*
Ein Lastgenerator spielt die Kunden der Bank, das Gateway nimmt Überweisungen mit Idempotenzschlüsseln an und
leitet sie über einen Transactional Outbox an Kafka weiter, das Hauptbuch bucht sie idempotent in PostgreSQL,
und jeder Lauf endet mit einem Urteil aus dem Abgleich: was den Kunden geantwortet wurde, was das Gateway
angenommen hat, was durch Kafka lief und was das Hauptbuch gebucht hat.
Architekturentscheidungen sind als [ADRs](https://github.com/obabaikin/ledger-lab/tree/main/docs/adr) dokumentiert.

🔧 **Kotlin**, **Spring Boot 4**, **Apache Kafka**, **PostgreSQL**, **Flyway**, **Testcontainers**,
**Coroutines**, **OpenAPI**, **GitHub Actions** · *next:* Kubernetes (k3s, Helm), Prometheus/Grafana, chaos runs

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
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker)  ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions)  ![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins)  ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes)  ![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux)  ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform)

**AWS (Serverless)**  
![AWS Lambda](https://img.shields.io/badge/AWS_Lambda-FF9900?style=for-the-badge)  ![DynamoDB](https://img.shields.io/badge/DynamoDB-FF9900?style=for-the-badge)  ![EventBridge](https://img.shields.io/badge/EventBridge_Scheduler-FF9900?style=for-the-badge)  ![CloudWatch](https://img.shields.io/badge/CloudWatch-FF9900?style=for-the-badge)  ![SNS](https://img.shields.io/badge/SNS-FF9900?style=for-the-badge)  ![SSM](https://img.shields.io/badge/SSM_Parameter_Store-FF9900?style=for-the-badge)  ![S3](https://img.shields.io/badge/S3-FF9900?style=for-the-badge)  ![IAM OIDC](https://img.shields.io/badge/IAM_(GitHub_OIDC)-FF9900?style=for-the-badge)

---

## 📂 Weitere Projekte / More projects

- [**url-shortener**](https://github.com/obabaikin/url-shortener) — a small URL shortener:
  Spring Boot, Spring Data JPA, Redis, PostgreSQL.
