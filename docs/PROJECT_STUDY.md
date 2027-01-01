# DuoMind — Full Project Study

**Research cut-off:** 1 January 2027  
**Study type:** Product, market, technical, privacy, safety, operational, and commercial feasibility  
**Current repository state:** Specification/bootstrap only. No mobile client, backend, matching service, chat, or focus-control implementation is present.

## 1. Executive decision

**Recommendation: conditional GO — build a small, safety-first one-to-one study MVP and validate repeat use before adding complex device controls or rich communication.**

DuoMind's promise is clear: two learners agree on a study session, share a timer and goals, and keep each other accountable. The strongest differentiator is not simply "study with strangers"; services already pair people for productivity. It is the combination of a study-specific flow, exactly two participants, mutually agreed session duration, privacy-preserving profiles, and useful study structure without turning into a group social network.

The main risks are:
1. Cold-start: a matching service is only useful when a suitable partner is available at the right time, language, and subject.
2. Safety: matching strangers and enabling chat requires real moderation, blocking, reporting, and operational response.
3. Platform limitations: a normal mobile app cannot promise to forcibly block every other app on every phone.
4. Privacy/legal compliance: the planned account fields include personal data, and the service would process data across a network.
5. Operating cost: real-time service, notifications, moderation, support, and account lifecycle continue after the first release.

**Recommended V1:** account + private profile + two-person matching + explicit mutual acceptance + shared server-authoritative timer + goals/checklist + leave/block/report + limited optional text chat only after safety workflows are ready. Use in-app focus features first. Do not include voice/video calls or force-blocking other apps in the first release.

## 2. Product definition

### 2.1 Problem

Some learners struggle to start or continue a planned study period when working alone. A second person who has also agreed to focus can create accountability. DuoMind aims to turn that into a structured study session rather than an open-ended social chat.

This is a hypothesis requiring real-user validation. Do not assume that users will consistently match, stay focused, or return merely because a timer and chat exist.

### 2.2 Primary users

| Segment | Need | Priority |
|---|---|---|
| University students | A partner for a defined study block and subject | Primary |
| Independent/self-directed learners | External accountability and routine | Primary |
| Language learners | A compatible language/time slot and shared goal | Secondary |
| Existing friends | A private two-person study session | Secondary; can help cold-start |
| Open-ended social/chat users | Casual conversation or broad social discovery | Not the target |

### 2.3 Product positioning

**Proposed positioning:** “A focused study session with one compatible partner — agree on the time, set your goals, and study together.”

DuoMind is not a dating service, random chat room, group study server, or general social network. Its matching, chat, and notifications should support the study session rather than compete with it.

## 3. Market and competitor review

### 3.1 Closest benchmark: Focusmate

Focusmate is a direct reference for online accountability/body-doubling. Its public product pages describe matching with another person, sharing goals, then focusing together. It offers 25-, 50-, and 75-minute sessions and uses browser-based video calls. Its public pricing page currently lists three free sessions per week and Plus at $8/month billed annually or $12/month billed monthly.

| Focusmate benchmark | DuoMind opportunity |
|---|---|
| General-purpose virtual coworking/accountability | Study-specific pairing and study goals |
| Fixed 25/50/75-minute session options | Mutually agreed duration, including a custom supported duration |
| Video call is central to the published workflow | Text-first and no mandatory camera in V1 |
| Partner accountability | Shared checklist, subject/language matching, study session state |
| Free tier with paid unlimited sessions | Freemium can be tested after retention and costs are known |

The Focusmate feature and price details above are facts from its current public pages, not a claim about its internal architecture.

### 3.2 Market conclusion

There is evidence that the one-to-one accountability concept exists and has a user base; the precise size of demand for DuoMind's study-only, no-mandatory-video, mobile-first version is unknown. Do not claim that the idea has no competition.

A defensible gap to test:
- A study-specific rather than general productivity flow.
- Exactly two people, with no group-room drift.
- Session time agreed by both participants.
- Study subject/language/availability matching.
- A lightweight, private, optional text channel.
- Transparent, permission-based focus assistance.
- Username as the only public identity; contact and real-name fields remain private.

