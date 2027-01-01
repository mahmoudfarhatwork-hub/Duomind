# Product Requirements

## Product definition

DuoMind is a mobile-first study companion for exactly two people at a time. A study session is a private pair, never a group room. Matching may connect a learner with an unfamiliar person from another country, subject to availability and safety controls.

## Account registration

Required registration fields:
- Email address.
- Username.
- Phone number.
- Real name or display name.

Privacy rules:
- Username is the public identity shown to other learners.
- Real name/display name is private and must not be shown to a matched learner.
- Email and phone number are private account fields and must not be exposed to the other participant.
- Profile endpoints and chat payloads must use an explicit public-profile response model rather than returning the full account record.

## Pairing

- A user can be in at most one active study session.
- A session has exactly two distinct accepted participants.
- The second participant must explicitly accept the proposed pairing.
- If the second participant declines or times out, no session is created.
- A session cannot accept a third participant, even through a direct API request.
- Provide controls to leave, block, and report another user.
- Do not expose phone numbers, email addresses, or real names during matching.
- Matching filters can include study subject, language, availability, and preferred session length, but should not reveal sensitive profile details.

## Session duration and focus

- Both participants agree to the same session duration before it starts.
- Display a shared countdown, start time, and agreed end time.
- Either participant can end or leave the session.
- A disconnect should show a reconnecting state and must not silently extend the agreed duration.
- Include optional personal goals and a shared session checklist.
- Focus controls must be opt-in, reversible, and limited by operating-system capabilities.

## Chat

- Text chat is optional and can be disabled by either participant.
- Chat is available only to the two accepted session participants.
- Provide mute, block, and report actions.
- No public group chat is part of the product definition.
- Do not store more chat history than required for the documented product and safety policy.

## Focus controls and app access

- In-app focus tools can hide distracting in-app screens and silence DuoMind notifications during a session.
- Device-level controls may be offered only where the operating system supports them and the user grants the necessary permission.
- Explain each permission before requesting it and show when a focus integration is active.
- Never hide the controls, prevent the user from revoking permission, or block emergency/system-critical functions.
- Never claim the app can forcibly block every other mobile app on every Android device.

## MVP acceptance criteria

1. Registration and sign-in work with private account fields.
2. Public profile responses reveal username only.
3. Pairing creates a session only after exactly two users accept.
4. Server-side tests reject a third participant and duplicate active sessions.
5. Both users see the same agreed timer and session state.
6. Either user can leave and end participation safely.
7. Optional chat respects session membership and user controls.
8. Focus permissions are optional and revocable.
9. Block/report controls are available before, during, and after a session.
