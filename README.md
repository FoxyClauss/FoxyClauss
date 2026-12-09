<p align="center">
  <a href="https://github.com/FoxyClauss">
    <img src="https://readme-typing-svg.herokuapp.com?font=JetBrains+Mono&weight=600&size=32&duration=2500&pause=800&color=F89820&center=true&vCenter=true&width=700&lines=FoxyClauss;Java+Developer+%7C+Backend+Engineer;Building+scalable+systems+%F0%9F%92%BB;Clean+Code+%7C+Spring+Ecosystem+%7C+Cloud+Native" alt="FoxyClauss - Java Developer" />
  </a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=FoxyClauss&label=Profile%20Views&color=F89820&style=for-the-badge" alt="Profile views" />
  <img src="https://img.shields.io/github/followers/FoxyClauss?label=Followers&style=for-the-badge&color=5382A1" alt="Followers" />
  <img src="https://img.shields.io/github/stars/FoxyClauss?label=Stars&style=for-the-badge&color=F89820" alt="Stars" />
  <img src="https://img.shields.io/badge/Java-21-F89820?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21" />
  <img src="https://img.shields.io/badge/Spring%20Boot-3.x-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot" />
</p>

---

## 👨‍💻 About Me

```java
/**
 * Senior Java Developer passionate about building
 * high-performance, scalable backend systems.
 */
@Developer
public class FoxyClauss implements ProblemSolver {

    private final String location = "🌍 Earth";
    private final String role = "Backend Engineer / Java Developer";
    private final String currentFocus = "Cloud Native, Microservices, System Design";
    private final String philosophy = "Clean Code > Clever Code";

    public Stack getTechStack() {
        return Stack.builder()
            .coreLanguage("Java 17/21", "Kotlin")
            .frameworks("Spring Boot 3", "Spring Cloud", "Spring Security", "Spring Data")
            .messaging("Apache Kafka", "RabbitMQ", "Redis Pub/Sub")
            .databases("PostgreSQL", "MongoDB", "Redis", "ClickHouse", "Elasticsearch")
            .infrastructure("Docker", "Kubernetes", "Helm", "Terraform")
            .ci_cd("GitHub Actions", "GitLab CI", "Jenkins", "ArgoCD")
            .observability("Prometheus", "Grafana", "OpenTelemetry", "ELK Stack")
            .testing("JUnit 5", "Testcontainers", "Mockito", "RestAssured", "ArchUnit")
            .buildTools("Maven", "Gradle")
            .ide("IntelliJ IDEA Ultimate")
            .build();
    }

    public List<String> getCurrentlyExploring() {
        return List.of(
            "Virtual Threads (Project Loom)",
            "GraalVM Native Images",
            "Spring Modulith",
            "Event-Driven Architecture",
            "Domain-Driven Design (DDD)"
        );
    }
}
```

---

## 📊 GitHub Analytics

<div align="center">
  <img height="195" src="https://github-readme-stats.vercel.app/api?username=FoxyClauss&show_icons=true&theme=github_dark&hide_border=true&count_private=true&include_all_commits=true&custom_title=GitHub%20Overview&icon_color=F89820&title_color=F89820&text_color=E1E4E8&bg_color=0D1117" />
  <img height="195" src="https://github-readme-stats.vercel.app/api/top-langs/?username=FoxyClauss&layout=compact&theme=github_dark&hide_border=true&langs_count=12&custom_title=Top%20Languages&icon_color=F89820&title_color=F89820&text_color=E1E4E8&bg_color=0D1117" />
</div>

<div align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=FoxyClauss&theme=github-dark&hide_border=true&background=0D1117&stroke=F89820&ring=F89820&fire=F89820&currStreakLabel=Current%20Streak&sideNums=E1E4E8&sideLabels=E1E4E8&dates=E1E4E8" alt="GitHub Streak" />
</div>

<div align="center">
  <img src="https://github-profile-trophy.vercel.app/?username=FoxyClauss&theme=github-dark&no-frame=true&no-bg=true&margin-w=8&margin-h=8&column=7" alt="Trophies" />
</div>

---

## 🏗️ Architecture & Design Patterns

<details>
<summary><b>🎯 Core Competencies (Click to expand)</b></summary>

### Microservices Architecture
- **Decomposition**: Domain-Driven Design, Bounded Contexts, Saga Pattern
- **Communication**: REST, gRPC, Async messaging (Kafka), Event Sourcing
- **Resilience**: Circuit Breaker (Resilience4j), Retry, Bulkhead, Rate Limiting
- **Data Consistency**: Eventual consistency, CQRS, Outbox Pattern

### Spring Ecosystem Mastery
| Module | Expertise | Use Cases |
|--------|:---------:|-----------|
| **Spring Boot 3** | ██████████ | Auto-configuration, Starters, Actuator, Native |
| **Spring Cloud** | ████████░░ | Config Server, Gateway, Service Discovery, Circuit Breaker |
| **Spring Security** | █████████░ | OAuth2/OIDC, JWT, Method Security, Resource Server |
| **Spring Data** | █████████░ | JPA, MongoDB, Redis, Elasticsearch, R2DBC |
| **Spring Integration** | ████████░░ | EIP Patterns, Message Channels, Adapters |
| **Spring Batch** | ████████░░ | Chunk/Tasklet processing, Partitioning, Scaling |

