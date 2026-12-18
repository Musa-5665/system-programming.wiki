# Demo
1. ./scripts/start.sh (run twice to show idempotency)
2. ./sis add / list / update / delete
3. Duplicate email update -> error and rollback
4. ./scripts/stop.sh and start.sh -> data is kept
5. ./scripts/test.sh and shellcheck
6. ./scripts/reset.sh