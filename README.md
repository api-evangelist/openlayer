# Openlayer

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

Openlayer is an AI evaluation, testing, and observability platform for machine learning and LLM applications. Its REST API lets teams create projects, commit model versions and datasets, run tests, stream production inference data into monitoring pipelines, and retrieve test results - with official SDKs generated from a Stainless OpenAPI definition.

**Areas:** Artificial Intelligence · Evaluation · Testing · Observability · LLM · MLOps

## Openlayer on APIs.io

Everything profiled for Openlayer is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/openlayer/](https://apis.io/providers/openlayer/)** — or go straight to one of the APIs or properties below.

### APIs (6)

- [Openlayer Commits API](https://apis.io/apis/openlayer/openlayer-commits-api/) — Project versions (commits) and their test results.
- [Openlayer Data Stream API](https://apis.io/apis/openlayer/openlayer-data-stream-api/) — Publish production inference data to a pipeline.
- [Openlayer Inference Pipelines API](https://apis.io/apis/openlayer/openlayer-inference-pipelines-api/) — Production monitoring pipelines and their rows, sessions, and users.
- [Openlayer Projects API](https://apis.io/apis/openlayer/openlayer-projects-api/) — Create, list, and delete projects.
- [Openlayer Storage API](https://apis.io/apis/openlayer/openlayer-storage-api/) — Presigned URLs for uploading datasets and artifacts.
- [Openlayer Tests API](https://apis.io/apis/openlayer/openlayer-tests-api/) — Define, evaluate, and read project tests.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [openlayer](https://apis.io/servers/openlayer/openlayer/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Openlayer Agentic Access](https://apis.io/agentic-access/openlayer/openlayer-agentic-access/)

#### JSON Schema (19)

The data models the API reads and writes.

- [Commit](https://apis.io/schemas/openlayer/openlayer-commit/)
- [CommitList](https://apis.io/schemas/openlayer/openlayer-commit-list/)
- [CreateCommitRequest](https://apis.io/schemas/openlayer/openlayer-create-commit-request/)
- [CreateProjectRequest](https://apis.io/schemas/openlayer/openlayer-create-project-request/)
- [CreateTestRequest](https://apis.io/schemas/openlayer/openlayer-create-test-request/)
- [DataStreamRequest](https://apis.io/schemas/openlayer/openlayer-data-stream-request/)
- [DataStreamResponse](https://apis.io/schemas/openlayer/openlayer-data-stream-response/)
- [InferencePipeline](https://apis.io/schemas/openlayer/openlayer-inference-pipeline/)
- [PresignedUrl](https://apis.io/schemas/openlayer/openlayer-presigned-url/)
- [Project](https://apis.io/schemas/openlayer/openlayer-project/)
- [ProjectList](https://apis.io/schemas/openlayer/openlayer-project-list/)
- [Row](https://apis.io/schemas/openlayer/openlayer-row/)
- [Test](https://apis.io/schemas/openlayer/openlayer-test/)
- [TestList](https://apis.io/schemas/openlayer/openlayer-test-list/)
- [TestResult](https://apis.io/schemas/openlayer/openlayer-test-result/)
- [TestResultList](https://apis.io/schemas/openlayer/openlayer-test-result-list/)
- [UpdateInferencePipelineRequest](https://apis.io/schemas/openlayer/openlayer-update-inference-pipeline-request/)
- [UpdateRowRequest](https://apis.io/schemas/openlayer/openlayer-update-row-request/)
- [UpdateTestsRequest](https://apis.io/schemas/openlayer/openlayer-update-tests-request/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Openlayer Context](https://apis.io/jsonld/openlayer/openlayer-context/)

#### Collections (7)

Postman and Open Collection request collections.

- [Openlayer API](https://apis.io/collections/openlayer/open-openlayer/)
- [Openlayer Commits API](https://apis.io/collections/openlayer/open-openlayer-commits-api/)
- [Openlayer Commits Data Stream API](https://apis.io/collections/openlayer/open-openlayer-data-stream-api/)
- [Openlayer Commits Inference Pipelines API](https://apis.io/collections/openlayer/open-openlayer-inference-pipelines-api/)
- [Openlayer Commits Projects API](https://apis.io/collections/openlayer/open-openlayer-projects-api/)
- [Openlayer Commits Storage API](https://apis.io/collections/openlayer/open-openlayer-storage-api/)
- [Openlayer Commits Tests API](https://apis.io/collections/openlayer/open-openlayer-tests-api/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Openlayer API Rules](https://apis.io/rules/openlayer/openlayer-rules/)

#### Security (4)

Authentication, trust centre, and vulnerability disclosure.

- [Openlayer Authentication](https://apis.io/security/openlayer/openlayer-authentication/)
- [Openlayer Domain Security](https://apis.io/security/openlayer/openlayer-domain-security/)
- [Openlayer Trust Center](https://apis.io/security/openlayer/openlayer-trust-center/)
- [Openlayer Vulnerability Disclosure](https://apis.io/security/openlayer/openlayer-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Openlayer Plans Pricing](https://apis.io/plans/openlayer/openlayer-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Openlayer Rate Limits](https://apis.io/rate-limits/openlayer/openlayer-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Openlayer Finops](https://apis.io/finops/openlayer/openlayer-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.openlayer.com)
- [Documentation](https://www.openlayer.com/docs)
- [Getting started](https://www.openlayer.com/blog/claude-desktop-llm-gateway-setup)
- [API reference](https://docs.openlayer.com/introduction)
- [Pricing](https://www.openlayer.com/pricing)
- [Sign up](https://app.openlayer.com/signup)
- [Changelog](https://www.openlayer.com/changelog)
- [Blog](https://www.openlayer.com/blog)
- [Security](https://www.openlayer.com/security)
- [Compliance](https://www.openlayer.com/security)
- [Terms of service](https://www.openlayer.com/terms-of-service)
- [Privacy policy](https://www.openlayer.com/privacy-policy)
- [GitHub](https://github.com/openlayer-ai)

## API Evangelist rating

**Kin Score 32.4** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 75.0 |
| Contract quality | 55.0 |
| Contract governance | 13.6 |
| Operational transparency | 11.9 |
| Developer ergonomics | 32.1 |
| Access clarity | 14.9 |

**Agent readiness 47.3** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | verified |
| Auth Clarity | served (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | yes |
| Unattended Agent Grants | na |

**Regulatory alignment 10.0** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/openlayer/](https://apis.io/providers/openlayer/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Openlayer: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/openlayer/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
