# Surfaces

A generic map of where vulnerabilities tend to appear in client software and web services. Use it to shortlist what to examine, always within the scope card. Each item is a question to ask, not a finding.

| Surface | Why it is worth examining | Typical question |
|---|---|---|
| Update pipeline | Compromise here can reach many users | Are updates signed and fetched over HTTPS with no downgrade path? |
| Privileged helper | Local privilege escalation | Does a helper trust input from a less-privileged process? |
| URI scheme handlers | Argument injection into a binary | Are parameters validated before they reach a process? |
| Embedded web views | Bridges between web content and native code | Can untrusted content call native functions? |
| Authentication and sessions | Token leakage, weak refresh, CSRF with impact | Are tokens logged, rotated, and bound to the client? |
| Object references in profiles and APIs | Access to other users' objects | Does each request check ownership, not just authentication? |
| Commerce and entitlements | Price or entitlement tampering | Is the price or entitlement decided on the server? |

## Out of this repo's scope
Specific programs, their assets, and any finding made against them. Those live in private, local notes.
