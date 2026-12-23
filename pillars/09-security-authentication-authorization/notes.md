# 09 — Security, Authentication and Authorization

**Status: Planned.** This is a learning outline, not a completed chapter or verified implementation.

## Learning objective

Protect browser and tenant boundaries; distinguish UX authorization hints from server enforcement.

## Coverage checklist

- [ ] Authentication vs authorization; sessions, OAuth/OIDC with PKCE, safe token/cookie handling and expiry
- [ ] Tenant-specific RBAC/ABAC, least privilege, permissions, entitlements, role changes and cache invalidation
- [ ] XSS, CSRF, CORS, CSP, Trusted Types, SRI, input/output handling and privacy-preserving storage/logging
- [ ] Embedded application boundaries: sandboxed iframes, postMessage origin/source checks, browser permission controls, SSRF risk at server/BFF boundary
- [ ] Protect route access and API calls; logout/account switching, sensitive data minimization, abuse/rate-limit considerations

## TaskSpace application

Design workspace membership, role permissions and account-switch handling. UI prevents confusing actions but backend independently rejects unauthorized operations.

## Manual lab and evidence

Write permission matrix tests for owner/member/viewer, negative cross-tenant access, expired session and cache reset. Review untrusted rich text and embedded message handling.

- [ ] Implement the core mechanism independently.
- [ ] Record a diagram, design decision and alternatives.
- [ ] Test success, failure and recovery; link real code or measurement.
- [ ] Answer the interview question without notes.

## Interview prompt

Why does hiding a button not enforce authorization? Compare XSS, CSRF and CORS at a high level.

## Notes to complete after study

- Problem and requirements:
- Proposed design and data flow:
- TypeScript / React example:
- Why this design; alternative and drawback:
- Failure and security handling:
- Actual test results / commit links:

[Handbook](../../README.md) · [Progress](../../PROGRESS.md)

[Next: Reliability, Real-Time and Offline Systems](../10-reliability-realtime-offline/README.md)
