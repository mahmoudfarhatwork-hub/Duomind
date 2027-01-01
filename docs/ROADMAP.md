# Roadmap

## Stage 0 — Product and privacy foundation

- Finalize registration and public/private profile data contracts.
- Define exact-two pairing state machine and session lifecycle.
- Threat-model pairing, chat, reporting, and device focus permissions.
- Select mobile framework and backend after a small technical evaluation.

## Stage 1 — Account and pairing MVP

- Registration, sign-in, recovery, username uniqueness, and profile privacy.
- Pairing queue, invitation acceptance, decline, expiry, and block.
- Server-side invariant that each session has exactly two participants.

## Stage 2 — Study session

- Agreed duration, synchronized timer, reconnect handling, session goals, and checklist.
- Safe leave/end behavior and session history controls.

## Stage 3 — Optional chat and safety

- Session-scoped one-to-one chat.
- Mute, report, block, rate limiting, and moderation tools.
- Retention and deletion controls.

## Stage 4 — Focus features

- In-app focus mode and notification controls.
- Optional device-level integrations after OS-specific permission and reliability testing.
- Graceful fallback when permissions are denied or unavailable.

## Stage 5 — Release readiness

- Security and privacy review, accessibility, localization, device compatibility, battery/network tests, abuse-case tests, and account deletion acceptance.

Each stage is complete only after source implementation, automated tests, and a reproducible end-to-end acceptance workflow exist.
