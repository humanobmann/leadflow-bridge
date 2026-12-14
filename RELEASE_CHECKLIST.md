# LeadFlow Bridge release gate

- [x] Fictional example data only; no company or political source material included
- [x] Strict CSV headers and required fields
- [x] Sanitized row-level error messages
- [x] Authenticated local API and idempotent persistence
- [x] Bounded retries and non-finite Retry-After guard
- [x] Paginated authenticated list endpoint
- [x] Self-contained dashboard without embedded credentials
- [x] Three portfolio images in 4:3 format and 1000 × 750 upload exports
- [x] English and German Upwork case study and honest scope statement
- [x] [Personal GitHub repository](https://github.com/humanobmann/leadflow-bridge) is public
- [x] [GitHub Actions](https://github.com/humanobmann/leadflow-bridge/actions/runs/44104808670): package tests, loopback HTTP demo and wheel build on Python 3.10, 3.12 and 3.13 for commit `736447025ea4`
- [ ] Final review and green CI on the exact GitHub release commit
- [ ] Optional GitHub release `v2.0.0` approved and published
- [ ] Optional Upwork portfolio entry approved and verified live

Out of scope: live commercial CRM integration and production deployment.

Local test and package results are recorded under `verification/`. See `docs/security-review.md` for non-production limitations.
