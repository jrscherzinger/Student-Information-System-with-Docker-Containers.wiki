# Week 4 – Testing, Documentation and Final Release

## Overview
In Week 4, the project reached its final stage. The main focus of this week was
integrated system testing, final documentation, Docker Hub image verification,
and preparing the final release.

All components of the Student Information System were tested and finalized.

---

## Integrated System Testing
- The system was deployed using Docker Compose.
- Both containers (C++ application and PostgreSQL database) were tested together.
- End-to-end CRUD operations were verified:
  - Add student
  - List students
  - Update student
  - Delete student
- Database persistence and container communication were confirmed.

Result: The system works correctly without errors.

---

## Docker Compose Deployment
- Final Docker Compose configuration was used.
- Containers were rebuilt with `--no-cache` to ensure clean builds.
- The application container successfully connects to the PostgreSQL container.
- Private Docker network and volume persistence were verified.

---

## Docker Hub Verification
- Final Docker images were built and tested locally.
- Images are publicly available on Docker Hub.
- Docker Hub image links were added to the README.md file.
- Image functionality was verified by running the system using Docker Compose.

---

## Final Documentation
The following documentation files were finalized and reviewed:
- README.md
- INSTALL.md
- MANUAL.md
- CONTRIBUTING.md

All documentation reflects the final state of the project and includes
installation steps, usage instructions, and contribution guidelines.

---

## GitHub Process
- All development was completed via Pull Requests.
- Code reviews were performed before merging.
- The develop branch was merged into main using a Pull Request.
- Final release tag **v1.0** was created from the main branch.

---

## Final Release
- Release version: **v1.0**
- Branch: **main**
- This release represents the final submission of the project.
- All Week 4 requirements were completed successfully.

---

## Conclusion
The Student Information System project was successfully completed.
All technical, documentation, and process requirements for Week 4 were fulfilled.
The project is ready for evaluation and presentation.
