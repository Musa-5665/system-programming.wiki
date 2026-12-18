# Architecture
- sis-postgres: official postgres:latest image, data in named volume sis-pgdata
- sis-app: my own Dockerfile (ubuntu:24.04, C++17, CMake, libpqxx), runs with --rm
- sis-network: private bridge network, postgres port not published to host
- Orchestration: scripts/start.sh, stop.sh, reset.sh, status.sh, push.sh (no Docker Compose)