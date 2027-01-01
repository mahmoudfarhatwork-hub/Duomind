# Security Policy

## Reporting

Do not publish credentials, personal data, chat content, or a reproducible exploit in a public issue. Use GitHub's private vulnerability reporting or contact the repository owner privately through GitHub.

## Current scope

This repository is at bootstrap/specification stage. No production service, account store, pairing server, or chat system is claimed to exist yet.

## Baseline requirements

- Enforce exactly two distinct participants for every session.
- Authenticate and authorize every session, chat, and profile operation server-side.
- Protect private profile fields and avoid exposing real names.
- Provide block, report, leave-session, and account safety flows.
- Avoid storing chat content longer than needed.
- Treat app-control permissions as explicit, revocable, and visible to the user.
