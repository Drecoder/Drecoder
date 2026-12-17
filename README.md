# 🚀 Andres Arias

**Forward Deployed Engineer | Applied AI & Multi-Cloud Architect | Autonomous Agentic Orchestration | Engineering Excellence & DevSecOps | AWS, GCP & Databricks**

I'm building a software factory: AI agents that turn an approved requirement into a released change, under the same standards, gates, and human-approved merges as any engineer. The standard it is held to is public, in the [Engineering Excellence Playbook](https://github.com/Drecoder/Engineering_Excellence_Playbook) (EEP).

The factory runs three loops. The **inner loop** makes agent-written code meet an engineering standard. The **outer loop** takes that engineering to real stakeholders: open-source maintainers who decide whether the work is worth accepting. The **feedback loop** turns what both loops learn into better standards and skills.

The rule I hold myself to: a standard counts only when it is enforced and running, not when it is written down.

### How to read the status words on this page

Every capability below carries one of five words, and they are not interchangeable:

| Word | What it means | What it does not mean |
| --- | --- | --- |
| **Designed** | An approved design or contract exists | That any code exists |
| **Implemented** | The code is merged to `main` | That it is wired to the rest of the system |
| **Integrated** | It runs inside the composed system, with controlled adapters in tests | That anyone independent checked it |
| **Independently verified** | Central CI, under its own identity, passed it on the exact revision | That it runs in the intended environment |
| **Operational** | Independently observed behavior in the intended environment | That it is sustained: that takes repeated evidence |

A concrete example: the factory's push fencing (one agent at a time may push for a ticket, and a revoked agent cannot push again) is implemented, integrated and independently verified. It is **not operational**. Nothing in it has been applied to a cloud yet; its live scenarios are scheduled for the December 21–23 deployment window.

The same discipline applies outside the factory: **a submitted pull request is not an accepted contribution.**

