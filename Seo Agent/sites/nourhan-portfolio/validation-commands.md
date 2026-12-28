# Validation commands

install: npm ci
build: npm run build
start: npm start
test: unavailable; no test script or Angular test target configured
lint: unavailable; no lint script or Angular lint target configured

## Evidence and prerequisites

- `package.json` defines `ng`, `start` (`ng serve`), and `build` (`ng build`).
- `package-lock.json` exists and uses lockfileVersion 3, so use `npm ci` for the locked install.
- Locked Angular CLI/core/build packages require Node `^20.19.0 || ^22.12.0 || >=24.0.0`. The CLI/build packages list npm `^6.11.0 || ^7.5.6 || >=8.0.0`; use an npm version compatible with the selected Node version and lockfile v3.
- `angular.json` defaults to a production build, with initial bundle warning/error budgets of 1 MB / 2 MB. Output base is `dist/nourhan-portfolio`.
- Do not invent `npm test` or `npm run lint` checks while targets are absent.

## This setup run

Install, application build, browser tests, and live-site checks were not run. This change adds Markdown setup records only. Validation covers the source fingerprint, inventory anchors, config completeness and retained markers, local document links, whitespace, and allowed diff scope. No application build or runtime pass is claimed.