## 4. Target audience and age-scope decision

The current idea involves pairing with people the user may not know and optional communication. This is a safety-sensitive product decision.

Google Play's current Developer Program Policy says social apps focused on chatting with people users do not know, or anonymous chatting, must not target children. It also requires relevant child-safety standards for covered social/random-chat apps. Apple requires user-generated-content apps to provide filtering, reporting, blocking, and published contact information; it also flags random/anonymous chat-style experiences.

**Recommended launch scope:** launch the stranger-matching service as an adult-oriented product (18+) only after a suitable age and legal-compliance design has been reviewed. Do not market stranger matching to children. If a younger-student edition is ever considered, it needs a different, restricted product model with no open stranger discovery and a separate legal/safety review.

This is a product and platform-policy recommendation, not a method for bypassing age rules.

## 5. Product scope

### 5.1 V1 — mandatory

**Accounts and identity**
- Registration and sign-in.
- Unique username.
- Email and account recovery.
- Real/display name and contact details remain private.
- Explicit public-profile response allowlist: username only by default.
- Account deletion and privacy controls.
- Rate limits and abuse-resistant sign-up/pairing.

The current product requirements list email, username, phone number, and real/display name at registration. Keep that as the baseline requirement for this study, but validate whether phone number must be mandatory. It increases sensitive data handling and can add verification cost and registration friction. Do not collect a field merely because it may be useful later.

**Matching**
- User selects subject, language, available time, and desired session duration.
- Queue shows only the minimum compatible public details.
- A candidate pairing is an invitation, not an active session.
- Both participants must explicitly accept.
- Decline, timeout, block, or cancellation creates no active session.
- One active study session per user.
- A session has exactly two distinct accepted participants.
- Third-party join attempts and duplicate active sessions are rejected server-side.
- User can leave or cancel safely.

**Session**
- Shared countdown with server-authoritative start/end times.
- Both participants see the same session state.
- Session begins only after both accept the same duration.
- Optional personal goal and shared checklist.
- Reconnect restores state from the server; it does not reset or silently extend the timer.
- End-of-session reflection is private and lightweight.

**Safety**
- Block and report accessible before, during, and after a session.
- Report reasons and evidence-handling rules.
- Mute and leave controls.
- Rate limits for invitations and messages.
- Moderation queue and published community standards.
- Published support/contact path.
- Clear account deletion and data retention policy.

### 5.2 V1 communication limits

Recommended first release:
- Optional text-only chat, limited to the two accepted participants.
- Chat may be disabled by either participant.
- No public posts, group rooms, attachments, voice calls, video calls, livestreaming, or anonymous open chat.
- No media exchange in the MVP unless there is a demonstrated study requirement and a moderation plan.

Text chat still requires reporting, blocking, abuse handling, and retention rules. Do not ship chat as an unmoderated feature.

### 5.3 Focus controls — realistic scope

**Reliable baseline**
- In-app focus screen.
- Hide distracting DuoMind navigation during a session.
- Silence DuoMind's own non-essential notifications during the session.
- Optional focus reminders and session-end notification.
- Clear indication of which device permissions are active.

**Android limitations**
- Android's UsageStatsManager can report app-use statistics when the relevant access is granted.
- DevicePolicyManager.setPackagesSuspended is restricted to a device owner, profile owner, or authorized delegate. A normal consumer app must not promise that it can forcibly suspend arbitrary apps on every phone.
- OEM battery restrictions and permission revocation also affect reliability.

**Apple limitations**
- Screen Time-related Family Controls / Managed Settings require Apple's Family Controls capability/entitlement and user authorization. Availability and review requirements must be verified with a real developer account before committing to a blocking feature.

**Decision:** device-level blocking is not a V1 promise. Build a truthful, useful in-app focus mode first; treat operating-system integrations as optional, platform-specific experiments.

## 6. Main user journeys

### 6.1 First-time learner
1. Reads the privacy and age-scope explanation.
2. Registers and chooses a username.
3. Sets study subject, language, and availability.
4. Chooses a preferred session duration.
5. Enters the matching queue.
6. Reviews a limited public profile and receives an invitation.
7. Accepts or declines.
8. If both accept the same terms, the session becomes active.

