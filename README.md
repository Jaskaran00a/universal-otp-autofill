# Universal OTP AutoFill

**One-click verification code autofill for desktop browsers, independent of your email provider.**

> Project status: **Concept and architecture design.** This repository documents the proposed solution. It is not yet an installable extension, has no published release, and has not undergone a security audit.

## The problem

Desktop users often interrupt their sign-in flow to open an email inbox, locate a one-time password (OTP), copy it, and return to the original website. Some tightly integrated device ecosystems offer convenient verification-code suggestions, but the experience is not consistent across browsers, operating systems, and email providers.

Universal OTP AutoFill aims to make this workflow accessible to anyone using a supported desktop browser and an authorized email account, without requiring a connected smartphone.

## The proposed experience

1. A user visits a legitimate website and requests an email verification code.
2. The extension identifies the verification form on an enabled website.
3. A connected email provider returns a recent verification message through an authorized integration.
4. The extension checks whether the message matches the active sign-in request.
5. A browser notification presents the requesting domain and asks for explicit approval.
6. **Allow:** fill the verified form. **Deny:** discard the candidate. The user remains in control of submitting the form.

Example notification (illustrative, using a synthetic code):

```text
Universal OTP AutoFill
Verification code detected
Requesting website: example.com
Source: Connected email account

                 [ Allow ] [ Deny ]
```

There is no need to open an inbox tab during the intended workflow.

## Planned capabilities

- A unified provider interface, designed for multiple authorized email accounts.
- Context-aware OTP field detection, including common multi-field input layouts.
- User-controlled Allow/Deny notifications and a manual fallback for uncertain matches.
- Short-lived code handling, duplicate prevention, and request expiration.
- Browser-specific integration for Chrome first, with Edge and other Chromium browsers to follow.
- Accessible interactions, keyboard navigation, and internationalization.
- No mandatory phone pairing for supported email-based OTP flows.

## Proposed architecture

```mermaid
flowchart TD
    A[Enabled website: OTP form] --> B[Request context]
    C[Authorized email provider] --> D[Provider adapter]
    D --> E[Local candidate matching]
    B --> E
    E --> F{Verified domain and request?}
    F -->|No or uncertain| G[Reject candidate]
    F -->|Yes| H[User approval notification]
    H -->|Allow| I[Revalidate tab and fill field]
    H -->|Deny or expire| G
```

| Component | Proposed technology |
| --- | --- |
| Extension platform | Manifest V3, Chrome Extensions APIs |
| UI | TypeScript, React |
| Provider adapters | Authorized OAuth and provider APIs |
| Local processing | Contextual code detection and request matching |
| Browser workflow | Content scripts, service worker, notification API |
| Testing | Vitest, Playwright and synthetic email fixtures |

### Provider roadmap

| Source | Status |
| --- | --- |
| Gmail | Planned: official Gmail API and user authorization |
| Outlook / Microsoft 365 | Planned: Microsoft Graph delegated access |
| Yahoo Mail, iCloud Mail, Zoho Mail | Exploratory: subject to supported authorization and integration limits |
| Other mail services | Exploratory: standards-based integration where feasible |
| SMS and messaging apps | Future research only; may require separate authorized integrations |

No provider access is currently implemented. Official APIs, permission requirements, and distribution policies will be evaluated before enabling real accounts.

## Privacy and security design goals

Verification codes are sensitive authentication material. The proposed design is deliberately local-first and consent-driven:

- Never transmit OTPs or email contents to a project-operated server, analytics service, or AI model.
- Avoid retaining OTPs, message bodies, or credentials in logs or persistent storage.
- Request only necessary permissions and give users control over connected accounts and enabled websites.
- Never trust a sender display name alone. Reject unverified sender/domain mappings and suspicious or ambiguous requests.
- Bind approvals to a short-lived request, the original tab, and the exact trusted origin; revalidate before filling.
- Do not reveal codes to page scripts before approval, use a global clipboard by default, or automatically submit forms.
- Treat denial, expiry, navigation, and disconnect as cancellation events.
- Test phishing, spoofing, cross-tab races, replay, and permission failures with synthetic data before real deployment.

These are intended requirements, not a claim that the project is currently secure. Production use will require implementation, review, and provider approval where applicable.

## Development roadmap

- [ ] **Milestone 1 — Prototype:** demonstrate OTP field detection and Allow/Deny interactions using mock data.
- [ ] **Milestone 2 — First provider:** implement authorized Gmail integration and local candidate matching.
- [ ] **Milestone 3 — Multi-provider:** add Microsoft Graph and support multiple connected accounts.
- [ ] **Milestone 4 — Security:** threat model, adversarial testing, permission review, and accessibility testing.
- [ ] **Milestone 5 — Beta:** publish a tested build, document limitations, and collect feedback.
- [ ] **Milestone 6 — Open-source growth:** evaluate additional providers and browsers, translations, and contributor documentation.

## Intended impact

This project aims to reduce repetitive sign-in friction for desktop users, improve accessibility for users who find frequent window switching difficult, and make verification-code autofill less dependent on a particular device ecosystem.

The project is independently initiated and currently has no measured adoption, downloads, dependent repositories, or external contributor base. Future milestones will track real usage and community feedback rather than speculative reach.

## Contributing

Design feedback, accessibility suggestions, provider integration research, and security-focused discussion are welcome through GitHub Issues. Please use synthetic examples only; never post real OTPs, email content, access tokens, or credentials. A formal open-source license and contribution guide will be selected before code publication.

## About the project

Initiated by Jaskaran Singh, a Computer Science graduate and software developer interested in browser integrations, automation, secure authentication, and privacy-focused tools.

The long-term goal is to develop a useful, maintainable, community-driven solution, beginning with a small and testable prototype.
