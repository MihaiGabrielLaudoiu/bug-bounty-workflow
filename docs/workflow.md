# Workflow

The method, phase by phase. Templates are in [`templates/`](../templates/).

## Phase 0 — Scope card
Read the entire policy. Write the scope card from it, date it, and sign it. If something is unclear, do not touch it; ask the program through its official channel.

## Phase 1 — Setup
- Use your own test account(s), isolated from any real account you use day to day.
- Start an intercepting proxy before the first request, and keep the captures.
- Use a container or VM for the client when possible, with a snapshot before each test.
- Keep a session log: what you did, when, and against which asset.

## Phase 2 — Fingerprint
Identify the technology before looking for bugs: frameworks, client runtime, authentication, update mechanism, privileged components, and URI handlers. Work only with endpoints that appear in your own traffic, not with guesses.

## Phase 3 — Hypothesis
One hypothesis, written down, with a falsifiable prediction. Record it as a finding with status `idea`.

## Phase 4 — Minimal PoC
- Reproducible from a clean state, with numbered steps.
- Video if the bug is in a UI; exact requests if it is in the network layer.
- If it works only sometimes, it is not yet a bug.

## Phase 5 — Impact
Answer: what does a real attacker gain (accounts, money, data, execution)? If the honest answer is "it is annoying", it is low or nothing.

## Phase 6 — Report
Use `templates/report.md`. Re-read it against the scope card's "Out of scope" section before sending.

## After
Record discarded paths and lessons. A dead end written down saves the next session.