### 6.2 Active session
1. Both participants see the agreed start and end time.
2. Each enters a personal goal; the pair may create a shared checklist.
3. Optional text chat remains scoped to the pair.
4. A disconnect shows reconnecting and fetches authoritative server state.
5. Either person can leave or report/block the other.
6. The session ends at the agreed time or when ended by an authorized participant.

### 6.3 Repeat partner
- Allow users to favorite or reconnect with a previously accepted partner only when both consent.
- A block always overrides favorites and prevents new invitations.
- Do not reveal private contact information to preserve a repeat connection.

## 7. Technical architecture

### 7.1 Recommended MVP stack

**Mobile:** Flutter is the leading candidate for one shared Android/iOS application, with native platform adapters for operating-system focus APIs. Run a short Flutter-versus-React-Native prototype before freezing this decision.

**Backend:** Supabase is a suitable MVP candidate:
- PostgreSQL for transactional pairing/session data.
- Supabase Auth for identity.
- Row Level Security for user/session data boundaries.
- Realtime for session and pairing updates.
- Edge Functions or database RPC for privileged state transitions.
- Push notifications through a separate push provider integration.

Supabase Free is useful for development, but projects can pause after a week of low activity. The currently published Free plan includes 500 MB database and 1 GB file storage; Realtime limits currently list 200 concurrent connections and 100 messages/second. The current Pro base is listed at $25/month, before additional usage. These limits and prices can change; recheck before launch.

Do not use the free tier as a production availability guarantee.

### 7.2 Backend service boundaries

1. Identity/profile: auth, username uniqueness, private contact data, and public-profile projection.
2. Pairing: queue, compatibility, invitation, acceptance, expiration, and atomic session creation.
3. Session: participants, duration, state, server timestamps, reconnect, and termination.
4. Chat: optional text messages with session membership checks.
5. Safety: block, report, rate limits, moderation state, and audit records.
6. Notifications: minimal payloads that do not reveal email, phone, or real name.

### 7.3 Data model outline

| Entity | Purpose | Key protection |
|---|---|---|
| accounts | Auth identity and private contact fields | Never returned as a public profile |
| public_profiles | Username and explicitly approved public fields | Allowlist only |
| study_preferences | Subject, language, availability, duration range | User-controlled visibility |
| match_queue | Eligible user and matching state | Server-side queue operations |
| invitations | Candidate pair, consent status, expiry | Both users must accept |
| sessions | Agreed duration and authoritative lifecycle | Atomic state transitions |
| session_members | Exactly two unique users per session | Server transaction + unique constraints |
| messages | Optional session-scoped text | Membership check on every read/write |
| blocks | Prevent matching and communication | Enforced in matching and session creation |
| reports | Safety reports and moderation workflow | Restricted staff access and audit trail |
| device_permissions | Capability and opt-in state | Minimal, revocable, platform-specific |

The exact-two rule must be enforced in the database/service transaction, not only by hiding a third-person button in the client. Realtime events are signals; the database remains the source of truth.

### 7.4 Timer and reconnect model

- Store accepted duration and start/end timestamps on the server.
- Clients display remaining time computed from server time, not by independently counting from local start.
- Reconnect fetches the current server state.
- Duplicate requests use idempotency keys.
- A timeout or decline invalidates the pending invitation.
- Either participant leaving performs a deterministic transition and informs the other participant.

### 7.5 Security baseline

- TLS in transit and managed encryption at rest.
- Strict Row Level Security tests for every private table.
- Separate private contact data from public profile data.
- Admin/moderator privileges are least-privilege and audited.
- Never put email/phone/real name into notifications, analytics, or crash reports.
- Rate-limit account creation, invitations, matching, and messages.
- Use synthetic user data in tests.
- Define backup, incident response, retention, and deletion behavior before public launch.

## 8. Legal, privacy, and app-store readiness

### 8.1 Egypt

