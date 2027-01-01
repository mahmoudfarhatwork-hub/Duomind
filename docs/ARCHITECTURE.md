# Architecture Direction

This is a platform-neutral design. It does not freeze a mobile framework, backend, database, or real-time provider.

## Mobile client

The mobile client owns:
- registration and account settings;
- private account fields and public profile presentation;
- pairing queue and accept/decline flow;
- session timer, study goals, and shared session state;
- optional chat interface;
- focus settings and operating-system permission adapters;
- block/report and session exit flows.

## Backend boundaries

A service backend is required for global matching and multi-device session state. Proposed logical services:

- Identity and profile service: authentication, username uniqueness, private contact fields, and explicit public profile projection.
- Pairing service: queue management, consent, two-person capacity, expiration, and atomic session creation.
- Session service: participant membership, agreed duration, state transitions, reconnects, and termination.
- Chat service: optional session-scoped messages and abuse controls.
- Safety service: blocks, reports, rate limits, and moderation workflow.
- Notification service: minimal push notifications without exposing private profile fields.

The backend must enforce all membership, privacy, timer, and capacity rules. Hiding a button in the client is not an authorization boundary.

## Session state

Suggested lifecycle: waiting → invitation offered → both accepted → active → completed/ended. A decline, timeout, block, or safety action must produce a terminal or retryable state without leaving a phantom active session.

## Real-time communication

Use authenticated real-time updates for pairing and session state. Chat can use the same transport or a separate service. Reconnects must re-check server state and use server timestamps rather than trusting a device clock.

## Operating-system focus adapter

Keep device focus integrations separate from pairing/session logic. The adapter reports capability, permission state, active state, and user-visible reason. Unsupported or revoked permissions must degrade gracefully to in-app focus tools.

## Technology selection gates

Before choosing the implementation stack, compare Android background behavior, push delivery, secure credential storage, real-time reliability, operating costs, data deletion, privacy controls, and testability. No specific vendor is mandated by this bootstrap.
