# Week 2 (02/12 - 08/12)

## Done
- start.sh creates the private network and named volume, starts PostgreSQL, waits with pg_isready, builds the app image and runs the app container
- start.sh can be run twice without errors (idempotent), also when the database container is stopped
- stop.sh and status.sh are ready
- push.sh builds, tags and pushes the image to Docker Hub (first image v0.1)
- All scripts are clean with shellcheck

## Problems
- postgres:latest is now version 19 and stores data in a different folder, so I changed the volume mount path to /var/lib/postgresql
- Docker prints a warning that the legacy builder is deprecated, it does not break anything

## Next week
- C++ CRUD with libpqxx and transactions
- Input validation, error handling and logging
- Unit and integration tests
- GitHub Actions CI, reset.sh
- README, INSTALL and MANUAL, release v1.0
