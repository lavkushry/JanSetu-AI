# JanSetu recommendation delivery

JanSetu optimizes discovery for useful local conversations and creators, with satisfaction and user control as the objective. Rust serves recommendations, Go owns authentication and authorization, and Python evaluates experiments and will train models. This directory records the implementation and the remaining evidence gates for the supplied million-DAU plan.

## Runnable foundation

- [Algorithm PRD](PRD.md): behavior, controls, measurement and release gates.
- [Architecture](ARCHITECTURE.md): implemented service boundary and phased distributed design.
- [Events and privacy](EVENTS.md): authenticated feedback, private account summary, one usefulness answer per exposure, generation fencing and retention.
- [Replayable event and feature foundation](STREAMS.md): dedicated outbox, Kafka delivery, Redis projections and isolated replay proof.
- [Behavioral feature shadow parity](FEATURES.md): bounded revision-aware Redis observations compared with the consented ledger, live authority and isolated parity proof.
- [Initial content backfill](BACKFILL.md): bounded public-reference bootstrap with durable checkpoints and ordered live updates.
- [Redis snapshot cache](SNAPSHOTS.md): optional frozen pagination reads, commit boundaries, consent fencing and PostgreSQL fallback.
- [Bounded ranking work](ADMISSION.md): process-wide concurrency, prompt overload fallback and cancellation-safe worker accounting.
- [Authenticated transport](TRANSPORT.md): mutual TLS, dedicated service trust, startup validation and a real Go/Rust certificate proof.
- [Shared rollback](ROLLOUT.md): restricted operator command, versioned switch, replica-wide ranking override and stale ranked cursor rejection.
- [First aggregate concurrency migration](CONCURRENCY.md): independent post count projection and the remaining lock-order audit.
- [References](REFERENCES.md): pinned repository revisions, source links and licensing decisions.
- [Validation record](VALIDATION.md): tests, browser/container proof and measured limits.
- [Benchmark protocol](BENCHMARKS.md): reproducible workloads and capacity/cost reporting.
- [Complete-feed smoke workload](API-BENCHMARK.md): isolated HTTP Go/PostgreSQL/Rust measurements with fixture, binary and environment metadata.
- [Batched exposure writes](EXPOSURES.md): one insert per consenting page, identity/retry regression checks and diagnostic command counts.
- [Selective body hydration](SELECTIVE-HYDRATION.md): metadata-first page selection, final permission/revision checks and measured body reference counts.
- [Viewer retrieval features](RETRIEVAL.md): statement-local history/mute assembly, restricted-role correctness and a paired complete-feed measurement.
- [Candidate hash budget](CANDIDATE-HASHING.md): published-body hashes after source limits, ordered feature parity and larger-inventory diagnostics.
- [Negative feedback before retrieval limits](SUPPRESSION.md): fresh-page refill, owner/generation isolation and live dismissal checks for frozen snapshots.
- [Active author eligibility](AUTHOR-ELIGIBILITY.md): statement-local membership, planner diagnostics and authorization parity.
- [Internal protobuf](../../contracts/proto/recommendation/v1/recommendation.proto): versioned Go/Rust contract.

Run `make recommendation-browser-proof` for the isolated end-to-end browser proof (local PostgreSQL and Chromium required). Use `make recommendation-generate` to regenerate Go protobuf code with pinned generators and protoc 3.21.12 (Ubuntu 24.04's `protobuf-compiler`).

Run `make recommendation` for the Rust service, `make recommendation-check` for Rust and Python checks, and `make test-integration` for isolated PostgreSQL checks. `JANSETU_RECOMMENDATION_TEST_TARGET=127.0.0.1:50051` also exercises the real Rust gRPC service in the integration suite. Compose includes the recommendation service on a dedicated internal network shared only with the API. Rust receives no database, media, operations or vault credentials.

Defaults are `JANSETU_RECOMMENDATION_MODE=shadow` and `JANSETU_RECOMMENDATION_ROLLOUT=0`. Select Recommended in the feed to use the snapshot/controls path; shadow mode observes Rust while returning chronological social order. For a local baseline demonstration, use mode `serve` and rollout `100`. Modes `off` and `shadow` return authorized chronological recommendations. Deployment configuration controls sticky rollout through 1%, 5%, 25% and 100%; changing it requires an API restart or replacement. The [shared rollback command](ROLLOUT.md) disables ranking without a restart and expires ranked cursors, including cached pages. Ordinary configuration/model changes preserve existing snapshot order until its five-minute expiry; emergency rollback requires a refresh into fallback.

## Delivery status and gates

| Stage | Implementation | Remaining gate |
| --- | --- | --- |
| 1. Specification and evaluation | PRD, privacy/event contracts, reference inventory, transport benchmark, viewer-cluster experiment evaluator | Real randomized satisfaction studies and representative complete-API load results |
| 2. Rust baseline | Tonic service, documented formula, up to 2,000 multi-source candidates, 200 ranked references, 20-item pages, batch hydration, explanations, consent controls, stable server snapshots, telemetry, shadow, fallback and audited shared rollback | Pilot evaluation before enabling serving traffic |
| 3. Distributed data | Dedicated transactional outbox, restricted worker role, Kafka publisher, Redis projections, optional snapshot cache and behavioral shadow parity, replay/deduplication, live consent fencing, independent post count projections and initial public-content backfill | Measured shadow coverage and Redis serving integration, ClickHouse/S3 datasets, retrieval indexes/reconciliation, load-tested aggregate locks for existing civic mutations |
| 4. Learned discovery | Evaluation contract and statistical promotion gate | Eligible real data, temporal training/holdout datasets, two-tower retrieval, multi-outcome ranker, Qdrant and tested ONNX adapter |
| 5. Session and exploration | Explicit More feedback influences future baseline interest; Less/Skip suppress posts immediately | Separate session/long-term feature stores, randomized 10% exploration with conditional selection probabilities, measured creator exposure; sequence models only after simpler baselines |
| 6. Video | Events reject video actions | Video publishing, transcoding, delivery and moderation before watch/replay features |

The later stages depend on real consented interaction data and operational release decisions. They are deliberately gated; synthetic fixtures establish correctness and reproducibility, not model quality. This implementation makes no million-user capacity or superiority claim. The existing app still limits deployment to local/test mode.
