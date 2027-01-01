# Privacy and Safety

## Public versus private profile data

Publicly visible:
- Username.
- Explicitly selected non-sensitive profile details that are separately approved for display.

Private:
- Real name/display name used at registration.
- Email address.
- Phone number.
- Authentication material.
- Private settings and account recovery data.

Never serialize the full account database model into a pairing, session, or chat response. Build an allowlisted public-profile response.

## Pairing safety

- Pairing is opt-in; both participants must accept.
- Exactly two participants are permitted.
- Users can leave, block, and report.
- A block must prevent future matching and session invitations between the pair.
- Apply rate limits to pairing invitations, chat, and reports.
- Do not reveal a user's phone number or email to the other participant.

## Chat safety

- Chat is optional and session-scoped.
- Provide mute and report actions.
- Define retention and deletion rules before launch.
- Do not expose messages to unrelated users or other study pairs.

## Data handling

- Use TLS for network transport and secure storage for authentication tokens.
- Minimize stored personal data and document retention periods.
- Support account deletion and data export according to the final legal requirements.
- Keep private fields out of analytics, logs, notifications, and crash reports.
- Use synthetic data in tests and demos.
