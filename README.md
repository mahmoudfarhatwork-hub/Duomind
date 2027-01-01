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

## Repository status

This repository is at the **bootstrap/specification stage**. The initial commit establishes requirements, architecture, privacy rules, development guidance, and automated project-status tracking. It does not claim that matching, chat, or app blocking is already implemented.

See PROJECT_STATUS.md for automatically refreshed repository activity, docs/PRODUCT_REQUIREMENTS.md for product behavior, and docs/ROADMAP.md for staged delivery.

## Versioning

The current development version is stored in `version.txt`. Release Please monitors Conventional Commits on `main` and proposes the next version plus changelog in a release pull request. After that release PR is merged, GitHub tags/releases and `PROJECT_STATUS.md` are refreshed automatically.

**One-time GitHub setting:** open **Settings → Actions → General → Workflow permissions** and enable **Allow GitHub Actions to create and approve pull requests**. Without this repository setting, Release Please can prepare its release branch and changes but GitHub blocks it from opening the release pull request.


Releases and changelog updates are automated with Release Please. Use Conventional Commits on the main branch (for example, feat: add pair matching, fix: prevent a third participant). The generated status file follows tags, releases, pull requests, and CI events.
