# Focus Controls

## Levels of focus

1. In-app focus: simplify the DuoMind screen, hide optional social surfaces, show the agreed timer and study goal.
2. Notification focus: optionally reduce DuoMind notifications during the agreed session.
3. Device-level focus: integrate with system features only where supported and only after an explicit user action and permission grant.
4. App distraction controls: investigate platform-approved APIs. Explain the exact permission, limitations, and how to disable the feature.

## Android constraints

Android capabilities vary by OS version and device manufacturer. Usage access, Accessibility, notification policy access, and other permissions are not interchangeable. Do not request broad permissions unless the selected feature demonstrably needs them.

- Never use Accessibility APIs to conceal the service or mislead the user.
- Never prevent the user from opening settings, revoking permission, or leaving a session.
- Never interfere with emergency calls, accessibility functions, system settings, or essential apps.
- If an API cannot guarantee a restriction, describe it as a reminder or focus aid, not a hard block.
- The product must remain useful when all optional device-level permissions are denied.

## Session behavior

Focus settings are personal preferences, not a tool for one partner to control the other's device. One participant cannot remotely impose restrictions on the other participant.