### Database & Persistence
- **PostgreSQL**: Advanced indexing, partitioning, advisory locks, JSONB
- **Redis**: Caching strategies, distributed locks, streams, Lua scripting
- **MongoDB**: Aggregation pipeline, sharding, transactions
- **Flyway/Liquibase**: Versioned migrations, repeatable migrations

### Observability & Operations
- **Metrics**: Micrometer + Prometheus, custom business metrics
- **Tracing**: OpenTelemetry, distributed tracing across services
- **Logging**: Structured logging (JSON), correlation IDs, log aggregation
- **Profiling**: Async Profiler, JFR, continuous profiling in prod

</details>

---

## 🚀 Featured Projects

| Project | Description | Stack | Status |
|:--------|:------------|:------|:------:|
| **`[distributed-task-scheduler]`** | Fault-tolerant job scheduler with dynamic scaling, exactly-once semantics | `Java 21` `Spring Boot 3` `Kafka` `PostgreSQL` `K8s` | 🟢 Active |
| **`[event-driven-ecommerce]`** | Microservices reference impl: Order, Payment, Inventory, Notification | `Java 17` `Spring Cloud` `Kafka` `MongoDB` `Docker` | 🟢 Active |
| **`[spring-boot-starter-kit]`** | Opinionated starter with observability, security, testing batteries included | `Java 21` `Spring Boot 3` `Gradle` `Testcontainers` | 🟡 Maintenance |
| **`[performance-playground]`** | Benchmarks: Virtual Threads vs Platform Threads, Reactive vs Imperative | `Java 21` `JMH` `GraalVM` `wrk` | 🟢 Active |
| **`[archunit-rules]`** | Custom ArchUnit rules for clean architecture enforcement in CI | `Java 17` `ArchUnit` `Maven` `GitHub Actions` | 🟢 Active |

> 💡 **Pin these repos** in your GitHub profile: *Settings → Profile → Customize pins*

---

## 📈 Contribution Activity

<div align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=FoxyClauss&theme=github-dark&hide_border=true&area=true&color=F89820&point=FFFFFF&line=F89820&bg_color=0D1117" alt="Activity Graph" />
</div>

<div align="center">
  <img src="https://github-contributor-stats.vercel.app/api?username=FoxyClauss&limit=5&theme=dark&combine_all_yearly_contributions=true" alt="Contributor Stats" />
</div>

---

## 🛠️ Tech Stack Visualized

<div align="center">
  <img src="https://skillicons.dev/icons?i=java,kotlin,spring,kafka,postgresql,mongodb,redis,elasticsearch,docker,kubernetes,helm,terraform,github,gitlab,jenkins,prometheus,grafana,linux,bash,maven,gradle,intellij&theme=dark&perline=14" alt="Tech Stack" />
</div>

---

## 🎯 Current Goals (2025)

- [ ] **Certification**: Oracle Certified Professional - Java 21 Developer
- [ ] **Open Source**: Contribute to Spring Framework / Spring Boot core
- [ ] **Learning**: Deep dive into Project Loom (Virtual Threads) & Structured Concurrency
- [ ] **Building**: GraalVM Native Image optimized Spring Boot 3 microservice
- [ ] **Sharing**: Publish 4+ technical articles on Java performance / architecture
- [ ] **Community**: Speak at 2+ Java conferences / meetups

---

## 📚 Technical Writing & Talks

| Title | Platform | Date | Topic |
|:------|:---------|:-----|:------|
| *Virtual Threads in Production: Lessons Learned* | Blog / Habr | 2024 | Project Loom, Structured Concurrency |
| *Spring Boot 3 Migration Guide* | GitHub Wiki | 2023 | Jakarta EE, Observability, Native |
| *Event-Driven Architecture with Kafka* | Team Tech Talk | 2023 | Outbox Pattern, Idempotency, Ordering |
| *Database Connection Pool Tuning* | Internal Wiki | 2022 | HikariCP, PG Bouncer, R2DBC |

---

## 🤝 Let's Connect

<div align="center">
  <a href="https://t.me/foxyclauss">
    <img src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" />
  </a>
  <a href="mailto:medvidarsen25@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=protonmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://github.com/FoxyClauss">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
</div>

---

## ☕ Support & Fun

<div align="center">
  
  ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
  ![Spring](https://img.shields.io/badge/Spring-6DB33F?style=flat-square&logo=spring&logoColor=white)
  ![Clean Code](https://img.shields.io/badge/Clean%20Code-✨-F89820?style=flat-square)
  ![TDD](https://img.shields.io/badge/TDD-🧪-5382A1?style=flat-square)
  ![Open Source](https://img.shields.io/badge/Open%20Source-❤️-F89820?style=flat-square)

  <br/><br/>

  <sub>
    <b>"First, make it work. Then, make it right. Finally, make it fast."</b><br/>
    — Kent Beck
  </sub>

  <br/><br/>

  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=0,2,10,20,30&height=80&section=footer&animation=fadeIn&fontAlignY=40&desc=Thanks%20for%20visiting%20my%20profile%21%20%F0%9F%91%8B&descAlignY=60&descAlign=50&descSize=16&fontColor=F89820" alt="Footer" />
</div>

---
