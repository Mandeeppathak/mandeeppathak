# Public repository portfolio audit

This review covers the public repositories visible under [@Mandeeppathak](https://github.com/Mandeeppathak) on 18 December 2026. It is a read-only portfolio review: no project repositories, settings, visibility, names, or pin configuration were changed.

## Suggested six pins

| Order | Repository | Why it earns a slot | Before pinning |
|---|---|---|---|
| 1 | [fraud-engine](https://github.com/Mandeeppathak/fraud-engine) | Strongest backend systems example: Kafka event flow, Redis signals, persistent decisions and live analyst alerts. | Remove development credentials from Compose defaults; test and document failure/retry behavior. |
| 2 | [docmind13](https://github.com/Mandeeppathak/docmind13) | Java API combining PDF processing, authentication, relational persistence and an LLM-backed retrieval workflow. | Move or duplicate the README to the repository root, remove tracked IDE files, and document data handling and configuration. |
| 3 | [bills-and-renewals](https://github.com/Mandeeppathak/bills-and-renewals) | Distinctive local-first Android app with document scanning, reminders and a documented fixture-based test suite. | Publish source in a normal repository tree instead of a large ZIP; make the source/tests and build reproducible without a private signing key. |
| 4 | [Ghost-API](https://github.com/Mandeeppathak/Ghost-API) | A privacy-focused, working browser application with a clearly differentiated BYOK design. | Make the README accurately distinguish local settings from third-party AI requests; explain browser storage and key deletion. |
| 5 | [RefNet](https://github.com/Mandeeppathak/RefNet) | Full-stack matching/automation project with API, retrieval, scheduled jobs and frontend components. | Add a root README, clean tracked caches/vector-store data, and document privacy, secrets and deployment assumptions. |
| 6 | [promptcraft-game](https://github.com/Mandeeppathak/promptcraft-game) | Documented full-stack React/Express project demonstrating a broader product/UI skill set. | Add a real test suite and CI; review claims about completion, leaderboards and AI capabilities against the source. |

Keep the Theater Seat Booking repository off the pins until the tracked source replaces its placeholder files with a working implementation. KeepSure may become a stronger sixth pin once it has a root README and a reproducible source layout.

## Consolidation, archive and repository hygiene

- Compare `docmind` with `docmind13` and select one canonical project. The repositories have the same apparent project layout and commit timing; do not delete either until their histories and differences have been reviewed.
- Compare `responsiveproject` and `websiteProject`; both have template-style structures and similar file counts. Consolidate only if they are truly duplicates.
- Review the three Netflix-named repositories (`NetflixClone`, `NetflixCloneProject`, `NetlixCloneProject`) and keep one intentional project. Their names/descriptions should be corrected if retained.
- The four bank-app repositories form a visible phase sequence. Consider one maintained repository with the progression documented, or archive superseded phases after checking whether each has distinct learning value.
- Empty or near-empty repositories such as `Project1`, `webprojectresponsiveness`, and `PromptGame` are archive candidates only after confirming they are no longer active.
- Older one-off games and early HTML/CSS exercises can remain as history; pinning them is less useful than presenting the newer complete projects.
- `PythonDjangoProject` is described by its README as a Flask healthcare portal. Rename it only after confirming the intended project identity; its current name is misleading.
- `-Theater-Seat-Booking-System` has an awkward leading hyphen. Rename only after the project is implemented and links/deployment integrations are checked.
- `docmind13` has a single long, composite topic. Replace it with standard, searchable tags such as `java`, `spring-boot`, `rag`, `pdf`, `mysql`, and `jwt` when editing repository metadata is approved.
- Add concise repository descriptions and a small set of relevant topics to strong projects that currently have none. Avoid generic tags and claims that imply production use or measured scale.

## Documentation and engineering opportunities

- Add a root README and architecture/setup/configuration guide for RefNet and KeepSure.
- Expand the Theater README only after the booking flow exists: show the consistency strategy (for example, database constraints/transactions or an explicit reservation/expiry model), setup steps, API contract and limitations. Add tests that exercise two competing bookings for the same seat.
- Keep project setup instructions aligned with checked-in configuration. Several repositories use nested app folders or packaged source archives, which makes the first build harder to discover.
- Add focused tests for Fraud Engine scoring signals, score thresholds, event serialization, missing-transaction behavior, and analyst-feedback updates. Add integration coverage for Kafka/Redis/MySQL flows where practical.
- Add tests for DocMind upload validation, document ownership, chunking/retrieval, LLM failure handling and prompt/context boundaries.
- Add browser-level or module tests for GhostAPI’s exposure analysis, generated-request review and provider error cases; test without a configured key as well as with a mock provider.
- Bills & Renewals documents JVM/OCR fixture tests and clearly states device checks remain pending. Surface those tests as source files and separate automated checks from still-pending Android device acceptance.
- Add GitHub Actions CI appropriate to each maintained project: Maven test/build for Java services, Android build/unit tests for the Android app, and lint/test/build for JS/Python projects. Keep secrets in repository secrets, not workflow YAML.
- Add a short architecture decision record or diagram for Kafka topics, event keys/ordering, retry/dead-letter behavior and persistence boundaries in Fraud Engine. Explain DocMind's keyword retrieval and planned boundaries without describing it as vector search.

## Security and privacy review notes

These are configuration and README-level observations, not a penetration test:

- Fraud Engine's `docker-compose.yml` includes a development MySQL root password, and its README publishes default demo account credentials. Keep them clearly local-only; use environment variables and least-privilege app credentials, and never reuse these values outside a disposable development setup.
- Fraud Engine's Compose file publishes MySQL, Redis and Kafka ports on the host. Document local-only binding or configurable exposure before using the stack on a shared or public machine. The checked-in sample config is single-node, plaintext infrastructure, not a production deployment.
- DocMind persists uploaded PDF files and extracted text chunks, then sends retrieved context to the configured external LLM endpoint. Explain retention/deletion, consent and provider data handling; do not upload sensitive documents without a suitable policy. Verify upload size/content validation and path handling before deployment.
- GhostAPI stores provider API keys in browser `localStorage` and sends prompt content directly to the chosen provider. Same-origin JavaScript can read local storage; make that tradeoff explicit and offer a clear key-removal action. Do not call browser storage or direct provider requests “zero tracking” as a blanket guarantee.
- The public `E-Commerce` repository tracks a `.env` path. Its values were not inspected as part of this review. Check locally and rotate any credentials if real secrets were ever committed; add an appropriate ignore rule.
- RefNet tracks Python bytecode/cache directories and generated vector-store database files. Remove runtime artifacts from version control and ensure persisted candidate/profile data has an explicit retention and access policy.
- The public `Resume` repository contains a PDF. Review it for private phone/email/address details before promoting the repository; no PDF content was inspected.
- No source-repository settings, deployment secrets, or runtime systems were audited. This review does not establish that any service has been deployed or is production-ready.
