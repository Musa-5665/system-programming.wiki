# Week 3 (09/12 - 18/12)

## Done
- C++ app with add, list, update and delete using libpqxx
- Every write uses a transaction, a failed command is rolled back
- Input validation, error messages with exit code 1, logging to logs/sis.log
- 10 tests (5 unit, 5 integration), run with scripts/test.sh on a separate sis_test database
- GitHub Actions CI runs shellcheck, start.sh and the tests on every push and pull request
- reset.sh removes containers, network and volume
- README, INSTALL and MANUAL are written
- Release v1.0 and Docker Hub image v1.0

## Problems
- My old gh version has no --branch flag for gh run list, so I filtered the runs differently
- Some copied lines were duplicated by mistake, I found and removed them

## Next
- Prepare the slides, the demo script and the Q&A answers
- Practice the live demo
