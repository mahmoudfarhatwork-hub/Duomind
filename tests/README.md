# Test strategy

There is no application code yet. Planned test layers:

- Unit: profile privacy projections, matching rules, timer math, and state transitions.
- API integration: authorization, exactly-two capacity, invitation expiry, and duplicate-session prevention.
- Privacy: public endpoints never return real name, email, phone, or authentication data.
- Safety: block/report, leaving a session, chat membership, rate limits, and abuse cases.
- Mobile integration: permission denied/revoked, background/resume, battery saver, reconnect, and notification behavior.
- End-to-end: two synthetic accounts accept one session and no third account can enter.

Use synthetic accounts and messages only. Never commit real user records.
