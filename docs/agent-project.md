# Project Guidelines

This repository hosts the IPAB offline Docker test laboratory, test case
template and viewer bundles, and E2E test cases consuming published `@ipab/*`
packages from npm.

- Do not reference `ipab` core source paths across repositories.
- Use `pnpm check` for daily static checks, builds, lint, and unit/mock tests.
- Docker-based E2E runs (`ipab-testlab prepare` / `ipab-testlab run`) are manual
  and are not executed by default in `pnpm check` or CI.