Egypt's Personal Data Protection Law No. 151 of 2020 has an Executive Regulation issued by Decree No. 816 of 2025. The Personal Data Protection Center states that it is the competent authority and is responsible for licensing/permits and compliance guidance. A legal update published on 7 October 2026 states that the one-year compliance grace period was due to expire on 31 October 2026.

As of this study date (1 January 2027), that stated date has passed. Before processing real Egyptian users' personal data or choosing cross-border hosting, obtain current advice from an Egyptian data-protection lawyer and confirm applicable PDPC licenses, permits, registrations, transfer conditions, and controller/processor obligations.

This study is not legal advice and does not decide whether a specific license is required for this exact business model.

### 8.2 Google Play and Apple review

- Publish clear community standards and safety contact details.
- Provide report and block functionality.
- Establish moderation response ownership and documented escalation.
- Do not target children with stranger-matching or anonymous-chat features under Google's current policy.
- Review Apple's user-generated-content and random/anonymous-chat rules before enabling any communication feature.
- Offer account deletion in-app when account creation is supported.
- Ensure app-store privacy disclosures accurately describe data collection and sharing.

### 8.3 Privacy design

The user's real/display name, email, and phone must never be visible to the matched partner. Keep phone verification separate from public profile data. Minimize data retention and define deletion behavior for sessions, messages, reports, backups, and legal retention obligations.

## 9. Business model

### 9.1 Proposed Freemium direction

Start with a genuinely useful free tier. Potential paid value, to validate only after retention is demonstrated:
- More session history and personal study insights.
- Advanced matching preferences.
- Repeat-partner scheduling.
- Custom session templates and focus routines.
- Optional student/community plans.

Do not sell user data, sell priority access to safety moderation, or put essential block/report capabilities behind a paywall. Avoid advertising in study sessions; it conflicts with the focus proposition.

Do not set prices before testing willingness to pay and calculating operating costs.

### 9.2 Cost drivers

- Backend database and realtime usage.
- Push notification provider and delivery reliability.
- Email and phone verification.
- Moderation and user support.
- App-store developer accounts and payment fees.
- Legal/privacy compliance.
- Analytics that respect the privacy promise.
- Voice/video media infrastructure, if ever introduced.

Avoid video in V1 because it adds bandwidth, moderation, privacy, and reliability burdens without being necessary to validate the core study-pair idea.

## 10. Go-to-market and cold-start plan

**Launch wedge:** one initial language/community with enough overlapping study times. Start with a university-oriented pilot rather than claiming a global matching pool from day one. Expand language/time-zone coverage only when matching supply is adequate.

1. Conduct 15–20 interviews with university and independent learners.
2. Run a closed pilot with invited adult participants and scheduled matching windows.
3. Measure actual partner availability and completed sessions.
4. Add more matching hours and language pools only when the first pool has healthy supply.
5. Test repeat-partner behavior before broad paid acquisition.

### Proposed pilot targets (hypotheses, not external facts)

- At least 70% of eligible queue requests receive a compatible invitation during announced pilot windows.
- At least 60% of mutually accepted sessions reach the agreed end.
- At least 25% of first-session users return within seven days.
- Every report is recorded, assigned, and handled within the published response target.
- Zero unauthorized disclosure of contact fields.
- Zero accepted sessions with anything other than two distinct participants.

If the matching rate is poor, solve supply density before adding features.

## 11. Risks and mitigations

| Risk | Severity | Mitigation / release gate |
|---|---|---|
| Harassment or unsafe contact | Critical | Adult-oriented scope, no anonymity, block/report, moderation operations, text-only limited chat |
| Child-safety/store-policy rejection | Critical | Do not target children with stranger matching; review policies and legal design before launch |
| Cold-start and no compatible partner | Critical | Start with one dense community and scheduled availability windows |
| Private data exposure | Critical | Public/private data separation, RLS, API allowlists, security tests |
| False promise of app blocking | High | In-app focus first; platform capability disclosure and native proof-of-concept |
| Timer divergence or stale sessions | High | Server-authoritative timestamps, idempotent transitions, reconnect tests |
| Spam and fake accounts | High | Rate limits, abuse monitoring, minimal verified account controls |
| Moderation cost | High | Limit communication surfaces and create a staffed response process before public launch |
| Cloud cost/availability | Medium–High | Monitor usage, test Free limits, budget for production plan and backups |
| Cross-border data and legal compliance | Critical | Egyptian legal review and PDPC requirements before public data processing |

