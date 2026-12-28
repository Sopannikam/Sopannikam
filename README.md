# Sopan Ashok Nikam

**Java Backend Developer · Spring Boot · REST APIs · PostgreSQL**

Former Systems Engineer at Tata Consultancy Services (TCS), with nearly 1.5 years of experience supporting and maintaining enterprise banking applications. I work with Java, Spring Boot, RESTful APIs, SQL, Hibernate/JPA, unit testing, debugging and CI/CD. My portfolio focuses on reliable backend services, database transactions and practical AI integration.

Open to Java Developer, Java Backend Developer and Associate Software Engineer roles.

[LinkedIn](https://www.linkedin.com/in/sopan-nikam/) · [Portfolio project](https://github.com/Sopannikam/RouteWeave)

## Featured project — RouteWeave AI

**Intelligent Journey Planning & Seat Optimization Platform**

RouteWeave is a seat-aware intercity journey planner. It reuses seats across non-overlapping segments and suggests a bus transfer when no single seat is available for an entire journey.

For example: **Sambhajinagar → Ahilyanagar → Pune** — take one bus to Ahilyanagar, then connect to another bus if the onward segment is full.

| Backend capability | Implementation |
| --- | --- |
| Booking consistency | Atomic multi-leg reservations, PostgreSQL transactions, pessimistic locking and expiring holds |
| Reliability | Idempotent booking requests, simulated payments, transactional outbox and Redis caching with database revalidation |
| Security & APIs | Spring Security, JWT, role checks, rate limiting, Flyway, OpenAPI and Actuator |
| AI travel assistant | Spring AI and pgvector retrieval-augmented generation (RAG) over PDF and text policies, source references and keyword-search fallback |

[![RouteWeave CI](https://github.com/Sopannikam/RouteWeave/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Sopannikam/RouteWeave/actions/workflows/ci.yml)

**Test evidence:** 21 automated Java tests, a React production build and a Docker Compose smoke test passed in the documented CI run. The PostgreSQL concurrency test recorded one successful hold and 99 conflicts from 100 competing attempts.

[Source code](https://github.com/Sopannikam/RouteWeave) · [Engineering walkthrough](https://github.com/Sopannikam/RouteWeave/blob/main/docs/RouteWeave-Engineering-Overview.mp4) · [System design](https://github.com/Sopannikam/RouteWeave/blob/main/docs/design.md) · [Test results](https://github.com/Sopannikam/RouteWeave/actions/runs/51739514843)

RouteWeave uses simulated transport schedules and payments; it is a portfolio implementation, not a live ticketing service.

## Technical skills

| Area | Technologies |
| --- | --- |
| Languages | Java, SQL, JavaScript |
| Core Java | OOP, Collections, Generics, Exception Handling, Multithreading, DSA |
| Backend | Spring Boot, Spring MVC, Spring Security, Spring Data JPA, Hibernate, RESTful APIs, JWT, Microservices |
| Databases | PostgreSQL, MySQL, Redis, pgvector |
| AI integration | Spring AI, Retrieval-Augmented Generation (RAG) |
| Testing & API tools | Unit Testing, JUnit, Mockito, Postman, Swagger/OpenAPI |
| DevOps & frontend | Git, Maven, Docker, Docker Compose, GitHub Actions, Azure, CI/CD, React, TypeScript |

## Java problem solving

[CrackYourPlacement](https://github.com/Sopannikam/CrackYourPlacement) — Java solutions for data structures and algorithms.