📓 **[Proof journal](https://github.com/Drecoder/Engineering_Excellence_Playbook/blob/main/docs/POC_JOURNAL.md):** what applying the playbook actually found while building the factory, each finding written up as a CAPA post-mortem (problem, root cause, correction, preventive action, verification), including the ones still open. CI enforces append-only on every pull request, on `main`, and daily. Since Nov 16, every finding starts as a tracked issue whose number is its ID, and the journal and register are projected from those issues by a projector, never written by hand (the projector is merged). Before the agent diagnoses any work, it reads the findings that apply to it and commits what it learned; CI refuses a change whose record leaves one out. A CAPA register ranks every finding by severity with a mandatory deadline (critical 7 days, high 30, medium 90, low 180), measures how many controls are proven to fail on their defect, and keeps production readiness false while any critical or high security or governance finding is open.

🧰 **[agent-ddi-harness](https://github.com/Drecoder/agent-ddi-harness)** (open source, MIT): a local-first DDI/EEP pre-push harness for agents and CLI workflows. One loop runs on every `git push`: it scopes the change, ranks the playbook-style rules that apply, enforces the machine-checkable ones, runs CRAP, then mutation, then the TDD pyramid on the exact pushed commit, and turns every failure into a structured CAPA or merge-conflict draft. Everything it writes stays an unverified claim until CI signs the result. Python and git only, no cloud and no keys; it gates its own pushes. A reference implementation of Domain-Driven Intelligence (DDI): DDD, TDD, and event-, error- and evidence-driven development governing how agents work.

## 🔁 Three Loops, One Standard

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

The inner loop answers *"is this change good engineering?"* The outer loop answers a harder question: *"does anyone outside the factory want it?"* Only a maintainer can answer that one, which is why the outer loop exists at all.

## 🏛️ The Architecture

The factory separates the ability to reason about, propose, and build a change from the authority to evaluate, approve, and execute it. Two clouds hold the two halves, and the only path between them is a pull request.

![The factory: agentic cloud on AWS, execution cloud on GCP, GitHub as the seam](factory-architecture.svg)

- **Agentic plane (AWS):** the orchestrator, the Builder and its models, retrieval, and the event bus. It proposes and builds. Rubik organizes that retrieval around four graphs: **temporal** (handoffs and roadmap), **structural** (repositories and revisions), **corrective** (CAPA findings), and **normative** (playbook rules and contracts). The retrieval engine has been exercised directly with selected sources and provenance. Automatic retrieval in the private harness before model invocation still needs independent verification.
- **Execution plane (GCP):** central CI, the Policy Engine, the compliance authority, infrastructure apply, and the services. It evaluates, certifies, and ships.
- **GitHub is the seam.** Agents hold no identity in the execution plane; they reach it only by opening a pull request. Required checks, CODEOWNERS, and protected branches decide what gets through, and I approve every merge.
- **Agents produce claims, never evidence.** Only results signed by CI's identity count as evidence. Anything an agent reports about its own work stays a claim.

**Proposed Genesis integration.** Genesis would correlate signals and coordinate responses in one governed operation. Telemetry, CI/CD, Jira, and agents are potential authorized inputs. The Engineering Excellence Playbook defines the rules, Jira and CAPA retain accountability, and independent verification establishes what happened in the target environment.

## 🤖 Autonomous Agentic Orchestration

The orchestrator is a **LangGraph** state machine in TypeScript, built on **LangChain** core. It moves work through a fixed set of nodes; every transition is a deterministic routing function over the saved state, never a model's free choice. Models write code inside a step. They never decide which step comes next.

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

- **Two persistent queues.** The **Factory queue** holds eligible work: tickets, builds, CI fixes, PR preparation, the next item. The **Owner queue** holds only what needs me: approvals, merges, authorization and infrastructure decisions, security exceptions, real blockers. A pending Owner decision never stalls unrelated Factory work.
- **Ephemeral execution agents.** A Builder session (Claude Code, Codex or Copilot today; the graph is provider-neutral) is handed one ticket with its approved repository, paths and authorization reference, does the work in its workspace, and returns a receipt. It holds no standing authority and no state the graph depends on.
- **Durable checkpoints.** Each session is a LangGraph thread on a checkpointer. Owner questions are LangGraph interrupts: the graph stops, and resumes from the saved state with an attributable answer, not from memory. The OSS Lab host rejects an in-memory saver outright.
- **Skill invocation.** Steps invoke the pinned EEP [skills](https://github.com/Drecoder/Engineering_Excellence_Playbook/tree/main/06_AgentZone/skills) (PR Hygiene, CAPA Exception Handling, Blocker Disposition, Owner Summary and others) at a reviewed commit, and return references to their records.
- **Dependency management.** A ticket enters the queue only when its eligibility, capacity and prior-submission checks pass; blocked work is recorded with its evidence and resume condition, and execution moves to the next ticket.
- **Bounded correction cycles.** A failed CI report goes back to the Builder for a fix, up to 3 attempts counted by the board, never by the agent. After that the ticket is Blocked with its history.
- **Protected human authorization.** Fenced leases (one writer per ticket, with a counter that stale writers cannot pass), a short-lived GitHub App credential minted per push and revoked after it, and a merge that only I can approve. A failed revocation blocks reassignment.

**From human-in-the-loop to engineer-on-the-loop.** Until now I coordinated every step: which agent works on what, when, and what happens after a red check. The queues change my role. The Factory queue keeps moving on its own; I supervise from the Owner queue, answering decisions and approving merges. Merging, widening permissions and deleting records stay human. Autonomy grows only per class of work, and only on measured evidence.

**Status, reconciled December 16, 2026:**

| Capability | Status |
| --- | --- |
| LangGraph factory cycle, Owner interrupts, checkpointed resume | Implemented and integrated; the real graph runs in tests against a disk checkpoint fixture |
| Fenced lease (DynamoDB adapter), Jira reader and writer, fenced write boundary | Implemented and independently verified in central CI |
| Per-push GitHub App credential, signed by a key in GCP Cloud KMS, revoked after each push | Implemented and independently verified; deployment wiring merged and switched off |
| Lease table, KMS signer and workload identity modules (Genesis) | Implemented, plan-only. Nothing applied |
| Deployed orchestrator | **Not operational.** The packaged Lambda has no bootstrap yet and fails closed. Live runtime scenarios are scheduled for the Dec 21–23 window, each apply step with my go-ahead |

## 🧪 The Inner Loop: Engineering Excellence

At a glance it is a software factory. Underneath, every loop produces measured evidence (CAPA records, mutation scores, autonomy events, cost per ticket), and the system changes how it behaves only on that evidence. That is what makes it a lab. It becomes one loop at a time, and a loop counts only once it is closed and running:

| Closed loop | Designed | Running today |
| --- | --- | --- |
| Quality: CRAP, then mutation, decided by the Policy Engine | ✅ | ✅ in the central CI; repositories moving onto it |
| A skipped gate is never a pass: the Gates verdict | ✅ | ✅ required by participating repositories |
| Build, CI, fix: the Builder's loop | ✅ | ⏳ orchestration and fencing implemented and verified in CI; the first end-to-end dry run (G1) is next |
| Autonomy by evidence: promote and demote on measurements | ✅ | ⏳ the evidence loop for auto-merged updates is next |
| Cost into budgets as gates (FinOps) | ✅ proposed | Run 1 |
| CAPA intake: a failing control opens its own finding | ✅ | ⏳ findings are tracked issues, projected into the journal; detectors next |
| Feedback: the agent reads its own findings before it diagnoses | ✅ | ✅ enforced on the playbook's pull requests; the central gate next |
| CAPA records into institutional learning (MLOps) | ✅ proposed | Run 2 |
| Security events into investigated, verified responses (SecOps) | ✅ proposed | Run 3 |

### 📘 Standards and reusable skills

The [Engineering Excellence Playbook](https://github.com/Drecoder/Engineering_Excellence_Playbook) is the factory's rulebook. Its enforceable rules (`AGENTS.md`) are vendored into each service repository at a pinned commit, so engineers, coding assistants, and the factory's own agents read the same contract.

- Standards by zone: universal, frontend, backend, infrastructure, runbooks, agents, and the software factory.
- Reusable agent skills, read at a reviewed pin, with separate QA and PROD revisions and a promotion record for each move.
- Contracts as versioned JSON Schemas with test vectors, including agent identity and authenticated push identity.
- Incident records in post-mortem form for every failure and near miss, each pointing at its evidence.
- Program increments that grade the factory against the playbook from evidence.

### 🏭 The benches

The Builder writes a change; CI evaluates it; I approve the merge. A failing CI report goes straight back to the Builder, which fixes its own change, up to 3 attempts within the $2.00 budget. Every ticket has acceptance tests written before the build and shown to fail first.

Each repository is a bench with one job. The playbook is public; the benches are private.

| Bench | Plane | Job | Status |
| :--- | :--- | :--- | :--- |
| Central CI | Execution | One reusable gate for participating repositories: Python, TypeScript, Go and Terraform stacks | Running |
| Policy Engine | Execution | Decides PASS, BLOCK, or QUARANTINE from normalized quality metrics, with no network and no model | Running in the central gate: CRAP from complexity and coverage, measured on the change and its merge base |
| Orchestrator | Agentic | The LangGraph factory cycle: leases one approved ticket at a time, hands it to a Builder, reads the signed CI result; the only writer to the board | Implemented and independently verified on `main`; not yet deployed (see above) |
| Builder | Agentic | A Strands agent on open-weight gpt-oss-20b, on spot capacity that scales to zero; gpt-oss-120b on Bedrock for harder tickets | Canonical intake and deterministic local staging merged and verified. Today the Builder role is taken by Claude Code, Codex and Copilot sessions through the same handoff; the open-weight Builder is designed |
| Event bus | Agentic | SNS and SQS with claim checks, an outbox, and dead-letter queues | Designed; part of the MVP |
| rig | Agentic | Measures: architecture checks, features, the symbol index | Built |
| Notepad | Agentic | Working memory: a sealed, hash-chained record of every task | Library on local backends |
| Compliance authority | Execution | Verifies evidence and issues single-use release tokens | Runs as a CLI; service in progress |
| Genesis | Both | Governance guardrails, every IaC module and IAM role the platform uses, and service vending, per cloud | Proof of concept; MVP scoped to GCP and AWS. Modules for the lease table, the KMS App signer and workload identity are merged, plan-only |

The Reviewer agent and the separate fixer agents are retired: deterministic CI and per-ticket acceptance tests evaluate every change, and the Builder fixes its own.

No model provider checks its own output: the model that writes a change and the one that writes its acceptance tests come from different providers. An architect, person or agent drafts each spec, and work starts only when I approve the ticket.

<details>
<summary><b>✅ Running today in the inner loop</b> (independently verified controls)</summary>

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

</details>

## 🌐 The Outer Loop: Stakeholder Validation

CI can prove that a change is correct. It cannot prove that anyone wants it. The outer loop puts the factory's engineering in front of people who owe it nothing: open-source maintainers with their own review standards, contribution rules and AI policies.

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

- **Stakeholder portfolio: 55 projects.** The Stakeholder Relay scans them daily, read-only, across a generative AI layer (MCP SDKs, LangChain, LangGraph, LlamaIndex, vLLM and others), a defensive security layer (Sigstore, Trivy, Semgrep, Keycloak, Open Policy Agent, Falco and others), and platform projects (Airflow, Celery, Kubernetes, Terraform, Kafka and others). Each run publishes an immutable, checksummed snapshot that consumers verify before use.
- **Policy is a gate, not an afterthought.** Projects that prohibit AI-assisted contributions leave acquisition (DuckDB and OpenTofu did). Every submission uses the project's own AI disclosure. Agents never sign CLAs or post upstream; outreach and submission are mine.
- **Discovery is not clearance.** Acquisition grants no right to contribute. A candidate is built only after the project's policy is resolved and, where the project asks for it, a maintainer agrees.

### Public engineering evidence

Five upstream submissions, to five external organizations now visible on my GitHub contribution profile. Status checked live on December 16, 2026 (US Central):

| Project | Submission | Status |
| --- | --- | --- |
| Celery | [Docs: clarify the worker prefetch limit and AMQP prefetch count](https://github.com/celery/celery/pull/11258) | Open, awaiting review |
| Terraform documentation (HashiCorp) | [docs: clarify root module validation behavior](https://github.com/hashicorp/web-unified-docs/pull/4138) | Open, awaiting review |
| LangChain | [test: skip MCP imports on unsupported Pydantic versions](https://github.com/langchain-ai/langchain/pull/42503) | Closed, not merged: closed by repository automation because I was not assigned to the issue. A maintainer then left two technical review notes |
| Keycloak | [Fix parameterized client scope handling during downscoping](https://github.com/keycloak/keycloak/pull/56351) | Open, awaiting review |
| Apache Airflow | [Fix premature SQS batch deletion in sensors and triggers](https://github.com/apache/airflow/pull/79222) | Open, code-owner review requested |

**None of these is an accepted contribution yet.** They are evidence of engineering submitted for outside judgment, which is what the outer loop measures.

**How a relationship creates work: the Airflow example.** On December 15 I offered a fix on an [Airflow issue](https://github.com/apache/airflow/issues/79005). The maintainer replied that it was already fixed on `main`, and pointed me to an unclaimed item on a [tracking issue](https://github.com/apache/airflow/issues/78935), offering to review it if I picked it up. The next day the Lab had reproduced the bug (SQS batches deleted before every batch was received, so a later failure lost the earlier messages), written failing tests, fixed the sensor and the trigger together, and I submitted [the pull request](https://github.com/apache/airflow/pull/79222). The original offer was not useful to the project; the conversation was. That is the outer loop working as designed: stakeholder relationships generate engineering work that no scanner would have found.

## 📚 The Feedback Loop: CAPA and Institutional Learning

Both loops produce feedback. Inner-loop feedback is a red gate. Outer-loop feedback is a maintainer's review. The factory treats both the same way: as evidence to learn from, recorded where the next agent will read it.

The LangChain submission is the first concrete case. It was closed by automation over a process rule (contributors must be assigned to the issue first), and a maintainer still reviewed it: read the version with `importlib.metadata` rather than parsing it, and skip the MCP unit and integration tests too. Two lessons, one about engineering and one about the project's process, both of the kind the feedback loop exists to capture so that the next submission does not repeat them.

1. **Capture.** A failed control or a piece of external feedback becomes a CAPA finding, tracked as an issue and linked to the ticket that owns the work.
2. **Learn.** Before diagnosing any work, the agent reads the findings that apply to it and commits what it learned (a Kappa record); CI refuses a record that leaves one out.
3. **Improve.** Corrections land in the standards and skills themselves, which are promoted through QA and PROD pins, so every agent picks them up at the next session.

The journal-and-register half of this loop is implemented and enforced in CI today. Capturing external feedback automatically, and the learning graph below, are designed and planned as Run 2.

## 📈 Engineering Economics and Research

The outer loop is also an experiment. These are kept strictly apart:

**Measured (December 14–16, 2026, US Central):**

- 5 upstream submissions in the first 3 days of the outer loop, to 5 different organizations.
- 0 merged, 4 open, 1 closed unmerged by automation. Too early, and too small a sample, to state an acceptance rate.
- 5 of the 55 portfolio projects (9%) have received a submission.
- 1 of the 5 came from a maintainer's direct invitation (Airflow); the other 4 came from discovery and qualification.

**Hypotheses (not yet tested):**

- **S-curve growth.** Submission and acceptance throughput starts slowly (each project has its own CLA, issue-assignment rules and AI policy to learn), accelerates once relationships generate inbound work like the Airflow invitation, and then flattens at a ceiling set by human review capacity: mine on the way out, the maintainers' on the way in.
- **Stakeholder concentration and the Pareto principle.** A minority of the 55 projects, perhaps one in five, will account for most accepted contributions and most inbound requests. If that holds, prioritization should weigh relationship depth over the raw count of open issues.

**How they will be tested:** submissions, acceptances, review latency and inbound requests recorded per project and per week, with the method, sample size and limits published alongside the result. Until then, these are projections, not findings.

## 🧩 Patterns That Attach to Every Platform the Factory Builds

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

## 🎯 The Goals

Not a bigger factory: a smaller one that is complete and independently verifiable. No new features until the first complete release path is proven.

**Current milestone: G1, the MVP dry run.** One real ticket built by a Builder, passing CI including its acceptance tests and the Policy Engine, approved by me and merged, within a $2.00 metered budget, under a written 13-step definition of done. G1 has not run yet. Its code path is in place; what remains is live evidence, starting with the Dec 21–23 deployment window.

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

Progress is graded from evidence against the playbook, counting only what is enforced and running on `main`, toward a bar of 90. A new formal re-grade is due after G1.

## 🗺️ Roadmap

🧭 **[Features Map](https://claude.ai/artifact/NpwCvBoUaFQ6KPqoUaPZr5)** (private to me): a reference for the MVP phases, roadmap, and board, refreshed on demand. Development work and CAPA findings move through one board workflow:

![One board workflow for all work, mirrored by the Features Map](images/board-workflow.svg)

G1 establishes baseline execution evidence. The proposed Genesis telemetry path builds on it in PI-1 with event provenance and traceability, in PI-2 with the first independently verified QA slice, in PI-3 with verification of a real production event from source to outcome, and in PI-4 with sustained verification and regression detection. Runs 0–4 keep their current sequence and dependencies. Later DataOps, FinOps, MLOps, and SecOps patterns reuse the same governed Genesis operation.

| Stage | What it must show |
| --- | --- |
| G1 / MVP | One ticket end to end, gated, approved, merged, within budget |
| PI-1 PoC | Notepad, event handoff, consumers repinned, golden tasks, SLOs |
| PI-2 Pilot | Branch protection, signed releases, bootstrap apply, live telemetry |
| PI-3 Production | Genesis green, verified deploys, governance closed |
| PI-4 Scale | Autonomy promoted per class on evidence |
| Runs 1–4 | FinOps, MLOps, Agentic SecOps, the pentest platform, each after the run before it reaches its MVP |

The evidence determines how far a capability has progressed. An approved specification, implementation, integration, independent verification, and deployment establish distinct facts. Operational status requires independently observed behavior in the intended environment, and sustained status requires repeated evidence.

## 🔜 Now

**Prove the orchestration live.** The Dec 21–23 deployment window applies the lease table, the KMS App signer and the workload identity, each step with my go-ahead, and runs the fencing scenarios: a competing session, lease expiry, early revocation, reassignment, and a stale writer denied. Then G1 runs one ticket end to end.

**Keep the outer loop honest.** Follow the five open threads upstream through review, take each maintainer's feedback into the CAPA journal, and grow submissions only as fast as review capacity allows.

## ⏭️ Next

- **The factory loop on AWS:** the deployed orchestrator, the open-weight Builder, and the event bus, carrying one ticket through CI to my approval.
- **Genesis builds every cloud from one CI:** the central CI holds the logic once; the runner and the cloud identity are injected, so the same plan and apply reach GCP through Workload Identity Federation and AWS through OIDC roles. Genesis vends the Builder first.
- **Continuous delivery:** every merge publishes an image by digest with an SBOM, a keyless signature, and SLSA provenance; promotion through human-approved merges; deploys admitted only through a deployment guard and Binary Authorization.

## 🗓️ Later

- **Autonomy by evidence:** a person leaves a step only when the measurements show the step is stable and better without them.
- **The adaptive harness:** agents that choose their next step from reliability and quality evidence, without ever authorizing themselves. Proposed in the playbook; built in its own project, with the pentest platform.
- **The learning loop:** each agent keeps its own journal and learns only from its own verified mistakes. The journal becomes a graph with risk weights that steer nothing until they are calibrated, and fine-tuning stays closed until it is decided as a protected change. [Proposed in the playbook](https://github.com/Drecoder/Engineering_Excellence_Playbook/blob/main/06_AgentZone/10_CAPA_Graph_and_Risk_Weighted_Learning.md); built as Run 2.
