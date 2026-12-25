# Sopan Ashok Nikam

**Java Backend Developer · Spring Boot · PostgreSQL · Applied AI**

Former Systems Engineer at Tata Consultancy Services (TCS), with around 1.5 years of experience in banking application support, incident investigation and troubleshooting. I'm focused on Java backend development, particularly reliable APIs, transactional systems database design and AI applications grounded in verified data.

Open to Java Developer, Java Backend Developer and Associate Software Engineer roles, including teams building AI applications.

[LinkedIn](https://www.linkedin.com/in/sopan-nikam/) · [Flagship project](https://github.com/Sopannikam/RouteWeave)

## Featured project — RouteWeave AI

**Seat-aware intercity journey planning and booking**

When a passenger cannot get a seat for an entire journey, RouteWeave identifies available travel segments and suggests changing seats or buses instead of rejecting the journey.

For example: **Sambhajinagar → Ahilyanagar → Pune** — take one bus to Ahilyanagar, then connect to another bus when the onward section is unavailable.

| Backend capability | Implementation |
| --- | --- |
| Booking consistency | PostgreSQL transactions, pessimistic locking and segment-level inventory |
| Reliability & security | Retry-safe holds, a PostgreSQL transactional outbox for tickets and notifications, Redis caching and JWT authentication |
| AI travel assistant | Recoverable PDF and text ingestion, Spring AI, pgvector retrieval, page citations, read-only booking tools and offline fallback |

[![RouteWeave CI](https://github.com/Sopannikam/RouteWeave/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Sopannikam/RouteWeave/actions/workflows/ci.yml)

**Verified:** 21 Java tests, a React production build and a Docker Compose smoke test passed. A PostgreSQL test confirmed one successful hold and 99 clean conflicts from 100 competing booking attempts.

[Source code](https://github.com/Sopannikam/RouteWeave) · [Engineering walkthrough](https://github.com/Sopannikam/RouteWeave/blob/main/docs/RouteWeave-Engineering-Overview.mp4) · [System design](https://github.com/Sopannikam/RouteWeave/blob/main/docs/design.md) · [Test results](https://github.com/Sopannikam/RouteWeave/actions/runs/51739514843)

## Technical skills

| Area | Technologies |
| --- | --- |
| Languages | Java, SQL |
| Backend | Spring Boot, Spring MVC, REST APIs, Spring Data JPA, Hibernate, Spring Security |
| Data | PostgreSQL, MySQL, Redis |
| Testing & tools | JUnit, Mockito, Maven, Git, Postman, Docker |
| AI integration | Spring AI, RAG, pgvector |

## Java problem solving

[CrackYourPlacement](https://github.com/Sopannikam/CrackYourPlacement) — Java solutions covering arrays, strings, collections, linked lists, trees, graphs and other data structures and algorithms.

