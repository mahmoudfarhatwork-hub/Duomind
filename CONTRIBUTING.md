# Contributing

## Current stage

The repository is in bootstrap/specification. Do not represent planned features as implemented. Every behavior change should include tests or a clear manual acceptance plan.

## Commit convention

Use Conventional Commits:
- feat: user-visible capability
- fix: defect correction
- docs: documentation
- test: tests or validation
- refactor: behavior-preserving restructuring
- perf: performance improvement
- build: build or dependency change
- ci: automation
- chore: maintenance

Examples: feat: add two-person pairing; fix: reject a third session participant.

## Safety and privacy

Do not commit credentials, phone numbers, real user records, chat transcripts, session logs, or production data. Real names must not be exposed in public profile or pairing responses. App-blocking features must be transparent and permission-based.

## Pull requests

Explain the problem, proposed behavior, validation, privacy impact, and any platform permission requirement. Do not claim a platform can forcibly block other apps unless the capability has been verified on target devices.

## Releases

Release Please creates or updates release PRs from Conventional Commits on the default branch. PROJECT_STATUS.md is generated automatically and must not be edited manually.