## 12. MVP acceptance tests

- [ ] Registration and recovery work.
- [ ] Public profile reveals username only.
- [ ] Contact details never appear in pairing, session, chat, notification, or logs.
- [ ] Pairing requires two explicit acceptances.
- [ ] Third participant is rejected by server/database.
- [ ] A user cannot hold two active sessions.
- [ ] Blocked users cannot match or message each other.
- [ ] Invitation expiry, decline, and cancellation leave no active session.
- [ ] Both clients receive the same server-authoritative timer.
- [ ] Reconnect resumes the correct timer and session state.
- [ ] Chat is available only to the accepted pair and can be disabled.
- [ ] Report/block/support flows are tested end to end.
- [ ] Account deletion and data-retention behavior are tested.
- [ ] RLS tests prove one user cannot read another user's private data.
- [ ] Unsupported focus integrations degrade to in-app focus without misleading claims.
- [ ] Store-policy, privacy, and legal review completed before public release.

## 13. Open decisions

1. Is phone number mandatory at registration, and what concrete abuse-control need justifies collecting it?
2. Is the first public release adult-oriented (recommended for stranger matching), or should matching be limited to known contacts?
3. Is text chat included at launch or postponed until moderation is operational?
4. What age/region and language is the first pilot for?
5. Flutter versus React Native after a short technical prototype.
6. Supabase versus a self-hosted backend after the expected usage and legal hosting constraints are known.
7. Which regions may host user data, and what PDPC conditions apply?
8. What is the published response target and who handles safety reports?
9. Which device-focus features can be proven on actual Android/iOS devices?

## 14. Overall assessment

| Dimension | Assessment |
|---|---|
| Problem clarity | Good |
| Competitive differentiation | Plausible, not yet proven |
| MVP technical feasibility | Good |
| Global matching from day one | Poor without initial user density |
| Safety and moderation burden | High |
| Mobile focus-blocking feasibility | Limited and platform-dependent |
| Privacy/legal complexity | High |
| Commercial viability | Unknown until retention and willingness-to-pay tests |
| Current implementation readiness | Bootstrap/specification only |

**Final recommendation:** Build the narrow matching/session core first, and do not release stranger matching until age scope, privacy, safety operations, moderation, and applicable legal requirements are ready. The shared timer and reliable two-person session are the core product; operating-system app blocking is a secondary enhancement, not the product foundation.

## Sources

- [Focusmate product and workflow](https://www.focusmate.com/)
- [Focusmate pricing](https://www.focusmate.com/pricing/)
- [Android UsageStatsManager reference](https://developer.android.com/reference/android/app/usage/UsageStatsManager)
- [Android DevicePolicyManager reference](https://developer.android.com/reference/android/app/admin/DevicePolicyManager)
- [Apple Family Controls documentation](https://developer.apple.com/documentation/Xcode/configuring-family-controls)
- [Apple App Review Guidelines — User-Generated Content](https://developer.apple.com/app-store/review/guidelines/)
- [Google Play Developer Program Policy](https://support.google.com/googleplay/android-developer/answer/18977446)
- [Supabase pricing](https://supabase.com/pricing)
- [Supabase Realtime limits](https://supabase.com/docs/guides/realtime/limits)
- [Supabase Free/Pro database cost explanation, updated 27 October 2026](https://supabase.com/kb/faqs/platform/database-only-cost)
- [Egyptian Personal Data Protection Center — FAQ](https://pdpc.gov.eg/faq)
- [Baker McKenzie: Egypt PDPL update, 7 October 2026](https://www.bakermckenzie.com/en/insights/egypt-personal-data-protection-law-update)

Research snapshot: 1 January 2027. Platform policies, prices, legal requirements, and API entitlement rules must be rechecked before release.
