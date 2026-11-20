# Recon checklist

Use only against assets listed in the scope card. Tick each item and note the date.

## 1. Asset inventory
- [ ] Every in-scope domain, app, API or client listed in the policy
- [ ] Wildcards expanded only if the policy includes them
- [ ] Mobile and desktop clients identified with exact version
- [ ] Third-party integrations identified (they are usually out of scope; record them anyway)

## 2. Passive observation
- [ ] Public documentation and changelogs for the product
- [ ] Traffic captured from your own account through the proxy
- [ ] Endpoints and hosts that appear in your own traffic (not guessed)

## 3. Technology fingerprint
- [ ] Frameworks and server software (from headers and responses)
- [ ] Client framework: native, Electron/CEF/webview, or web
- [ ] Authentication model: session, token, OAuth, SSO
- [ ] Update mechanism: signed or not, HTTP or HTTPS, redirects
- [ ] Privileged components: services, setuid binaries, URI handlers

## 4. Surface selection
- [ ] Shortlist of surfaces (see `docs/surfaces.md`)
- [ ] Each surface has a note of why it is in scope
- [ ] Nothing selected that the policy excludes

## 5. Stop conditions
- [ ] Personal data of another user appears: stop, record the exposure, report it
- [ ] Behaviour suggests harm to live users: stop, contact the program
- [ ] Policy is unclear: stop, ask

Date: <YYYY-MM-DD> · Program: <name> · Operator: <handle>
