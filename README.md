# Sopan Ashok Nikam

**Java Backend Developer · Spring Boot · REST APIs · PostgreSQL**

I spent nearly 1.5 years at Tata Consultancy Services (TCS) as a Programmer. I developed backend features for the Learning Management System in CHROMA HRMS using Java 17, Spring Boot, Spring MVC and PostgreSQL.

- Built a bulk attendance upload workflow with row-level validation. Fixed skipped records in large uploads by tracking each batch and checking the saved records in PostgreSQL.
- Developed REST APIs for in-app notifications and integrated Firebase Cloud Messaging for mobile alerts.
- Refactored a training report query with a common table expression to remove repeated subqueries. Tested changes using Postman and SQL.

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

**Test evidence:** 21 automated Java tests, a React production build and a Docker Compose smoke test passed in the documented CI run. The PostgreSQL integration test recorded one successful hold and 99 conflicts from 100 competing attempts.

[Source code](https://github.com/Sopannikam/RouteWeave) · [Engineering walkthrough](https://github.com/Sopannikam/RouteWeave/blob/main/docs/RouteWeave-Engineering-Overview.mp4) · [System design](https://github.com/Sopannikam/RouteWeave/blob/main/docs/design.md) · [Test results](https://github.com/Sopannikam/RouteWeave/actions/runs/51739514843)

This portfolio project uses simulated transport schedules and payments.

## Technical skills

| Area | Technologies |
| --- | --- |
| Languages | Java 17/21, SQL, JavaScript |
| Core Java | OOP, Collections, Generics, Exception Handling, Multithreading, Stream API, DSA |
| Backend | Spring Boot, Spring MVC, Spring Security, Spring Data JPA, Hibernate, RESTful APIs, JWT, Microservices fundamentals |
| Databases | PostgreSQL, MySQL, Redis, pgvector |
| AI & integration | Spring AI, Retrieval-Augmented Generation (RAG), Firebase Cloud Messaging |
| AI coding assistants | OpenAI Codex, GitHub Copilot |
| Testing & API tools | Unit Testing, JUnit, Mockito, Postman, Swagger UI, OpenAPI |
| DevOps & frontend | Git, Maven, Docker, GitHub Actions, Azure fundamentals, CI/CD, React, TypeScript |

## Java problem solving

[CrackYourPlacement](https://github.com/Sopannikam/CrackYourPlacement) — Java solutions for data structures and algorithms.
