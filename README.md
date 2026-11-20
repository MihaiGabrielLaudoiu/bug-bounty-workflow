# Bug Bounty Workflow — Ethical, Scope-First Methodology (Templates)

[English](README.md) | [Español](README.es.md)

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
[![Ethics](https://img.shields.io/badge/Scope-first-success.svg)](docs/ethics-and-scope.md)
[![Templates](https://img.shields.io/badge/Templates-Markdown-083fa1.svg)](templates/)

**Methodology and templates only.** This repository is a generic, reusable workflow for responsible vulnerability research in *authorized* bug bounty programs: how to read a scope, how to keep one target at a time, how to record a hypothesis and a reproducible proof of concept, and how to write a report that triagers can act on. It contains **no program names, no domains, no findings, no PoCs and no client or customer data**. Those stay local and are excluded by [`.gitignore`](.gitignore).

---

## Why

Most bounty mistakes are process mistakes, not technical ones:

- testing assets that are out of scope "just to check";
- juggling five programs and losing track of which rules apply where;
- finding a bug with no evidence trail, so it cannot be reported or disputed;
- writing a report that describes a mechanism instead of an impact;
- crossing from research into harm: data access beyond your own accounts, denial of service, social engineering.

This workflow exists to prevent those. The rule set is deliberately short and non-negotiable.

---

## Core rules

1. **Only assets listed in the scope.** Curiosity does not extend scope.
2. **Only your own accounts.** Never access, modify or export another user's data.
3. **No denial of service, spam, social engineering or physical access.**
4. **One finding, one file, one reproducible PoC.** No reproduction, no report.
5. **If in doubt, don't test; ask the program** through its official channel.
6. **Stop when you hit personal data** that is not yours, and report the exposure without retaining it.

---

## Workflow

```mermaid
flowchart TD
    A[Pick ONE program] --> B[Scope card<br/>read fully, date it, sign it]
    B -->|scope unclear| Q[Ask the program<br/>via official channel]
    B -->|clear| C[Setup: own test accounts<br/>proxy recording from minute zero]
    C --> D[Recon checklist<br/>assets, tech fingerprint, surfaces]
    D --> E[One written hypothesis<br/>falsifiable prediction]
    E -->|prediction fails| X[Record as discarded<br/>with reason]
    E -->|prediction holds| F[Minimal reproducible PoC]
    F --> G[Impact: who is harmed, how much]
    G -->|impact is low or none| X
    G -->|real impact| H[Report from template<br/>re-read against Out-of-scope]
    H --> I[Submit and track<br/>triage, duplicate, resolved]
    X --> J[Session log and lessons]
    I --> J
```

Each step has a template in [`templates/`](templates/) and a longer note in [`docs/`](docs/).

---

## Repository layout

```
templates/
  scope-card.md          # one per program, filled BEFORE any testing
  recon-checklist.md     # asset discovery and tech fingerprint
  finding.md             # one per hypothesis; status: idea → testing → reported → triage
  report.md              # the submission itself
  session-log.md         # timeline of one test session
docs/
  workflow.md            # the method, phase by phase
  ethics-and-scope.md    # the rules and how to read a policy
  surfaces.md            # where bugs tend to appear, generically
```

Local-only directories (not in this repo): `scope-card/` filled copies, `findings/`, `evidence/`, `programs.md`.

---

## Design choices

- **Scope card first.** The card is written from the program's policy page, dated, and re-read before every session. Anything not explicitly in scope is out of scope.
- **Proxy before the first request.** Recording from minute zero means every claim can be backed by a captured exchange. A bug you cannot demonstrate with evidence is not yet a finding.
- **Hypotheses are falsifiable.** Each hypothesis states a prediction ("if I send X to Y, I expect Z; if Z doesn't happen, the idea dies"). Discarded ideas are recorded too, so the same dead end is not repeated.
- **Impact before severity.** Severity is a consequence of impact. The report template asks "what does a real attacker gain?" before any CVSS field.
- **Determinism.** A PoC that works "sometimes" is not a PoC. Steps are numbered and reproducible from a clean state.
- **Local data stays local.** Templates are public; filled copies are not.

---

## Tooling (generic)

| Need | Typical tool |
|---|---|
| Intercepting proxy | mitmproxy (`mitmweb`) or Burp Suite Community |
| Isolated test client | Container or VM with snapshots |
| Session evidence | HAR export, screenshots, short screen recordings |
| Notes and findings | Plain Markdown in a private directory |

Install commands depend on your distribution; the templates do not assume one.

---

## Scope of this repo

- Included: methodology, checklists, templates, ethics and scope notes.
- Not included: program names or policies, target lists, findings, PoCs, traffic captures, screenshots of any real account, and anything that identifies a third party.

---

## Third-party software

Tools referenced (mitmproxy, Burp Suite, and others) belong to their authors and keep their own licenses. This repository does not include their code.

## Disclaimer

For authorized security testing only. Use these templates only on programs whose policy permits your activity, and only against assets in their scope. The author takes no responsibility for misuse. This is not legal advice; read each program's policy.

## License

Documentation and templates: [AGPL-3.0](LICENSE).
