# Ethics and scope

## The principle
Vulnerability research is acceptable when the owner has authorized it, the activity stays inside the authorization, and no one is harmed in the process. A program's policy is the authorization. Read it as the boundary, not as a suggestion.

## Reading a policy
- **Scope is a list, not a mood.** If an asset, domain or client version is not named, it is not in scope.
- **Read "out of scope" last and carefully.** Exclusions often sit at the bottom and override the scope above them.
- **Note what the policy says about automation, rate limits and accounts.** These rules change what is allowed even against in-scope assets.
- **Note what is not eligible for reward.** Some findings are valid security issues but do not pay; decide before investing time whether it is worth reporting.
- **Look for a contact channel.** Asking before testing is always allowed.

## Hard limits
- Do not access, modify or export another user's data. If you stumble on it, stop and report the exposure without keeping a copy.
- Do not degrade service: no denial of service, no stress testing, no brute force unless the policy explicitly allows it.
- Do not social-engineer staff or users, and do not attempt physical access.
- Do not persist access beyond the proof of concept. Once a finding is proven, stop.
- Do not publish details of unfixed issues.

## Proof, not damage
Prove the impact with the smallest safe demonstration. For code execution, use a harmless command output. For account access, use your own second account. Never leave a working payload that could hurt a third party.

## Scope creep checklist
Before each request, ask:
1. Is this asset named in the scope card?
2. Am I using only accounts and data that are mine?
3. Could this request slow, break or expose something for another user?
4. If the answer to any of these is unclear, I stop and ask.

## When things go wrong
If a test accidentally affects a live system or exposes personal data, stop immediately, write down exactly what happened and when, and report it through the program's channel. Honesty in that report protects you and the program.

## Disclaimer
These notes are general guidance, not legal advice. Laws differ by country, and program policies can be stricter than general practice.
