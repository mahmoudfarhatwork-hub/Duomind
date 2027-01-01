# DuoMind

**A focused study session for exactly two people.**

DuoMind is planned as a mobile-first study companion that pairs two learners for a mutually agreed session. A session is always one-to-one; it is not a group room.

## Product commitments

- Exactly two participants per study session.
- The pair agrees on the session duration and can end it.
- Optional private chat; chat is not required to study together.
- Shared timer, session goals, progress state, and lightweight collaboration.
- Focus tools should reduce distractions without pretending the app can override operating-system permissions.
- Privacy-first profiles: other users see the username, not the user's real name.
- Blocking, reporting, leaving a pair, and consent controls are essential safety features.

## Registration and profile privacy

Registration collects an email address, username, phone number, and real/display name. The real name is private and is not shown to other users. The username is the public identity displayed in pairing, sessions, and chat.

## Focus controls

DuoMind may offer app-distraction controls where the operating system supports them and the user explicitly grants the required permission. Android restrictions, battery behavior, OEM differences, and revoked permissions must be handled transparently. The app must never claim it can forcibly block every other app on every device.

See [docs/PROJECT_STUDY.md](docs/PROJECT_STUDY.md) for the researched product, market, technical, privacy, safety, and feasibility study.

## Repository status

This repository is at the **bootstrap/specification stage**. The initial commit establishes requirements, architecture, privacy rules, development guidance, and automated project-status tracking. It does not claim that matching, chat, or app blocking is already implemented.

See PROJECT_STATUS.md for automatically refreshed repository activity, docs/PRODUCT_REQUIREMENTS.md for product behavior, and docs/ROADMAP.md for staged delivery.

## Versioning

The `version.txt` file records the current development version. When a Git tag or GitHub Release is published, `PROJECT_STATUS.md` automatically detects it and displays the released version, release date, and repository activity. It also refreshes after pushes, pull requests, issues, comments, and completed validation workflows.

Use version tags for actual application releases (for example, `v1.0.0`). Do not create a release tag for a documentation-only change.
