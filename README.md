## Hi, I'm Daniel Fridman 👋

I'm a security operations manager moving into **backend development in Python and Java**. I run security operations at a multinational tech manufacturing site and lead a team of 20, with hands-on responsibility for access control, entry permits and security systems. My projects turn that domain knowledge into backend services: permit workflows, audit trails, reliable event publishing and anomaly detection on access logs.

- 🎓 B.Sc. in Computer Science and Mathematics, Ariel University
- 📍 Israel
- 💼 Open to junior backend developer roles (Python / Java)

## Tech stack

| Area | Tools |
| --- | --- |
| Languages | Java 21, Python 3.12 |
| Backend | Spring Boot 3.5, Spring Security (JWT, RBAC), FastAPI, Pydantic |
| Data | PostgreSQL, Flyway, Alembic, SQLAlchemy 2, pandas, scikit-learn |
| Messaging | Apache Kafka (transactional outbox pattern) |
| Testing & CI | JUnit 5, Testcontainers, pytest, ruff, GitHub Actions |
| DevOps | Docker, Docker Compose, Terraform (infrastructure sketch, not deployed) |

## Featured projects

### [Site Access Manager](https://github.com/dani4655/site-access-manager) · Java, Spring Boot
REST API for visitor and contractor entry permits at a secured site: an approval workflow, zone restrictions and safety-training checks, JWT with four roles, and a full audit log. Gate and permit events are published to Kafka through a transactional outbox, and optimistic locking blocks two approvals of the same permit at the same moment. 32 tests with Testcontainers.

### [Security Log Anomaly Detector](https://github.com/dani4655/security-log-anomaly-detector) · Python, FastAPI
Backend service that ingests badge-access logs and flags suspicious swipes (off-hours, impossible travel, denial bursts, concurrent badge use, first-time sensitive access) with explainable rules plus a scikit-learn IsolationForest. It also scores guard patrol quality from existing card-reader swipes, so no dedicated patrol checkpoints are needed. 49 tests.

Both projects run locally with Docker Compose and use synthetic data only. Nothing is deployed.

## Contact

- LinkedIn: [linkedin.com/in/daniel-fridman1](https://www.linkedin.com/in/daniel-fridman1/)
- Email: [Dani4655@gmail.com](mailto:Dani4655@gmail.com)
