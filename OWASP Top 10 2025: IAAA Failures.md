# OWASP Top 10 2025: IAAA Failures

- failures in how Identity, Authentication, Authorisation, and Accountability (IAAA) is implemented in the application
- A01: Broken Access Control
- A07: Authentication Failures
- A09: Logging & Alerting Failures

- A01: Broken Access Control happens when the server doesn’t properly enforce who can access what on every request. A common occurence of this is IDOR (Insecure Direct Object Reference): if changing an ID (like ?id=7 → ?id=6) lets you see or edit someone else’s data, access control is broken.
- A07: Authentication Failures happen when an application can’t reliably verify or bind a user’s identity. Common issues include:
  - username enumeration
  - weak/guessable passwords (no lockout/rate limits)
  - logic flaws in the login/registration flow
  - insecure session or cookie handling

- A09: When applications don’t record or alert on security-relevant events, defenders can’t detect or investigate attacks. Good logging underpins accountability (being able to prove who did what, when, and from where)
