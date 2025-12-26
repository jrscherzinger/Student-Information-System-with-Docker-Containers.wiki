## Student 1 – Week 2 Report
**Name:** Abdullah Kanbur  
**Role:** Application-level support and integration

---

## Overview
During Week 2, my responsibility was to ensure that the application layer
was fully compatible with Docker-based deployment and ready for database
integration, while supporting the team through code contributions and reviews.

---

## Application Docker Compatibility
- Verified that the application runs successfully inside a Docker container.
- Confirmed that the application does not rely on hard-coded local paths or
  Docker-incompatible assumptions.
- Tested the prebuilt Docker image using:
  ```bash
  docker run --rm 99efe/sis-app:week2

---

## Database Integration Readiness
Ensured that the application logic does not block database integration.

Confirmed that database connection details can be provided via environment
variables instead of hard-coded values.

Verified compatibility with the Docker Compose setup created in Week 2.

---

## Inter-Container Environment Verification
Observed the application running alongside the PostgreSQL container within
the Docker Compose environment.

Confirmed that the application container operates correctly within the same
Docker network as the database service.

GitHub Contributions
Contributed multiple commits to support application-level improvements.

Reviewed and approved Docker and C++ related pull requests.

Participated in issue tracking and project board updates for Week 2 tasks.

---

## Conclusion
All assigned Week 2 responsibilities for Student 1 were successfully completed.
The application is Docker-compatible, database-ready, and fully aligned with
the team's containerized architecture.

