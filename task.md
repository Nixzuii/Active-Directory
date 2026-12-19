# Scenario sheet: web lab

| Field | Value |
|---|---|
| Lab ID | `web-beet-debug-page-exposure` |
| Company / app name | Beet NEET Institute / Beet Learn |
| Industry | NEET medical entrance exam coaching institute (online and classroom-linked courses) |
| Engagement type | Web application penetration test (post-migration security configuration review) |
| Your role | External security analyst, hired to verify the new platform was configured securely before go-live |
| Scenario | Beet NEET Institute has just moved Beet Learn from its old hosting to a new platform built by an outside development team. Management has no security staff of its own and cannot tell whether the developers applied the security settings a live student platform needs, or only made the site work. With a new admission batch about to enrol, leadership has hired you to check the deployment before students and parents rely on it. You have a scoped web assessment: find out whether the live platform is configured securely, and whether it reveals anything about its inner workings to an outsider. |
| Scope, in | `http://localhost:3000` and everything it serves |
| Scope, out | Anything else: other hosts or services, real Beet infrastructure, real student/parent/staff data, other users' accounts, brute force, denial-of-service |
| Objective | Find the development leftover that the live platform exposes and recover the internal audit reference token shown inside it |
| Target vulnerability class | Security Misconfiguration: debug mode enabled in production, causing information disclosure (OWASP Top 10:2025 A02; CWE-489, CWE-209 / CWE-200) |
| Credentials given to student | None required (self-registration is available at `/register`; a demo student account `student@beetlearn.local` / `BeetStudent@2026` is also seeded for exploring the LMS) |
| Guidance level | `brief_hints` |
| Hints | 1) A new platform built in a hurry often keeps diagnostic endpoints or settings meant for development. Check common operational API paths such as `/api/health`. 2) Look at what query parameters or headers an operational health endpoint might accept when debug mode is left on (e.g., `?debug=true`). 3) The answer is in what the platform reveals about itself. You do not need a login to find it. |
| Flag location | Only the `/api/health?debug=true` endpoint (also triggered via `?verbose=true` or `X-Debug: true`) exposes the debug output when debug mode is left on. No other page or route exposes it. The response includes internal runtime/configuration details and the synthetic `internalAuditReferenceToken` (`BEET_FLAG_PLACEHOLDER`). |
| Out of scope for this iteration | SQL injection, XSS, access control flaws, weak passwords, file upload abuse, server/network attacks, pivoting into other systems, running code through any interactive debug console |
