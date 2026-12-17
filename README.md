# Andres Arias

**Forward Deployed Engineer · Applied AI & Multi-Cloud Architecture · AWS, GCP, Databricks**

I'm building a software factory that takes approved tickets through automated engineering checks to human-approved releases. The trust model fits in three sentences. **Agents propose. CI verifies. I approve the merge.** The public [Engineering Excellence Playbook](https://github.com/Drecoder/Engineering_Excellence_Playbook) defines the checks every change must pass.

**Two approvals from Apache Airflow.** My fix prevents SQS sensors and triggers from deleting messages before all batches are received and filtered. Two upstream reviewers approved it on December 17. The PR is open and awaiting merge. [Airflow PR #79222](https://github.com/apache/airflow/pull/79222)

**Independent CI is already running.** Participating Python, TypeScript, Go, and Terraform repositories use a shared gate. It has quarantined agent-written changes and independently verified the controls that limit who can push for a ticket.

[See the six upstream submissions and the work in preparation](#open-source-contribution-pipeline).

## Three loops

| Loop | Question it answers | What to look for |
| --- | --- | --- |
| Engineering | Did the change meet the standard? | A signed CI result bound to the commit |
| Open source | How did upstream reviewers respond? | An approving review, followed by a merge if accepted upstream |
| Feedback | What should the next agent do differently? | A corrective finding that reaches the next ticket |

### 1. Engineering · Prove the change

A Builder proposes a pull request from AWS. Central CI on the GCP execution plane evaluates the specific commit. GitHub required checks, CODEOWNERS, and branch protection govern the handoff. I approve every merge.

Central CI checks complexity and coverage, then uses mutation testing to see whether tests catch deliberately introduced defects. The Policy Engine decides whether to pass, block, or quarantine a change. A failed check goes back to the Builder for correction, up to three attempts. The board counts those attempts and records the history if the ticket is blocked.

**Try the status test.** A Builder reports that its push worked. Then central CI independently passes the push-control tests on the same commit. What can you now claim about the control?

<details>
<summary>Answer</summary>

**Independently verified.** To call the control **operational**, an independent observer still needs to see it behave in its intended environment. For push fencing, one live check is whether a former ticket holder is denied after reassignment. Repeated observations are needed to establish sustained operation.

</details>

### 2. Open source · Let the maintainer decide

On December 15, I offered to fix an Airflow issue. A maintainer told me the fix was already on `main`, pointed me to an unclaimed SQS item, and offered to review it. I took on that item, added regression tests for receive failures, redelivery, and deletion order, and submitted the patch that earned two approving reviews. [Original Airflow issue](https://github.com/apache/airflow/issues/79005) · [Tracking issue](https://github.com/apache/airflow/issues/78935) · [Reviewed pull request](https://github.com/apache/airflow/pull/79222)

The Stakeholder Relay scans 55 projects daily in read-only mode. I confirm the project's AI policy, assignment rules, and any required maintainer agreement before a candidate is built. I handle outreach and submit contributions with the project's required disclosure. Projects that prohibit AI-assisted contributions leave the discovery portfolio.

### Open-source contribution pipeline

**Six submissions across six projects, with two approving reviews on the Airflow fix.** The work spans data pipelines, identity, software supply chains, infrastructure, distributed task queues, and AI tooling. Five projects received submissions in the first three days, December 14–16 (US Central). GUAC followed on December 17.

| Project | Contribution | Upstream status |
| --- | --- | --- |
| **Apache Airflow** | Prevent SQS sensors and triggers from deleting messages before all batches are received and filtered. | **Two approvals, PR open.** [#79222](https://github.com/apache/airflow/pull/79222) |
| **GUAC** | Preserve nested CycloneDX components and their dependency relationships during SBOM ingestion. | **Submitted.** [#3387](https://github.com/guacsec/guac/pull/3387) |
| **Keycloak** | Preserve protocol mappers for granted parameterized scopes during token downscoping. | **Submitted.** [#56351](https://github.com/keycloak/keycloak/pull/56351) |
| **HashiCorp Terraform** | Clarify how to validate a reusable module from its calling root module. | **Submitted.** [#4138](https://github.com/hashicorp/web-unified-docs/pull/4138) |
| **Celery** | Clarify how a worker's prefetch limit relates to the AMQP prefetch count. | **Submitted.** [#11258](https://github.com/celery/celery/pull/11258) |
| **LangChain** | Adjust MCP import tests for unsupported Pydantic versions. | **Closed with maintainer feedback.** [#42503](https://github.com/langchain-ai/langchain/pull/42503) |

**In preparation.** The lab has internal candidates for [Kubernetes controller flag validation](https://github.com/kubernetes/kubernetes/issues/144807) and [Prometheus time-series recovery after restart](https://github.com/prometheus/prometheus/issues/20776), plus a regression test design for [Dapr output-binding trace context](https://github.com/dapr/dapr/issues/11320). Any upstream submission depends on project policy, issue ownership, and maintainer guidance.

### 3. Feedback · Put the lesson in the next ticket

LangChain closed a pull request because contributors must be assigned to the issue before submitting. A maintainer also suggested reading the version with `importlib.metadata` and extending the skip to MCP unit and integration tests. [LangChain pull request](https://github.com/langchain-ai/langchain/pull/42503)

**Try the next-ticket test.** Where would you put each lesson so the next agent encounters it in time to act?

<details>
<summary>Answer</summary>

Check issue assignment during **qualification**, before building or submitting a change. Carry the version lookup and test coverage guidance into **acceptance-test design**, before the Builder starts.

</details>

I track corrective and preventive actions (CAPA) as issues. They feed the append-only journal and severity register. On playbook pull requests, CI requires the agent to record what it learned from relevant findings before diagnosis. Changes to standards and skills go through reviewed QA and production revisions. Bringing the feedback check to central CI and automating external feedback intake are planned. [Proof journal](https://github.com/Drecoder/Engineering_Excellence_Playbook/blob/main/docs/POC_JOURNAL.md)

## Explore the work

- **Engineering Excellence Playbook** documents the rules, testable contracts, and reusable skills the factory follows. Service repositories pin the rules to a reviewed commit. [Playbook](https://github.com/Drecoder/Engineering_Excellence_Playbook) · [Reusable skills](https://github.com/Drecoder/Engineering_Excellence_Playbook/tree/main/06_AgentZone/skills)
- **agent-ddi-harness** is an MIT-licensed, local-first pre-push harness that runs with Python and Git. It scopes the change, applies the relevant playbook rules, and runs CRAP scoring, mutation tests, and the test pyramid on the exact pushed commit. Failures produce corrective-action or merge-conflict drafts. CI must sign the result for it to count as evidence. [Source](https://github.com/Drecoder/agent-ddi-harness)

## Architecture and evidence

![AWS agents propose changes through GitHub. GCP hosts independent evaluation and execution.](factory-architecture.svg)

| Status | Evidence required |
| --- | --- |
| Designed | An approved design or contract |
| Implemented | Code merged to `main` |
| Integrated | The capability runs in the composed system with controlled adapters in tests |
| Independently verified | Central CI passes the exact revision under its own identity |
| Operational | Independent observation in the intended environment |

| Capability | December 16, 2026 |
| --- | --- |
| LangGraph cycle, Owner interrupts, and checkpointed resume | Implemented and integrated. Tests run the real graph with disk-backed checkpoints. |
| DynamoDB lease adapter, Jira reads and writes, and fenced writes | Implemented and independently verified in central CI. |
| Per-push GitHub App credentials signed with GCP Cloud KMS and revoked after use | Implemented and independently verified. Deployment wiring is merged and disabled. |
| Genesis lease table, KMS signer, and workload identity modules | Implemented, plan-only. The infrastructure has yet to be applied. |
| Deployed orchestrator | Operational verification pending. The packaged Lambda lacks a bootstrap and fails closed. |

### Next milestone

**One real ticket. A $2.00 budget. A human-approved merge.** That's G1, the first end-to-end factory dry run. A Builder will start from a failing acceptance test and submit a change. Central CI must pass the acceptance tests and the Policy Engine on that revision before I approve the merge. G1 follows a 13-step definition of done.

During the December 21–23 deployment window, I plan to approve each infrastructure apply and exercise competing sessions, lease expiry, early revocation, reassignment, and stale-writer denial. G1 follows once the live path is ready.

<details>
<summary>Orchestration, components, and workflow diagrams</summary>

The TypeScript orchestrator uses LangGraph and LangChain core. Deterministic functions route work from saved state. Models write code within a step. The Factory queue holds eligible work, while the Owner queue holds approvals, merges, authorization and infrastructure decisions, security exceptions, and blockers. Unrelated eligible work can continue while an Owner decision waits.

The graph gives a short-lived Builder session one ticket, with scoped repository access, approved paths, and a reference to the authorization. Claude Code, Codex, and Copilot use the same handoff. The session returns a receipt. Durable checkpoints carry the state across sessions, and an Owner interrupt resumes with an attributable answer. The OSS Lab host requires persistent checkpoints. Entry checks cover eligibility, capacity, and prior submissions. A blocked ticket carries its evidence and the conditions for resuming.

A lease permits one writer per ticket. The push boundary checks the lease counter and uses a short-lived GitHub App credential. A failed revocation blocks reassignment. Merging, widening permissions, and deleting records stay human. Broader autonomy requires measured reliability for the specific class of work.

Acceptance tests are written before the build and shown to fail first. The model that writes those tests and the model that writes the change come from different providers. I approve the ticket before work starts.

| Component | Role and status |
| --- | --- |
| Central CI | Running for participating Python, TypeScript, Go, and Terraform repositories. |
| Policy Engine | Running in the central gate. Evaluates normalized quality metrics against the change and its merge base. |
| Orchestrator | Leases tickets, hands them to the Builder, reads signed CI results, and owns board writes. The live runtime is pending. |
| Builder | Canonical intake and deterministic local staging are merged and verified. The proposed Strands design uses `gpt-oss-20b` on scale-to-zero Spot capacity and `gpt-oss-120b` on Bedrock for harder tickets. |
| Event bus | SNS and SQS with claim checks, an outbox, and dead-letter queues. Designed for the MVP. |
| rig | Built for architecture checks, feature measurement, and symbol indexing. |
| Notepad | Local library for a sealed, hash-chained task record. |
| Compliance authority | Verifies evidence and issues single-use release tokens. CLI available, service in progress. |
| Genesis | Governance, infrastructure, identity, and service vending. Proof of concept scoped to GCP and AWS. |

Rubik organizes retrieval around four graphs covering time and handoffs, repositories and revisions, corrective findings, and playbook rules. Direct retrieval has been exercised with selected sources and provenance. Automatic retrieval in the private harness before model invocation still needs independent verification.

Genesis would correlate authorized signals from telemetry, CI/CD, Jira, and agents. The playbook would define the rules, Jira and CAPA would retain accountability, and independent verification would establish the outcome.

```mermaid
flowchart LR
  subgraph INNER["Inner loop: engineering excellence"]
    direction TB
    S["EEP standards<br/>and reusable skills"] --> O["Agentic orchestration<br/>(LangGraph)"]
    O --> CI["Independent multi-language CI"]
    CI --> G["Regression, mutation<br/>and policy gates"]
    G --> H["Evidence integrity and<br/>human merge approval"]
  end
  subgraph OUTER["Outer loop: stakeholder validation"]
    direction TB
    L["OSS Research Lab"] --> D["Stakeholder discovery<br/>and prioritization"]
    D --> F["Contribution feasibility"]
    F --> U["Upstream submission<br/>(posted by me)"]
    U --> A["Maintainer review<br/>and acceptance"]
  end
  subgraph FEEDBACK["Feedback loop: institutional learning"]
    direction TB
    X["External engineering feedback"] --> C["CAPA findings"]
    C --> I["Improved standards and skills"]
  end
  H --> L
  A --> X
  CI --> C
  I --> S
```

```mermaid
stateDiagram-v2
  [*] --> acquire: session starts
  acquire --> initialize: new session
  acquire --> evaluate: resumed session
  initialize --> evaluate
  evaluate --> decide: Owner decision needed
  evaluate --> prioritize: nothing to decide
  decide --> decide: next Owner question (interrupt)
  decide --> prioritize: answered
  prioritize --> execute: eligible work queued
  prioritize --> discover: queue empty
  discover --> execute: new eligible work
  discover --> close: nothing eligible
  execute --> reconcile: Builder receipt and CI result
  execute --> close: stopping
  reconcile --> execute: next ticket
  reconcile --> discover: queue drained
  reconcile --> close: done
  close --> [*]
```

```mermaid
flowchart LR
  R["Stakeholder Relay<br/>daily read-only acquisition<br/>55 projects"] --> Q["Qualification<br/>ownership, competing PRs,<br/>policy, maintainer interest"]
  Q --> LAB["OSS Research Lab<br/>private reproduction,<br/>failing test first"]
  LAB --> CI2["Independent CI<br/>on the candidate"]
  CI2 --> OWN["Owner review"]
  OWN --> UP["Upstream PR,<br/>posted by me with<br/>the project's AI disclosure"]
  UP --> M["Maintainer review"]
  M -->|accepted| DONE["Accepted contribution"]
  M -->|feedback| CAPA2["Feedback loop"]
```

</details>

<details>
<summary>Independently verified controls and CAPA register</summary>

- One central CI gate, called by commit SHA from participating repositories: secret scanning, Trivy, Semgrep, and per-stack lint, type checks, tests, coverage floors, and license policy. One severity rule for every scanner: CRITICAL or CISA KEV blocks, and the gate fails closed.
- The gate tests itself. Fixture projects run the real gate on every change to it, and each check is shown to fail on the defect it guards against before it counts.
- A skipped job is not a pass, enforced: one Gates verdict check works out which gates had to run for the repository and fails unless every one succeeded, so each repository requires a single check.
- Code quality in the gate: CRAP scoring first, then mutation testing with Stryker, decided by the Policy Engine. New functions need CRAP ≤ 15 and 80% coverage; nothing may get worse than its baseline. The gate has quarantined agent-written changes before merge, and each one was fixed, not excepted.
- Dependabot patch and minor updates merge on their own, only after every required check passes, and never as a manifest without its lockfile; major updates and anything else stay with me.
- Every service ships a container image: the gate builds it, runs its tests inside it unprivileged with no network, and scans it, and fails a repository that neither builds one nor says why it has none. Vulnerabilities are fixed at their source, not excepted.
- Pinned inputs: images by digest, actions by commit SHA, downloaded tools by checksum, dependencies through committed lockfiles.
- The Quality Policy Engine: its standard, contracts, and test vectors in the playbook, and its decision core with full test and hand-mutant coverage.
- CI runners scale from zero: a scaler sizes the pool from the job queue every few minutes, on Spot VMs booting from a baked image, and alerts when a job waits over 15 minutes.
- The CAPA register's controls run on every pull request, on `main`, and daily: a row for every journal entry, deadlines within their severity, overdue findings failing the daily run, and production readiness reported.

The journal and register are generated from tracked issues, with each issue number serving as the finding ID. CI checks append-only history, register coverage, and deadlines on pull requests, on `main`, and daily. Deadlines are 7 days for critical, 30 for high, 90 for medium, and 180 for low. Open critical or high security or governance findings keep production readiness false. The register tracks which controls demonstrably reject the defects they cover.

</details>

<details>
<summary>Research questions and measures</summary>

The early submissions give me two hypotheses to test. Throughput may start slowly as I learn each project's rules, increase as maintainers invite work, and level off at our shared review capacity. Accepted contributions and inbound requests may also concentrate in a small share of the portfolio.

I'll track submissions, acceptances, review latency, and inbound requests per project and week. For factory economics, I'll compare comparable tasks against a documented manual baseline using the same acceptance criteria. I'll measure delivery time, human correction time, escaped defects, cost per accepted change, and recovery time. Results will include the method, sample size, and limits.

</details>

<details>
<summary>Roadmap, platform patterns, and exit criteria</summary>

**P0: Prove the trust boundaries**

- Rulesets and required checks on every factory repository, with no bypass. A refused direct push is still to be shown, and required approving reviews still need to be confirmed repository by repository.
- Agents hold no execution-plane identity and cannot change the checks that evaluate them.
- Every agent action attributable to a registered agent identity, and pushes fenced per lease: a competing session excluded, an expired or revoked lease refused, a stale writer denied. Implemented and verified in CI; the live scenarios are the Dec 21–23 window's job.
- Compliance decisions bound to the exact commit, CI run, image digest, and policy version.
- Tampered, expired, mis-scoped, and replayed release tokens rejected; a token consumed exactly once, even under concurrent requests; deploys fail closed when the verifier is down.
- Deploys refused for any image without trusted attestations.
- **Exit:** negative tests show each unauthorized path is rejected, and the paths not yet tested are listed.

**P0: Complete one release lifecycle**

- One change from approved spec through the Builder, the central gate with its acceptance tests and Policy Engine, a human-approved merge, signed provenance and an SBOM, the compliance decision, and deployment admission.
- The Policy Engine's decision core was built and merged ahead of the loop, so the Builder's first real ticket is another service. Genesis's first run on the real gates is still being closed out.
- **Exit:** a reproducible run with a verified artifact, an auditable decision, and a deploy, with no other way to release.

**P1: Demonstrate the economics**

- Factory-assisted delivery against a documented manual baseline, on comparable tasks with the same acceptance criteria: time from requirement to accepted release, human correction time, escaped defects, cost per accepted change, and recovery time.
- Target: idle costs nothing, and every ticket has a metered budget. Compute runs only when called, on spot capacity that scales to zero.
- The outer loop's measurements (above) are published the same way: method, sample size and limits.
- **Exit:** the measurements published with their method, sample size, and limits.

**P2: Earn broader autonomy**

- Larger work only after repeated evidence of reliable behavior, with escalation paths, recovery procedures, and explicit limits on high-risk operations.
- **Exit:** a defined workload handled with measured reliability, bounded authority, and safe recovery.

Progress is graded against the playbook using evidence from controls enforced and running on `main`. The target is 90, with a formal re-grade due after G1.

🧭 **[Features Map](https://claude.ai/artifact/NpwCvBoUaFQ6KPqoUaPZr5)** (private to me): a reference for the MVP phases, roadmap, and board, refreshed on demand. Development work and CAPA findings move through one board workflow:

![One board workflow for all work, mirrored by the Features Map](images/board-workflow.svg)

| Stage | What it must show |
| --- | --- |
| G1 / MVP | One ticket end to end, gated, approved, merged, within budget |
| PI-1 PoC | Notepad, event handoff, consumers repinned, golden tasks, SLOs |
| PI-2 Pilot | Branch protection, signed releases, bootstrap apply, live telemetry |
| PI-3 Production | Genesis green, verified deploys, governance closed |
| PI-4 Scale | Autonomy promoted per class on evidence |
| Runs 1–4 | FinOps, MLOps, Agentic SecOps, the pentest platform, each after the run before it reaches its MVP |

The proposed Genesis telemetry path adds event provenance and traceability in PI-1, an independently verified QA slice in PI-2, a production event verified from source to outcome in PI-3, and sustained verification and regression detection in PI-4.

Continuous delivery plans call for publishing images by digest with an SBOM, a keyless signature, and SLSA provenance. Promotion requires human-approved merges. Deployment admission would use a guard and Binary Authorization. Genesis plans to reuse the central CI logic for both clouds by injecting the runner and identity, using GCP Workload Identity Federation and AWS OIDC roles.

FinOps, MLOps and SecOps are written once and attached to any platform the factory produces, the factory itself first, through one versioned contract each. **DataOps** is the shared pipe beneath them: ingest, validate against versioned contracts (rejected, never repaired), normalize, resolve IDs, and land in Bronze, Silver and Gold. The patterns read Gold only. ([Platform patterns in the playbook](https://github.com/Drecoder/Engineering_Excellence_Playbook/blob/main/07_SoftwareFactory/02_Platform_Patterns.md), proposed.)

**FinOps on Databricks:** every unit of spend attributed to an owner, workloads right-sized, and budgets turned into gates. The factory's $2.00 per-ticket budget is the first gate this pattern would enforce.

![FinOps pattern: host platforms through the DataOps pipe into a Databricks lakehouse, then Inform, Optimize, and Operate and control, feeding gates back to the factory](images/finops-architecture.svg)

**MLOps, CAPA journal to institutional learning:** this is the feedback loop at scale. The journal captures experience, DataOps structures it, a knowledge graph and a vector index make it retrievable, and verified results become new CAPA records. Retrieval comes first; fine-tuning stays closed until it is decided as a protected change.

![CAPA journal to institutional learning: operations, CAPA journal, DataOps, knowledge graph and vector index, hybrid retrieval, MLOps, improved engineering decisions](images/capa-institutional-learning.png)

**Agentic SecOps:** a cloud-portable incident-response pattern (detect, contextualize, decide, execute, verify) on AWS and GCP. It reuses the orchestrator's rule: agents propose, people authorize. Remediation is a protected class: I approve every remediating action, on every platform it attaches to.

![Agentic SecOps: event-driven security incident response across AWS and GCP with a shared control plane](images/agentic-secops.png)

### The factory runs

Each pattern is built by the factory itself, as a run at the MVP stage: approved specs, acceptance tests first, the central gates, my approved merges, and a metered budget per ticket. No run starts before the one it depends on reaches its MVP.

| Run | Builds | Depends on |
| --- | --- | --- |
| 0 | The factory's own MVP: one real ticket, gated, approved, merged, within budget | |
| 1 | DataOps pipe, then FinOps, attached to the factory | Run 0 |
| 2 | MLOps: CAPA to institutional learning | Run 1 |
| 3 | Agentic SecOps, attached to the factory | Runs 1 and 2 |
| 4 | The pentest platform, rebuilt through the factory with SecOps attached | Run 3 |

The proposed learning loop starts with retrieval from verified findings. Agents keep their own journals, and risk weights need calibration before they can guide decisions. Fine-tuning requires protected approval. [CAPA graph and risk-weighted learning proposal](https://github.com/Drecoder/Engineering_Excellence_Playbook/blob/main/06_AgentZone/10_CAPA_Graph_and_Risk_Weighted_Learning.md)

</details>
