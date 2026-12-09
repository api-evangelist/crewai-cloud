# CrewAI Cloud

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

CrewAI Cloud (CrewAI AMP) is the managed Agent Management Platform for deploying, monitoring, scaling, and governing CrewAI multi-agent workflows in production. AMP exposes a per-crew REST API for kickoff, status, inputs, and human-in-the-loop resume operations, plus webhook streaming for task, step, and crew events. The platform ships in two deployment modes — AMP Cloud (managed, multi-tenant at app.crewai.com) and AMP Factory (self-hosted on AWS, Azure, or GCP) — and layers RBAC, SSO, secrets manager federation (AWS/Azure/GCP), agent and tool repositories, a marketplace, A2A communication, automations and triggers, traces with PII redaction, and observability exports on top of the open-source CrewAI framework.

**Areas:** AI Agents · AI Agent Platform · Agent Orchestration · Multi-Agent Systems · Agent Management Platform · Managed Agents · Automation · Observability · Human-in-the-loop · A2A

## CrewAI Cloud on APIs.io

Everything profiled for CrewAI Cloud is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/crewai-cloud/](https://apis.io/providers/crewai-cloud/)** — or go straight to one of the APIs or properties below.

### APIs (7)

- [CrewAI AMP Webhook Streaming](https://apis.io/apis/crewai-cloud/crewai-amp-webhook-streaming/) — Outbound event streaming for AMP crew executions. When you kick off a crew you can supply three callback URLs — taskWebhookUrl (fired after each task…
- [CrewAI Enterprise MCP Server](https://apis.io/apis/crewai-cloud/crewai-enterprise-mcp-server/) — Model Context Protocol server published by CrewAI Inc. that exposes AMP crew deployment operations and status tracking to MCP-compatible agents and IDEs.…
- [CrewAI Cloud Blog Posts API](https://apis.io/apis/crewai-cloud/crewai-cloud-blog-posts-api/) — The Blog Posts API from CrewAI Cloud — 1 operation(s) for blog posts.
- [CrewAI Cloud Case Studies API](https://apis.io/apis/crewai-cloud/crewai-cloud-case-studies-api/) — The Case Studies API from CrewAI Cloud — 1 operation(s) for case studies.
- [CrewAI Cloud Events API](https://apis.io/apis/crewai-cloud/crewai-cloud-events-api/) — The Events API from CrewAI Cloud — 1 operation(s) for events.
- [CrewAI Cloud Health API](https://apis.io/apis/crewai-cloud/crewai-cloud-health-api/) — The Health API from CrewAI Cloud — 1 operation(s) for health.
- [CrewAI Cloud Webinars API](https://apis.io/apis/crewai-cloud/crewai-cloud-webinars-api/) — The Webinars API from CrewAI Cloud — 1 operation(s) for webinars.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Arazzo workflows (5)

Multi-step workflows that chain operations into a business task.

- [CrewAI AMP Discover Inputs and Kick Off](https://apis.io/arazzos/crewai-cloud/crewai-cloud-discover-inputs-and-kickoff-workflow/)
- [CrewAI AMP Full Run With Result](https://apis.io/arazzos/crewai-cloud/crewai-cloud-full-run-with-result-workflow/)
- [CrewAI AMP Kick Off and Poll Until Complete](https://apis.io/arazzos/crewai-cloud/crewai-cloud-kickoff-and-poll-until-complete-workflow/)
- [CrewAI AMP Kick Off With Human-in-the-Loop Review](https://apis.io/arazzos/crewai-cloud/crewai-cloud-kickoff-with-hitl-review-workflow/)
- [CrewAI AMP Resume a Paused Execution](https://apis.io/arazzos/crewai-cloud/crewai-cloud-resume-paused-execution-workflow/)

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [CrewAI AMP Webhook Streaming](https://apis.io/asyncapis/crewai-cloud/crewai-amp-webhooks-asyncapi/)

#### Event channels (3)

Individual events and webhooks the provider emits.

- [{crewWebhookUrl}](https://apis.io/channels/crewai-cloud/crewwebhookurl/)
- [{stepWebhookUrl}](https://apis.io/channels/crewai-cloud/stepwebhookurl/)
- [{taskWebhookUrl}](https://apis.io/channels/crewai-cloud/taskwebhookurl/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [crewai-cloud](https://apis.io/servers/crewai-cloud/crewai-cloud/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [CrewAI Cloud Agentic Access](https://apis.io/agentic-access/crewai-cloud/crewai-cloud-agentic-access/)

#### JSON Schema (3)

The data models the API reads and writes.

- [CrewAI AMP Kickoff](https://apis.io/schemas/crewai-cloud/crewai-cloud-kickoff/)
- [CrewAI AMP Resume Request](https://apis.io/schemas/crewai-cloud/crewai-cloud-resume/)
- [CrewAI AMP Kickoff Status](https://apis.io/schemas/crewai-cloud/crewai-cloud-status/)

#### JSON Structure (1)

Data models expressed in JSON Structure.

- [CrewAI Cloud Kickoff Structure](https://apis.io/json-structure/crewai-cloud/crewai-cloud-kickoff-structure/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Crewai Cloud Context](https://apis.io/jsonld/crewai-cloud/crewai-cloud-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [CrewAI Cloud Vocabulary](https://apis.io/vocabularies/crewai-cloud/crewai-cloud-vocabulary/)

#### Examples (3)

Example requests and responses.

- [CrewAI Cloud Kickoff Example](https://apis.io/examples/crewai-cloud/crewai-cloud-kickoff-example/)
- [CrewAI Cloud Resume Example](https://apis.io/examples/crewai-cloud/crewai-cloud-resume-example/)
- [CrewAI Cloud Status Example](https://apis.io/examples/crewai-cloud/crewai-cloud-status-example/)

#### Collections (6)

Postman and Open Collection request collections.

- [CrewAI AMP REST API](https://apis.io/collections/crewai-cloud/open-crewai-amp-rest-api/)
- [CrewAI AMP REST Inputs API](https://apis.io/collections/crewai-cloud/open-crewai-cloud-inputs-api/)
- [CrewAI AMP REST Inputs Kickoff API](https://apis.io/collections/crewai-cloud/open-crewai-cloud-kickoff-api/)
- [CrewAI AMP REST Inputs Resume API](https://apis.io/collections/crewai-cloud/open-crewai-cloud-resume-api/)
- [CrewAI AMP REST Inputs Status API](https://apis.io/collections/crewai-cloud/open-crewai-cloud-status-api/)
- [CrewAI AMP REST API](https://apis.io/collections/crewai-cloud/postman-crewai-amp-rest-api/)

#### Overlays (5)

OpenAPI overlays, including conversational phrasing for each operation.

- [CrewAI Cloud Blog Posts Api Phrasing Overlay](https://apis.io/overlays/crewai-cloud/crewai-cloud-blog-posts-api-phrasing-overlay/)
- [CrewAI Cloud Case Studies Api Phrasing Overlay](https://apis.io/overlays/crewai-cloud/crewai-cloud-case-studies-api-phrasing-overlay/)
- [CrewAI Cloud Events Api Phrasing Overlay](https://apis.io/overlays/crewai-cloud/crewai-cloud-events-api-phrasing-overlay/)
- [CrewAI Cloud Health Api Phrasing Overlay](https://apis.io/overlays/crewai-cloud/crewai-cloud-health-api-phrasing-overlay/)
- [CrewAI Cloud Webinars Api Phrasing Overlay](https://apis.io/overlays/crewai-cloud/crewai-cloud-webinars-api-phrasing-overlay/)

#### Governance rules (4)

Spectral rulesets for the provider's contracts.

- [CrewAI Cloud — crewai amp rest api rules](https://apis.io/rules/crewai-cloud/crewai-amp-rest-api-rules/)
- [CrewAI Cloud — asyncapi rules](https://apis.io/rules/crewai-cloud/crewai-cloud-asyncapi-spectral-rules/)
- [CrewAI Cloud — jsonschema rules](https://apis.io/rules/crewai-cloud/crewai-cloud-jsonschema-spectral-rules/)
- [CrewAI Cloud API Rules](https://apis.io/rules/crewai-cloud/crewai-cloud-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [CrewAI Cloud Authentication](https://apis.io/security/crewai-cloud/crewai-cloud-authentication/)
- [CrewAI Cloud Domain Security](https://apis.io/security/crewai-cloud/crewai-cloud-domain-security/)
- [CrewAI Cloud Vulnerability Disclosure](https://apis.io/security/crewai-cloud/crewai-cloud-vulnerability-disclosure/)

#### OAuth scopes (1)

The permissions the API asks for.

- [CrewAI Cloud Scopes](https://apis.io/scopes/crewai-cloud/crewai-cloud-scopes/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [CrewAI Cloud Plans Pricing](https://apis.io/plans/crewai-cloud/crewai-cloud-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [CrewAI Cloud Rate Limits](https://apis.io/rate-limits/crewai-cloud/crewai-cloud-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [CrewAI Cloud Finops](https://apis.io/finops/crewai-cloud/crewai-cloud-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.crewai.com)
- [Documentation](https://docs.crewai.com/en/enterprise/introduction)
- [Getting started](https://docs.crewai.com/en/enterprise/guides/deploy-to-amp)
- [API reference](https://docs.crewai.com/en/api-reference/introduction)
- [Pricing](https://www.crewai.com/pricing)
- [Sign up](https://login.crewai.com/sign-up?redirect_uri=https%3A%2F%2Fapp.crewai.com%2Fauth%2Fworkos%2Fcallback&authorization_session_id=01M99Z6MFVD83CSA235FWSC575)
- [Changelog](https://docs.crewai.com/en/release-notes)
- [Blog](https://blog.crewai.com)
- [Security](https://github.com/crewAIInc/crewAI/blob/main/.github/security.md)
- [Terms of service](https://crewai.com/terms-of-use)
- [Privacy policy](https://crewai.com/privacy-policy)
- [GitHub](https://github.com/crewAIInc)
- [Status](https://status.crewai.com)

## API Evangelist rating

**Kin Score 45.1** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 66.7 |
| Contract quality | 62.7 |
| Contract governance | 13.6 |
| Operational transparency | 33.3 |
| Developer ergonomics | 42.4 |
| Access clarity | 36.2 |

**Agent readiness 46.9** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | na |
| MCP Server | verified |
| Auth Clarity | served (partial credit) |
| Idempotency | na |
| Error Semantics | — |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | verified |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | signal |
| Agent Card | — |
| Dry Run Mode | na |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | paginated |
| Operation Distinctiveness | na |
| MCP Tool Quality | quarter (partial credit) |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 22.5** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/crewai-cloud/](https://apis.io/providers/crewai-cloud/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for CrewAI Cloud: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/crewai-cloud/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
