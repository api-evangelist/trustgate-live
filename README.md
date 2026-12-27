# Trustgate

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Trustgate offers a fraud‑prevention API that evaluates IP addresses, email addresses, phone numbers, domains and browser devices for risk. It detects proxies, VPNs, Tor nodes, datacenter IPs, disposable emails, invalid phone numbers, malicious domains and automated bots, returning a 0‑100 fraud score with detailed evidence and a risk tier. Plans include a free tier with limited credits and paid options that provide up to hundreds of thousands of checks per month. The service is API‑first, providing REST endpoints and SDKs for several programming languages, and includes bulk job processing, custom rule lists, and feedback‑driven tuning.

**Areas:** Fraud Prevention · Scoring · Security · Fraud Detection · API · Email Verification · Phone Validation · IP Reputation · Lead Validation · Device Intelligence

## Trustgate on APIs.io

Everything profiled for Trustgate is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/trustgate-live/](https://apis.io/providers/trustgate-live/)** — or go straight to one of the APIs or properties below.

### APIs (10)

- [Trustgate Bulk jobs API](https://apis.io/apis/trustgate-live/trustgate-live-bulk-jobs-api/) — Async bulk checking of lists and files.
- [Trustgate Checks API](https://apis.io/apis/trustgate-live/trustgate-live-checks-api/) — IP / proxy, email, phone and domain scoring, plus the single-item check with full details.
- [Trustgate Devices API](https://apis.io/apis/trustgate-live/trustgate-live-devices-api/) — Browser device intelligence: verify a collected token, read devices.
- [Trustgate Feedback API](https://apis.io/apis/trustgate-live/trustgate-live-feedback-api/) — Your fraud / legit labels on past checks.
- [Trustgate Links API](https://apis.io/apis/trustgate-live/trustgate-live-links-api/) — The org-scoped graph of records that showed up together.
- [Trustgate Rules and lists API](https://apis.io/apis/trustgate-live/trustgate-live-rules-and-lists-api/) — Custom scoring rules, allow / block lists and per-key risk-tier thresholds.
- [Trustgate Tuning API](https://apis.io/apis/trustgate-live/trustgate-live-tuning-api/) — Per-org learning from your own feedback.
- [Trustgate Watchlist API](https://apis.io/apis/trustgate-live/trustgate-live-watchlist-api/) — Scheduled re-checks of hot records with change alerts.
- [Trustgate Organisation API](https://apis.io/apis/trustgate-live/trustgate-live-organisation-api/) — Team settings: the organisation, members, invitations and API keys.
- [Trustgate Webhooks API](https://apis.io/apis/trustgate-live/trustgate-live-webhooks-api/) — Signed outbound event deliveries (Pro / Business): endpoints, secrets, test sends and the delivery log.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Trustgate Agentic Access](https://apis.io/agentic-access/trustgate-live/trustgate-live-agentic-access/)

#### JSON Schema (25)

The data models the API reads and writes.

- [DeviceVerifyResponse](https://apis.io/schemas/trustgate-live/trustgate-live-device-verify-response/)
- [DomainCheck](https://apis.io/schemas/trustgate-live/trustgate-live-domain-check/)
- [EmailCheck](https://apis.io/schemas/trustgate-live/trustgate-live-email-check/)
- [FeedbackCreated](https://apis.io/schemas/trustgate-live/trustgate-live-feedback-created/)
- [FeedbackList](https://apis.io/schemas/trustgate-live/trustgate-live-feedback-list/)
- [FeedbackRequest](https://apis.io/schemas/trustgate-live/trustgate-live-feedback-request/)
- [IpCheck](https://apis.io/schemas/trustgate-live/trustgate-live-ip-check/)
- [JobCreateRequest](https://apis.io/schemas/trustgate-live/trustgate-live-job-create-request/)
- [JobResponse](https://apis.io/schemas/trustgate-live/trustgate-live-job-response/)
- [JobResultsResponse](https://apis.io/schemas/trustgate-live/trustgate-live-job-results-response/)
- [JobsListResponse](https://apis.io/schemas/trustgate-live/trustgate-live-jobs-list-response/)
- [LinksResponse](https://apis.io/schemas/trustgate-live/trustgate-live-links-response/)
- [ListCreateResponse](https://apis.io/schemas/trustgate-live/trustgate-live-list-create-response/)
- [ListDetailResponse](https://apis.io/schemas/trustgate-live/trustgate-live-list-detail-response/)
- [ListsResponse](https://apis.io/schemas/trustgate-live/trustgate-live-lists-response/)
- [PhoneCheck](https://apis.io/schemas/trustgate-live/trustgate-live-phone-check/)
- [RuleCreateRequest](https://apis.io/schemas/trustgate-live/trustgate-live-rule-create-request/)
- [RuleListResponse](https://apis.io/schemas/trustgate-live/trustgate-live-rule-list-response/)
- [RuleResponse](https://apis.io/schemas/trustgate-live/trustgate-live-rule-response/)
- [Success](https://apis.io/schemas/trustgate-live/trustgate-live-success/)
- [TuningPatchRequest](https://apis.io/schemas/trustgate-live/trustgate-live-tuning-patch-request/)
- [TuningPatchedResponse](https://apis.io/schemas/trustgate-live/trustgate-live-tuning-patched-response/)
- [TuningState](https://apis.io/schemas/trustgate-live/trustgate-live-tuning-state/)
- [UrlCheck](https://apis.io/schemas/trustgate-live/trustgate-live-url-check/)
- [WatchDetailResponse](https://apis.io/schemas/trustgate-live/trustgate-live-watch-detail-response/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Trustgate Live Context](https://apis.io/jsonld/trustgate-live/trustgate-live-context/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Trustgate API Rules](https://apis.io/rules/trustgate-live/trustgate-live-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Trustgate Authentication](https://apis.io/security/trustgate-live/trustgate-live-authentication/)
- [Trustgate Domain Security](https://apis.io/security/trustgate-live/trustgate-live-domain-security/)
- [Trustgate Vulnerability Disclosure](https://apis.io/security/trustgate-live/trustgate-live-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Trustgate Plans Pricing](https://apis.io/plans/trustgate-live/trustgate-live-plans-pricing/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://trustgate.live)
- [Documentation](https://trustgate.live/docs)
- [Getting started](https://trustgate.live/proxy-vpn-detection-api)
- [Pricing](https://trustgate.live/pricing)
- [Sign up](https://trustgate.live/app/register)
- [Support](https://trustgate.live/help)
- [Changelog](https://trustgate.live/changelog)
- [Security](https://trustgate.live/security)
- [Terms of service](https://trustgate.live/terms)
- [Privacy policy](https://trustgate.live/privacy)

## API Evangelist rating

**Kin Score 56.2** — strong · rubric 0.30.0 · scored 2026-12-27

| Facet | Score |
|---|---|
| Discoverability | 83.9 |
| Contract quality | 75.0 |
| Contract governance | 22.0 |
| Operational transparency | 23.8 |
| Developer ergonomics | 47.0 |
| Access clarity | 61.7 |

**Agent readiness 33.8** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | verified |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | verified |
| Error Semantics | verified |
| OpenAPI Examples | — |
| Rate Limit Signal | — |
| Event Surface Described | — |
| Agent Skills | derived (partial credit) |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | partial |
| Operation Distinctiveness | — |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 30.4** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/trustgate-live/](https://apis.io/providers/trustgate-live/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Trustgate: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/trustgate-live/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
