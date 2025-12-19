# Docker Architecture – Week 1

During Week 1, the initial Docker-related setup and architectural planning of the project were completed.

## Implemented Files and Structure
- A dedicated *docker/* directory was created to organize container-related resources.
- A draft *docker-compose.yml* file was added to define the initial database service.
- A *.dockerignore* file was created to exclude unnecessary files from Docker builds.

## Architecture Planning
- The project was planned to use a container-based architecture.
- A PostgreSQL container was identified as the database service.
- The C++ application container was defined conceptually and will be implemented in later weeks.

## Current Scope (Week 1)
- Docker configuration files are in *planning and draft* stage.
- No production-ready Dockerfile is included at this stage.
- The focus was on defining structure rather than full container implementation.

## Next Steps
- Create a Dockerfile for the C++ application.
- Extend docker-compose.yml to include the application service.
- Integrate Docker build steps into the CI pipeline.

Responsible: Efe Öztürk