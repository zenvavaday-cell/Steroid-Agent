# Steroid-Agent

A collection of production-oriented agent skills for real work across finance, engineering, education, agent infrastructure, Linux, business operations, creative content, data and AI, legal and compliance, product design, and security.

Every skill is a self-contained `SKILL.md` that follows the [Agent Skills](https://agentskills.io) format. Point an agent at one and it gets a workflow, concrete commands, validation gates, failure modes, and a completion checklist — not just a prompt.

## Repository layout

```text
Steroid-Agent/
├── Finance/          # Modeling, filings, reconciliation, risk, compliance
├── Engineering/      # Testing, review, debugging, migrations, refactoring
├── Education/        # Tutoring, assessment, curriculum, accessibility
├── Agentic/          # Orchestration, verification, sandboxing, state
├── Linux/            # Host operations: shell, systemd, network, storage, security
├── Business-Ops/     # KPIs, meeting actions, process mining, SOPs, vendors
├── Creative-Content/ # Brand voice, outlines, SEO, documentation, video
├── Data-AI/          # Data quality, ETL, dbt, ML, embeddings, forecasting
├── Legal-Compliance/ # Contracts, privacy, GDPR, litigation
├── Product-Design/   # Research, requirements, UX, design systems
├── Security/         # Threat models, incident response, IAM, vulnerabilities
├── scripts/
│   └── validate_skills.py
├── LICENSE
└── README.md
```

Each skill lives in its own directory, and the directory name must match the `name` in the frontmatter:

```text
Finance/deterministic-financial-modeling/SKILL.md
```

## Skill catalog

### Agentic infrastructure — 22 skills

| Skill | What it does |
| --- | --- |
| [agent-evaluation-harness](Agentic/agent-evaluation-harness/SKILL.md) | Builds reproducible evaluations with datasets, graders, budgets, and regression gates. Use before shipping agent changes and for model comparisons. |
| [agent-observability-tracing](Agentic/agent-observability-tracing/SKILL.md) | Instruments agent runs with spans, token accounting, tool logs, and replayable traces. Use for debugging, audits, and production monitoring. |
| [bounded-multi-tool-orchestration](Agentic/bounded-multi-tool-orchestration/SKILL.md) | Plans and executes multi-step tasks across tools and APIs under explicit step, time, cost, retry, and side-effect budgets, with dependency-aware scheduling, idempotency keys, and partial-failure reporting. Use for agent workflows that call several tools, need guardrails against runaway loops, or must produce an auditable execution trace. |
| [confidence-threshold-output-gating](Agentic/confidence-threshold-output-gating/SKILL.md) | Calibrates model confidence, sets risk-based thresholds, and routes outputs to accept, review, abstain, or escalate before they reach users or trigger actions. Use for selective prediction, low-confidence routing, safety gates, and monitoring calibration drift. |
| [conversation-state-management](Agentic/conversation-state-management/SKILL.md) | Persists and restores multi-turn state with schema versioning, privacy rules, and conflict handling. Use for assistants that span sessions and devices. |
| [cost-aware-model-routing](Agentic/cost-aware-model-routing/SKILL.md) | Routes tasks to models by quality, price, latency, and fallback policy, with measured outcomes. Use for multi-model agents and cost control. |
| [cross-system-data-normalization](Agentic/cross-system-data-normalization/SKILL.md) | Maps records from multiple systems into one canonical schema, normalizing units, currencies, timezones, identifiers, enums, and null semantics with lineage and conflict resolution. Use for data integration, migrations, analytics pipelines, and reconciling vendor exports. |
| [deterministic-code-sandbox-execution](Agentic/deterministic-code-sandbox-execution/SKILL.md) | Runs untrusted or model-generated code in an isolated sandbox with CPU, memory, process, disk, and time limits, no network by default, a read-only filesystem, and controlled artifact extraction. Use for data analysis, code interpretation, test execution, and any workflow executing code you did not write. |
| [guardrail-policy-enforcement](Agentic/guardrail-policy-enforcement/SKILL.md) | Encodes allow, deny, and require-approval policies and enforces them before actions execute. Use for safety, compliance, and tool-access control. |
| [human-in-the-loop-escalation](Agentic/human-in-the-loop-escalation/SKILL.md) | Pauses an agent at risk boundaries, packages the decision with evidence, alternatives, blast radius, and rollback, and resumes safely after approval, rejection, modification, or timeout. Use for irreversible actions, high-value transactions, sensitive data, policy ambiguity, low confidence, or any workflow requiring sign-off. |
| [latency-budget-orchestration](Agentic/latency-budget-orchestration/SKILL.md) | Allocates end-to-end time budgets across tools and model calls, and degrades gracefully under deadline pressure. Use for interactive agents and voice interfaces. |
| [long-context-memory-management](Agentic/long-context-memory-management/SKILL.md) | Summarizes, indexes, and evicts conversation state without losing critical facts or commitments. Use for long sessions and persistent assistants. |
| [mcp-server-integration](Agentic/mcp-server-integration/SKILL.md) | Integrates Model Context Protocol servers with tool discovery, authentication, sandboxing, and failure handling. Use when connecting agents to external tools and data. |
| [multi-agent-delegation](Agentic/multi-agent-delegation/SKILL.md) | Splits work across agents with explicit contracts, handoffs, shared state, and conflict resolution. Use for parallel research, review, and complex builds. |
| [prompt-injection-defense](Agentic/prompt-injection-defense/SKILL.md) | Detects and contains injected instructions in retrieved content, tool output, files, and user input. Use for RAG, browsing, and tool-using agents. |
| [rag-pipeline-evaluation](Agentic/rag-pipeline-evaluation/SKILL.md) | Evaluates retrieval and answer quality with groundedness, recall, citation, and latency metrics. Use for RAG tuning and release gates. |
| [retrieval-augmented-generation-orchestration](Agentic/retrieval-augmented-generation-orchestration/SKILL.md) | Plans chunking, retrieval, reranking, and grounded answer assembly with citation and fallback. Use for knowledge assistants and document Q&A. |
| [schema-enforced-json-extraction](Agentic/schema-enforced-json-extraction/SKILL.md) | Extracts structured records from unstructured text, PDFs, emails, and transcripts into JSON validated against an explicit schema, with repair loops, cross-field checks, and field-level provenance. Use when downstream code needs reliable JSON, or when malformed or hallucinated fields are unacceptable. |
| [source-grounded-citation-verification](Agentic/source-grounded-citation-verification/SKILL.md) | Verifies claims against cited sources by locating exact supporting spans, classifying stance, and flagging unsupported, contradicted, or unverifiable statements. Use for research reports, RAG answers, literature reviews, fact-checking, and any deliverable that must cite evidence. |
| [stateful-workflow-checkpointing](Agentic/stateful-workflow-checkpointing/SKILL.md) | Persists workflow state at step boundaries so long-running or multi-tool tasks can resume after crashes, restarts, or approvals without repeating side effects. Use for durable agents, batch jobs, backfills, approvals, and any workflow longer than a single process. |
| [tool-result-caching](Agentic/tool-result-caching/SKILL.md) | Caches tool outputs with stable keys, TTL, invalidation, and correctness checks. Use for expensive or rate-limited tools and repeated agent runs. |
| [tool-schema-design](Agentic/tool-schema-design/SKILL.md) | Designs tool interfaces with clear names, typed parameters, examples, error contracts, and idempotency. Use when exposing APIs or functions to an agent. |

### Business operations — 10 skills

| Skill | What it does |
| --- | --- |
| [board-report-preparation](Business-Ops/board-report-preparation/SKILL.md) | Assembles board packs with metrics, variance commentary, risks, and decisions requested. Use for board meetings and investor updates. |
| [customer-churn-analysis](Business-Ops/customer-churn-analysis/SKILL.md) | Diagnoses churn drivers with cohorts, survival analysis, and actionable save plays. Use for retention strategy and customer success. |
| [kpi-dashboard-design](Business-Ops/kpi-dashboard-design/SKILL.md) | Chooses metrics, definitions, and layouts for decision-focused dashboards with data-quality notes. Use for executive and operational reporting. |
| [meeting-notes-action-items](Business-Ops/meeting-notes-action-items/SKILL.md) | Extracts decisions, owners, deadlines, and risks from meetings and tracks follow-ups. Use for team meetings, boards, and project reviews. |
| [okr-alignment-review](Business-Ops/okr-alignment-review/SKILL.md) | Reviews objectives and key results for outcome orientation, measurability, and cross-team alignment. Use for quarterly planning. |
| [pricing-strategy-analysis](Business-Ops/pricing-strategy-analysis/SKILL.md) | Evaluates pricing models, willingness to pay, competitive anchors, and margin impact. Use for packaging and price-change decisions. |
| [process-mining-analysis](Business-Ops/process-mining-analysis/SKILL.md) | Reconstructs processes from event logs and finds bottlenecks, rework, and automation opportunities. Use for operations improvement and compliance. |
| [sales-pipeline-forecasting](Business-Ops/sales-pipeline-forecasting/SKILL.md) | Forecasts pipeline coverage and revenue with stage probabilities, seasonality, and risk adjustments. Use for sales operations and planning. |
| [sop-generation](Business-Ops/sop-generation/SKILL.md) | Turns tribal knowledge into testable standard operating procedures with controls and revision history. Use for operations scaling and audits. |
| [vendor-evaluation](Business-Ops/vendor-evaluation/SKILL.md) | Scores vendors on requirements, risk, cost, support, and exit strategy with evidence. Use for procurement and renewal decisions. |

### Creative content — 6 skills

| Skill | What it does |
| --- | --- |
| [brand-voice-consistency](Creative-Content/brand-voice-consistency/SKILL.md) | Defines voice attributes and audits copy for consistent tone, terminology, and channel fit. Use for brand guidelines and content QA. |
| [long-form-content-outlining](Creative-Content/long-form-content-outlining/SKILL.md) | Plans research-backed outlines with audience, angle, section goals, and evidence needs. Use for articles, reports, and thought leadership. |
| [podcast-episode-planning](Creative-Content/podcast-episode-planning/SKILL.md) | Plans podcast episodes with audience, narrative arc, interview questions, and production notes. Use for interview shows and narrative series. |
| [seo-content-briefing](Creative-Content/seo-content-briefing/SKILL.md) | Builds search-intent briefs with entities, outlines, internal links, and quality checks. Use for editorial planning and content refreshes. |
| [technical-documentation-writing](Creative-Content/technical-documentation-writing/SKILL.md) | Writes task-based technical documentation with prerequisites, examples, verification, and troubleshooting. Use for APIs, tools, and runbooks. |
| [video-script-storyboarding](Creative-Content/video-script-storyboarding/SKILL.md) | Develops scripts, shot lists, and storyboards aligned to runtime, platform, and production constraints. Use for explainers, ads, and course videos. |

### Data and AI — 18 skills

| Skill | What it does |
| --- | --- |
| [analytics-experiment-design](Data-AI/analytics-experiment-design/SKILL.md) | Designs A/B and switchback experiments with power, randomization, guardrails, and valid analysis plans. Use for product and marketing measurement. |
| [causal-inference-analysis](Data-AI/causal-inference-analysis/SKILL.md) | Estimates treatment effects with DAGs, matching, regression adjustment, and sensitivity checks. Use for product experiments and policy evaluation. |
| [data-contract-enforcement](Data-AI/data-contract-enforcement/SKILL.md) | Defines producer and consumer data contracts and blocks breaking schema or semantic changes. Use for lakehouse and warehouse interface governance. |
| [data-lineage-tracking](Data-AI/data-lineage-tracking/SKILL.md) | Captures table and column lineage across pipelines and models, and uses it for impact analysis and incident response. Use for warehouse governance and debugging. |
| [data-quality-profiling](Data-AI/data-quality-profiling/SKILL.md) | Profiles completeness, uniqueness, validity, consistency, and drift before pipelines or models consume data. Use for onboarding datasets and monitoring production tables. |
| [dataset-annotation-qc](Data-AI/dataset-annotation-qc/SKILL.md) | Designs labeling guidelines and measures inter-annotator agreement, drift, and adjudication quality. Use for supervised datasets and human labeling programs. |
| [dbt-model-development](Data-AI/dbt-model-development/SKILL.md) | Builds dbt models, tests, documentation, and incremental strategies with clear staging and mart layers. Use for warehouse transformations and analytics engineering. |
| [embedding-index-management](Data-AI/embedding-index-management/SKILL.md) | Chooses, builds, and maintains vector indexes with recall, latency, cost, and refresh tradeoffs. Use for semantic search and RAG infrastructure. |
| [etl-pipeline-generation](Data-AI/etl-pipeline-generation/SKILL.md) | Generates idempotent extract-transform-load jobs with retries, lineage, checkpoints, and data tests. Use for ingesting APIs, files, and databases. |
| [feature-store-engineering](Data-AI/feature-store-engineering/SKILL.md) | Defines features, offline/online parity, point-in-time correctness, freshness, and ownership. Use for ML feature pipelines and training-serving consistency. |
| [ml-experiment-tracking](Data-AI/ml-experiment-tracking/SKILL.md) | Tracks runs, parameters, metrics, artifacts, and environments for reproducible model development. Use for research, model selection, and audit trails. |
| [ml-model-monitoring](Data-AI/ml-model-monitoring/SKILL.md) | Monitors production models for data drift, concept drift, performance decay, and bias, with alert thresholds and retraining triggers. Use for MLOps and model risk. |
| [model-card-generation](Data-AI/model-card-generation/SKILL.md) | Documents intended use, training data, metrics, limitations, ethical risks, and monitoring for a model. Use for release governance and stakeholder communication. |
| [model-evaluation-benchmarking](Data-AI/model-evaluation-benchmarking/SKILL.md) | Evaluates models with task metrics, slices, robustness checks, baselines, and uncertainty. Use for model selection and release decisions. |
| [streaming-pipeline-design](Data-AI/streaming-pipeline-design/SKILL.md) | Designs event schemas, delivery semantics, watermarks, state, and replay for streaming pipelines. Use for Kafka, Kinesis, and real-time analytics. |
| [synthetic-data-generation](Data-AI/synthetic-data-generation/SKILL.md) | Generates privacy-safe synthetic datasets with utility, fidelity, and leakage validation. Use for scarce or sensitive data and test fixtures. |
| [time-series-forecasting](Data-AI/time-series-forecasting/SKILL.md) | Builds backtested forecasts with seasonality, covariates, prediction intervals, and drift monitoring. Use for demand, capacity, and financial planning. |
| [warehouse-schema-design](Data-AI/warehouse-schema-design/SKILL.md) | Designs star schemas, grain, keys, partitioning, and clustering for analytical workloads. Use for new marts and warehouse modeling reviews. |

### Education — 21 skills

| Skill | What it does |
| --- | --- |
| [accessibility-format-conversion](Education/accessibility-format-conversion/SKILL.md) | Converts documents, slides, PDFs, and course materials into accessible formats with proper headings, reading order, alt text, table structure, captions, contrast, and tagged output that meets WCAG 2.2. Use for remediation, publishing, online courses, and public-sector accessibility compliance. |
| [adaptive-spaced-repetition-scheduling](Education/adaptive-spaced-repetition-scheduling/SKILL.md) | Schedules flashcard and retrieval practice with FSRS or SM-2, using difficulty, stability, and retrievability to set review dates under workload constraints. Use for vocabulary, certification prep, language learning, and any long-term retention system. |
| [automated-flashcard-synthesis](Education/automated-flashcard-synthesis/SKILL.md) | Converts source material into atomic, unambiguous flashcards with source citations, deduplication, and quality checks. Use for study decks, language learning, certification prep, and turning notes or documents into retrieval practice. |
| [bilingual-glossary-generation](Education/bilingual-glossary-generation/SKILL.md) | Builds consistent bilingual terminology glossaries with definitions, context, examples, and provenance. Use for bilingual curricula, translation, and language learning. |
| [classroom-discussion-facilitation](Education/classroom-discussion-facilitation/SKILL.md) | Plans discussion prompts, participation structures, and equitable talk moves for in-person or online classes. Use for seminar design and discussion coaching. |
| [curriculum-grounded-quiz-generation](Education/curriculum-grounded-quiz-generation/SKILL.md) | Generates quizzes and assessments anchored to curriculum standards, learning objectives, and source material, with coverage blueprints, cognitive-level targeting, distractor rationales, and answer validation. Use for formative assessment, exam drafting, practice sets, and standards alignment. |
| [differentiated-reading-level-adaptation](Education/differentiated-reading-level-adaptation/SKILL.md) | Adapts texts to a target reading level while preserving meaning, technical accuracy, and tone, using readability analysis, vocabulary support, syntax simplification, and fidelity checks. Use for differentiated instruction, ESL materials, accessibility, plain-language rewriting, and leveled reading sets. |
| [formative-assessment-design](Education/formative-assessment-design/SKILL.md) | Creates low-stakes checks that reveal misconceptions and inform the next instructional move. Use for lesson planning and responsive teaching. |
| [iep-accommodation-alignment](Education/iep-accommodation-alignment/SKILL.md) | Aligns lessons, materials, and assessments with IEP or 504 accommodations and records evidence of use. Use for special-education planning and compliance reviews. |
| [interactive-problem-hinting](Education/interactive-problem-hinting/SKILL.md) | Delivers just-in-time hints during practice problems using a graded hint ladder, error-aware triggering, and fading support, without leaking the answer. Use for tutoring systems, homework help, coding practice, and adaptive problem sets. |
| [language-proficiency-assessment](Education/language-proficiency-assessment/SKILL.md) | Scores speaking and writing against CEFR or ACTFL descriptors with evidence and actionable feedback. Use for placement, progress, and certification prep. |
| [longitudinal-mastery-tracking](Education/longitudinal-mastery-tracking/SKILL.md) | Tracks learner mastery over time with evidence, uncertainty, decay, and transfer checks, using Bayesian knowledge tracing or weighted mastery models. Use for personalized learning, progress reporting, intervention triggers, and program evaluation. |
| [prerequisite-knowledge-mapping](Education/prerequisite-knowledge-mapping/SKILL.md) | Builds a concept dependency graph from a curriculum, diagnoses a learner's mastered and missing prerequisites, and generates an ordered learning path. Use for course design, placement, personalized remediation, and sequencing instruction. |
| [project-based-learning-design](Education/project-based-learning-design/SKILL.md) | Designs project-based units with driving questions, milestones, scaffolds, rubrics, and authentic assessment. Use for PBL curriculum and capstone courses. |
| [rubric-aligned-essay-grading](Education/rubric-aligned-essay-grading/SKILL.md) | Grades essays and written work against an analytic rubric with evidence quotes, calibrated anchors, bias controls, moderation, and actionable feedback. Use for coursework, admissions, writing assessment, and any evaluation where scores must be defensible and consistent. |
| [socratic-tutoring-scaffolding](Education/socratic-tutoring-scaffolding/SKILL.md) | Tutors learners through calibrated Socratic questions and fading scaffolds instead of giving answers, adapting to evidence of understanding and frustration. Use for one-on-one tutoring, guided practice, conceptual explanations, and any learning interaction where the goal is durable understanding. |
| [student-feedback-synthesis](Education/student-feedback-synthesis/SKILL.md) | Clusters course and cohort feedback into themes, sentiment, and prioritized improvements with representative quotes. Use for course evaluation and program review. |
| [student-misconception-diagnosis](Education/student-misconception-diagnosis/SKILL.md) | Diagnoses the root misconception behind a learner's errors using error classification, probe questions, contrasting cases, and confidence checks, then prescribes targeted remediation. Use for tutoring, assessment review, error analysis, and personalized learning plans. |
| [study-plan-generation](Education/study-plan-generation/SKILL.md) | Creates realistic study plans from deadlines, prerequisites, available time, and retrieval practice. Use for exam prep and self-directed learning. |
| [syllabus-alignment-verification](Education/syllabus-alignment-verification/SKILL.md) | Verifies constructive alignment among learning outcomes, assessments, learning activities, and content, producing a coverage matrix and flagging gaps, over-assessment, and cognitive-level mismatches. Use for course design, accreditation review, curriculum audits, and syllabus revision. |
| [universal-design-for-learning](Education/universal-design-for-learning/SKILL.md) | Applies Universal Design for Learning principles to goals, materials, and assessments with multiple means of engagement, representation, and expression. Use for inclusive course design. |

### Engineering — 32 skills

| Skill | What it does |
| --- | --- |
| [abstract-syntax-tree-navigation](Engineering/abstract-syntax-tree-navigation/SKILL.md) | Parses and queries source code as syntax trees using tree-sitter, ast-grep, and language-native ASTs to find and transform precise code patterns without regex false positives. Use for codemods, call-graph exploration, lint rules, symbol search, and structural refactors across large codebases. |
| [api-contract-validation](Engineering/api-contract-validation/SKILL.md) | Validates OpenAPI, JSON Schema, GraphQL, and protobuf contracts, detects breaking changes against a baseline, runs consumer-driven contract tests, and checks examples, status codes, and error shapes. Use for API design review, versioning, SDK generation, and pre-merge compatibility gates. |
| [application-performance-profiling](Engineering/application-performance-profiling/SKILL.md) | Profiles CPU, memory, lock, and I/O hotspots, then verifies optimizations with repeatable benchmarks. Use for slow endpoints, jobs, and services. |
| [automated-pull-request-review](Engineering/automated-pull-request-review/SKILL.md) | Reviews pull request diffs with risk-based triage, inline findings, severity labels, and explicit approve or request-changes decisions, covering correctness, security, tests, performance, and compatibility. Use for automated code review, pre-merge gates, and consistent reviewer feedback. |
| [automated-refactoring-execution](Engineering/automated-refactoring-execution/SKILL.md) | Executes large-scale behavior-preserving refactors with characterization tests, codemods, incremental batches, and verification at every step. Use for renames, API migrations, module extraction, framework upgrades, and repetitive code transformations across many files. |
| [automated-unit-test-generation](Engineering/automated-unit-test-generation/SKILL.md) | Generates meaningful unit and property-based tests from code behavior and specifications, validates them with mutation testing, and avoids coverage theater. Use for legacy characterization, new feature tests, regression coverage, and improving an existing suite. |
| [build-cache-optimization](Engineering/build-cache-optimization/SKILL.md) | Finds cache misses and invalidations, then tunes the build graph, keys, and remote cache. Use for slow CI builds and developer feedback loops. |
| [ci-cd-failure-diagnosis](Engineering/ci-cd-failure-diagnosis/SKILL.md) | Diagnoses failed CI/CD runs by isolating the failing job and step, reading logs and artifacts, comparing against the last green run, reproducing locally, and classifying flaky, infrastructure, dependency, config, or code failures. Use for GitHub Actions, GitLab CI, Jenkins, CircleCI, and build pipeline triage. |
| [code-coverage-gap-analysis](Engineering/code-coverage-gap-analysis/SKILL.md) | Finds untested behavior and risk-weighted coverage gaps instead of chasing a single percentage. Use for test planning and release readiness. |
| [code-ownership-mapping](Engineering/code-ownership-mapping/SKILL.md) | Infers ownership from repository history and CODEOWNERS, and flags orphaned or overloaded areas. Use for review routing and maintenance planning. |
| [container-log-diagnostics](Engineering/container-log-diagnostics/SKILL.md) | Diagnoses container and Kubernetes failures from logs, events, exit codes, probes, and resource metrics, covering CrashLoopBackOff, OOMKilled, image pull errors, networking, and configuration issues. Use for incident triage, post-deployment failures, and container runtime debugging. |
| [database-query-optimization](Engineering/database-query-optimization/SKILL.md) | Diagnoses slow queries with execution plans, statistics, and indexes, then verifies improvement under load. Use for database performance and scaling work. |
| [database-schema-migration-generation](Engineering/database-schema-migration-generation/SKILL.md) | Generates backward-compatible, zero-downtime database migrations using expand-contract, online DDL, batched backfills, and tested rollback plans. Use for adding or changing columns, indexes, constraints, tables, and data types in production databases. |
| [dead-code-elimination](Engineering/dead-code-elimination/SKILL.md) | Identifies unused functions, exports, files, dependencies, and feature flags using static analysis, coverage, and entry-point reachability, then removes them safely with verification. Use for codebase cleanup, bundle reduction, dependency pruning, and pre-refactor hygiene. |
| [dependency-vulnerability-auditing](Engineering/dependency-vulnerability-auditing/SKILL.md) | Inventories direct and transitive dependencies, generates an SBOM, scans for known vulnerabilities and malware, prioritizes by reachability and exploitability, and verifies remediation. Use for supply-chain security, pre-release checks, container image audits, and recurring dependency hygiene. |
| [distributed-trace-analysis](Engineering/distributed-trace-analysis/SKILL.md) | Reconstructs request paths from traces, finds latency outliers, and attributes delay to services and spans. Use for microservice latency and error investigations. |
| [feature-flag-lifecycle-management](Engineering/feature-flag-lifecycle-management/SKILL.md) | Audits flags, plans staged rollouts, and removes stale flag code safely. Use for release management and flag debt reduction. |
| [flaky-test-detection](Engineering/flaky-test-detection/SKILL.md) | Identifies nondeterministic tests from reruns, timing, ordering, and environment evidence. Use for stabilizing CI and reducing false failures. |
| [git-bisect-regression-hunting](Engineering/git-bisect-regression-hunting/SKILL.md) | Finds the exact commit that introduced a regression using automated git bisect, a deterministic pass/fail script, skip handling, and verification of the first bad commit. Use when a test, build, or behavior broke somewhere in history and the cause is not obvious from the diff. |
| [incident-postmortem-generation](Engineering/incident-postmortem-generation/SKILL.md) | Produces blameless timelines, contributing factors, detection gaps, and owned action items from incident evidence. Use after outages and security or data incidents. |
| [infrastructure-as-code-drift-detection](Engineering/infrastructure-as-code-drift-detection/SKILL.md) | Detects and classifies differences between Terraform, OpenTofu, Pulumi, CloudFormation, or Kubernetes declarations and real cloud state, then reconciles safely. Use for drift audits, compliance evidence, post-incident checks, and scheduled infrastructure hygiene. |
| [legacy-code-migration-planning](Engineering/legacy-code-migration-planning/SKILL.md) | Plans incremental strangler migrations with parity tests, seams, cutover gates, and rollback. Use for framework upgrades and platform replacements. |
| [memory-leak-investigation](Engineering/memory-leak-investigation/SKILL.md) | Diagnoses leaks with heap snapshots, allocation trends, retention paths, and production-safe capture. Use for rising RSS, OOM kills, and long-lived services. |
| [monorepo-dependency-graphing](Engineering/monorepo-dependency-graphing/SKILL.md) | Maps package and target dependencies, detects cycles, and scopes affected builds and tests. Use for monorepo navigation, impact analysis, and CI optimization. |
| [mutation-testing-analysis](Engineering/mutation-testing-analysis/SKILL.md) | Measures test-suite strength with mutants, equivalent-mutant review, and prioritized surviving mutations. Use for assessing test quality beyond coverage. |
| [operational-runbook-generation](Engineering/operational-runbook-generation/SKILL.md) | Generates verified runbooks with preconditions, commands, rollback, verification, and escalation paths. Use for on-call operations and service handovers. |
| [release-notes-generation](Engineering/release-notes-generation/SKILL.md) | Builds user-facing release notes from commits, pull requests, and issue trackers with accurate categorization. Use for product releases and changelog maintenance. |
| [semantic-codebase-search](Engineering/semantic-codebase-search/SKILL.md) | Finds code by intent using hybrid lexical, structural, and embedding search, then returns file-and-line evidence with surrounding context. Use for onboarding, impact analysis, locating implementations, and answering "where is this handled?" across large or unfamiliar repositories. |
| [slo-error-budget-management](Engineering/slo-error-budget-management/SKILL.md) | Defines SLIs, SLOs, and error budgets, and turns burn rates into release and reliability actions. Use for SRE reviews, incident policy, and service ownership. |
| [static-code-analysis-remediation](Engineering/static-code-analysis-remediation/SKILL.md) | Runs and merges static analysis results, triages findings by exploitability and reachability, applies safe autofixes, verifies with tests, and manages suppressions with owners and expiry dates. Use for SAST remediation, lint cleanup, security findings, and code quality gates. |
| [test-data-fixture-management](Engineering/test-data-fixture-management/SKILL.md) | Designs deterministic, privacy-safe test data and fixtures with seeding, isolation, and refresh rules. Use for integration tests and unstable test environments. |
| [test-driven-verification-loop](Engineering/test-driven-verification-loop/SKILL.md) | Drives implementation through a strict red-green-refactor loop, writing a failing test first, confirming it fails for the right reason, implementing the minimum change, and verifying with targeted, full-suite, and mutation checks. Use for feature work, bug fixes, refactors, and any agent task where correctness must be proven rather than asserted. |

### Finance — 28 skills

| Skill | What it does |
| --- | --- |
| [anti-money-laundering-screening](Finance/anti-money-laundering-screening/SKILL.md) | Screens customers and counterparties against sanctions, PEP, and watchlist data with normalized names, aliases, identifiers, fuzzy scoring, tiered thresholds, disposition workflow, and audit evidence. Use for onboarding, periodic review, payment screening, and list-change remediation. |
| [automated-ledger-reconciliation](Finance/automated-ledger-reconciliation/SKILL.md) | Reconciles general ledger, bank, subledger, and payment-processor records with exact and fuzzy matching, tolerance rules, FX handling, exception classification, and adjusting journal entries. Use for month-end close, bank reconciliations, intercompany matching, processor settlement checks, and audit-ready reconciliation packs. |
| [automated-tax-document-parsing](Finance/automated-tax-document-parsing/SKILL.md) | Classifies and extracts fields from W-2, 1099, 1040, K-1, 1098, and related tax documents, validates arithmetic and tax-year consistency, masks sensitive identifiers, and routes low-confidence fields to review. Use for tax preparation, document intake, lender income verification, and accounting automation. |
| [budget-variance-analysis](Finance/budget-variance-analysis/SKILL.md) | Decomposes budget-versus-actual variances by volume, price, mix, and timing, and ranks material drivers. Use for monthly business reviews and reforecasting. |
| [capital-structure-optimization](Finance/capital-structure-optimization/SKILL.md) | Compares leverage, refinancing, and WACC scenarios under coverage and covenant constraints. Use for capital allocation and financing decisions. |
| [comparable-company-valuation](Finance/comparable-company-valuation/SKILL.md) | Builds defensible comparable-company sets, normalizes multiples, and explains premium and discount adjustments. Use for relative valuation, IPO pricing, and fairness checks. |
| [covenant-breach-monitoring](Finance/covenant-breach-monitoring/SKILL.md) | Extracts loan covenant definitions, computes financial ratios from ledger and management data, tracks headroom and cure periods, and alerts before a breach. Use for credit agreement monitoring, lender reporting, portfolio surveillance, and early-warning covenant analysis. |
| [credit-risk-scoring-pipeline](Finance/credit-risk-scoring-pipeline/SKILL.md) | Builds and validates probability-of-default scorecards and credit risk models, covering data assembly, WOE/IV, logistic or gradient-boosted models, calibration, discrimination, stability, cutoff selection, fairness review, and monitoring. Use for lending, trade credit, counterparty risk, and portfolio credit analytics. |
| [debt-schedule-waterfall](Finance/debt-schedule-waterfall/SKILL.md) | Builds amortization, interest, covenant, and cash-sweep schedules with period tie-outs and scenario switches. Use for leveraged finance and debt capacity analysis. |
| [deterministic-financial-modeling](Finance/deterministic-financial-modeling/SKILL.md) | Builds auditable financial models (DCF, LBO, budgets, scenario analysis) where every output traces to a sourced assumption and a visible formula, with balance-sheet checks and sensitivity tables. Use when creating or reviewing valuation models, financial projections, fundraising materials, or any spreadsheet where a wrong number is expensive. |
| [earnings-call-sentiment-extraction](Finance/earnings-call-sentiment-extraction/SKILL.md) | Extracts guidance changes, management tone, uncertainty, hedging, and Q&A dynamics from earnings call transcripts, with speaker-aware scoring and verbatim evidence. Use for equity research, event-driven monitoring, competitive intelligence, and tracking management credibility across quarters. |
| [fx-exposure-hedging-analysis](Finance/fx-exposure-hedging-analysis/SKILL.md) | Maps currency exposure, evaluates hedge ratios, and quantifies scenario P&L for forwards, options, and natural hedges. Use for treasury risk reviews and hedge policy design. |
| [invoice-to-po-matching](Finance/invoice-to-po-matching/SKILL.md) | Matches invoices to purchase orders, goods receipts, and contracts with line-level tolerance rules, unit conversion, duplicate detection, and exception routing. Use for accounts payable automation, procure-to-pay controls, three-way matching, and payment hold decisions. |
| [journal-entry-fraud-testing](Finance/journal-entry-fraud-testing/SKILL.md) | Tests journal entries for Benford, round-number, timing, unusual-pairing, and segregation-of-duties anomalies. Use for audit analytics and internal controls testing. |
| [lease-accounting-analysis](Finance/lease-accounting-analysis/SKILL.md) | Evaluates lease classification, right-of-use assets, liabilities, and remeasurement under ASC 842 and IFRS 16. Use for lease intake, journal entries, and disclosure support. |
| [liquidity-stress-testing](Finance/liquidity-stress-testing/SKILL.md) | Builds cash-flow ladders and stress scenarios, computes survival horizons and liquidity coverage, and identifies funding gaps and contingency actions. Use for treasury risk, bank liquidity reporting, corporate cash planning, fund liquidity, and reverse stress testing. |
| [live-market-data-retrieval](Finance/live-market-data-retrieval/SKILL.md) | Fetches current and historical market data from provider APIs with retries, rate-limit handling, timestamp and adjustment validation, staleness checks, and source lineage. Use for quotes, OHLCV bars, corporate actions, FX, and any workflow where prices must be current, correctly adjusted, and reproducible. |
| [merger-model-accretion-dilution](Finance/merger-model-accretion-dilution/SKILL.md) | Models pro forma EPS accretion or dilution, synergies, financing mix, and breakeven assumptions for a merger. Use for M&A screening and board materials. |
| [portfolio-rebalancing-calculation](Finance/portfolio-rebalancing-calculation/SKILL.md) | Computes cost- and tax-aware rebalancing trades from current holdings to target weights, respecting drift bands, minimum trade sizes, whole shares, restricted lists, cash, and lot selection. Use for wealth management, fund rebalancing, model portfolios, and periodic allocation reviews. |
| [private-equity-deal-screening](Finance/private-equity-deal-screening/SKILL.md) | Screens acquisition targets against investment thesis, financial quality, and value-creation levers. Use for sourcing, initial triage, and investment committee memos. |
| [sandboxed-spreadsheet-verification](Finance/sandboxed-spreadsheet-verification/SKILL.md) | Recalculates Excel and ODS workbooks in an isolated environment, inventories formulas, detects hardcodes, broken links, error cells, and balance failures, and reports every issue with a cell reference. Use when auditing a spreadsheet, validating a model before distribution, or checking that cached values match live formulas. |
| [sec-filing-extraction](Finance/sec-filing-extraction/SKILL.md) | Retrieves and extracts SEC filings and XBRL facts from EDGAR, including 10-K, 10-Q, 8-K, S-1, and proxy statements, with accession numbers, periods, units, and paragraph citations. Use for financial statement analysis, due diligence, filing monitoring, or any task requiring authoritative US public-company disclosures. |
| [thematic-regulatory-compliance-diffing](Finance/thematic-regulatory-compliance-diffing/SKILL.md) | Compares regulations, rules, and guidance across versions, jurisdictions, or regulators by obligation theme, then maps each change to policies, controls, owners, and effective dates. Use for compliance change management, regulatory gap analysis, policy updates, and multi-jurisdiction rule comparisons. |
| [three-statement-model-reconciliation](Finance/three-statement-model-reconciliation/SKILL.md) | Reconciles income statement, balance sheet, and cash flow statements with tie-outs, sign conventions, and circularity controls. Use for building or auditing integrated three-statement models. |
| [transaction-anomaly-flagging](Finance/transaction-anomaly-flagging/SKILL.md) | Detects unusual transactions with explainable rules and statistical models, ranks alerts by risk and cost, and feeds dispositions back into tuning. Use for fraud monitoring, payment risk, expense audit, accounting error detection, and transaction surveillance where analysts need reasons, not just scores. |
| [transfer-pricing-analysis](Finance/transfer-pricing-analysis/SKILL.md) | Builds and documents intercompany transfer-pricing policies with functional analysis, benchmarking, and margin checks. Use for tax compliance and audit defense. |
| [treasury-cash-positioning](Finance/treasury-cash-positioning/SKILL.md) | Consolidates bank balances, sweeps, and short-term investments into a daily cash position with available and restricted cash. Use for treasury operations and liquidity reporting. |
| [working-capital-forecasting](Finance/working-capital-forecasting/SKILL.md) | Forecasts accounts receivable, accounts payable, and inventory from DSO, DPO, and DIO drivers, and flags cash gaps. Use for cash planning and liquidity reviews. |

### Legal and compliance — 7 skills

| Skill | What it does |
| --- | --- |
| [ai-governance-policy-review](Legal-Compliance/ai-governance-policy-review/SKILL.md) | Assesses AI use cases against governance policies, risk tiers, disclosure, and human oversight requirements. Use for AI inventory and launch reviews. |
| [contract-clause-extraction](Legal-Compliance/contract-clause-extraction/SKILL.md) | Extracts clauses, parties, dates, obligations, and termination rights into a structured register. Use for contract intake and obligation tracking. |
| [contract-risk-review](Legal-Compliance/contract-risk-review/SKILL.md) | Flags unfavorable terms, missing protections, and negotiation priorities against a playbook. Use for vendor and customer contract review. |
| [data-processing-agreement-review](Legal-Compliance/data-processing-agreement-review/SKILL.md) | Reviews DPAs for controller and processor roles, subprocessors, transfer mechanisms, security terms, and breach notice. Use for vendor and privacy reviews. |
| [gdpr-data-subject-request](Legal-Compliance/gdpr-data-subject-request/SKILL.md) | Handles access, deletion, and portability requests with identity verification, deadlines, and audit evidence. Use for DSAR operations and privacy compliance. |
| [litigation-document-review](Legal-Compliance/litigation-document-review/SKILL.md) | Reviews document sets for relevance, privilege, chronology, and key evidence with citations. Use for e-discovery and case preparation. |
| [privacy-policy-gap-analysis](Legal-Compliance/privacy-policy-gap-analysis/SKILL.md) | Compares privacy notices and data practices to GDPR, CCPA, and internal policy requirements. Use for privacy program reviews and product launches. |

### Linux operations — 13 skills

| Skill | What it does |
| --- | --- |
| [bash-script-architect](Linux/bash-script-architect/SKILL.md) | Generates production-grade, POSIX-compliant or modern Bash scripts tailored to user-specified tasks, complete with strict error handling, CLI argument parsing, logging, and safety guards. Use for automation, system administration, DevOps, file processing, and cron or CI scripts. |
| [dotfiles-manager](Linux/dotfiles-manager/SKILL.md) | Manages, organizes, syntax-checks, and redacts secrets in a user's ~/.config and dotfiles directories at high speed. Use for XDG cleanup, dotfile audits, broken symlink repair, config validation, and pre-commit secret scans. |
| [linux-backup-restore-verification](Linux/linux-backup-restore-verification/SKILL.md) | Designs backups and proves restores with integrity checks, RPO/RTO targets, and retention policies. Use for disaster recovery and data protection reviews. |
| [linux-boot-failure-recovery](Linux/linux-boot-failure-recovery/SKILL.md) | Diagnoses boot failures across firmware, bootloader, initramfs, fstab, and systemd, and restores access safely. Use for unbootable hosts, emergency mode, and failed upgrades. |
| [linux-kernel-tuning](Linux/linux-kernel-tuning/SKILL.md) | Tunes sysctl, limits, I/O schedulers, and network buffers against measured workloads with rollback. Use for high-throughput servers and latency-sensitive services. |
| [linux-network-diagnostics](Linux/linux-network-diagnostics/SKILL.md) | Diagnoses Linux connectivity, DNS, routing, port, firewall, and packet-loss problems layer by layer using ip, ss, dig, curl, tcpdump, and nftables. Use for "cannot connect", intermittent timeouts, slow transfers, DNS failures, and service reachability checks. |
| [linux-package-management-repair](Linux/linux-package-management-repair/SKILL.md) | Repairs broken package databases, held packages, dependency conflicts, and interrupted upgrades. Use for apt, dnf, and pacman failures. |
| [linux-performance-triage](Linux/linux-performance-triage/SKILL.md) | Triages Linux CPU, memory, I/O, load, and contention problems using the USE method with uptime, vmstat, mpstat, pidstat, iostat, free, pressure stall information, and cgroup limits. Use for slow hosts, high load, OOM kills, latency spikes, and container throttling. |
| [linux-security-hardening](Linux/linux-security-hardening/SKILL.md) | Audits and hardens Linux hosts across accounts, sudo, SSH, file permissions, services, firewall, patching, and audit logging, with lockout-safe verification. Use for server baselines, CIS-style reviews, incident follow-up, and pre-production hardening. |
| [linux-storage-diagnostics](Linux/linux-storage-diagnostics/SKILL.md) | Diagnoses disk-full, inode-exhaustion, read-only-filesystem, I/O-latency, mount, and failing-disk problems using df, du, lsblk, lsof, smartctl, iostat, and journal logs. Use for "no space left", slow disks, failed mounts, and storage capacity incidents. |
| [linux-systemd-service-management](Linux/linux-systemd-service-management/SKILL.md) | Creates, audits, hardens, and troubleshoots systemd services and timers, including unit files, dependencies, restart policies, sandboxing, and journal logs. Use for running an application as a service, scheduling recurring jobs, diagnosing failed units, or converting scripts into managed daemons. |
| [linux-user-group-administration](Linux/linux-user-group-administration/SKILL.md) | Manages users, groups, sudo, SSH keys, and access reviews with lockout-safe verification. Use for onboarding, offboarding, and permission audits. |
| [selinux-apparmor-troubleshooting](Linux/selinux-apparmor-troubleshooting/SKILL.md) | Diagnoses SELinux and AppArmor denials with audit logs, policy modes, and targeted fixes. Use when a service works manually but fails under a confined profile. |

### Product design — 10 skills

| Skill | What it does |
| --- | --- |
| [customer-journey-mapping](Product-Design/customer-journey-mapping/SKILL.md) | Maps customer journeys across stages, channels, pain points, and moments of truth with evidence. Use for experience strategy and service design. |
| [design-critique-facilitation](Product-Design/design-critique-facilitation/SKILL.md) | Runs structured design critiques with criteria, evidence, and actionable feedback. Use for design reviews and portfolio feedback. |
| [design-system-audit](Product-Design/design-system-audit/SKILL.md) | Finds component drift, token inconsistencies, duplicated patterns, and accessibility gaps. Use for design-system health checks and migrations. |
| [jobs-to-be-done-analysis](Product-Design/jobs-to-be-done-analysis/SKILL.md) | Defines jobs, forces, and success criteria from customer evidence and competing solutions. Use for opportunity sizing and product positioning. |
| [product-metrics-instrumentation](Product-Design/product-metrics-instrumentation/SKILL.md) | Defines events, funnels, and guardrail metrics with a tracking plan and validation. Use for analytics implementation and experiment readiness. |
| [product-requirements-document](Product-Design/product-requirements-document/SKILL.md) | Writes scoped PRDs with users, problems, requirements, metrics, non-goals, and rollout notes. Use for feature planning and stakeholder alignment. |
| [usability-test-analysis](Product-Design/usability-test-analysis/SKILL.md) | Plans tasks and analyzes recordings, metrics, and quotes into prioritized usability findings. Use for moderated and unmoderated studies. |
| [user-research-synthesis](Product-Design/user-research-synthesis/SKILL.md) | Codes interviews and surveys into themes, segments, and prioritized insights with supporting quotes. Use for discovery synthesis and roadmap input. |
| [user-story-mapping](Product-Design/user-story-mapping/SKILL.md) | Maps user journeys to stories, releases, and acceptance criteria with dependency awareness. Use for backlog shaping and incremental delivery. |
| [ux-heuristic-evaluation](Product-Design/ux-heuristic-evaluation/SKILL.md) | Audits interfaces against usability heuristics with severity, evidence, and concrete fixes. Use for expert reviews before user testing. |

### Security — 14 skills

| Skill | What it does |
| --- | --- |
| [cloud-iam-policy-review](Security/cloud-iam-policy-review/SKILL.md) | Reviews IAM policies for wildcards, privilege escalation, cross-account trust, and least privilege. Use for AWS, GCP, and Azure access reviews. |
| [cloud-security-posture-review](Security/cloud-security-posture-review/SKILL.md) | Audits cloud accounts against CIS benchmarks and common misconfigurations with prioritized remediation. Use for cloud security assessments. |
| [container-image-hardening](Security/container-image-hardening/SKILL.md) | Reduces image attack surface with minimal bases, non-root users, dropped capabilities, and scan gates. Use for Dockerfile reviews and registry policy. |
| [identity-access-review](Security/identity-access-review/SKILL.md) | Runs periodic access reviews across applications, roles, and privileged accounts with attestation evidence. Use for IAM governance and audit readiness. |
| [penetration-test-reporting](Security/penetration-test-reporting/SKILL.md) | Structures authorized test findings with evidence, severity, reproduction, and remediation guidance. Use for pentest deliverables and retest tracking. |
| [phishing-email-analysis](Security/phishing-email-analysis/SKILL.md) | Analyzes headers, URLs, attachments, and indicators without executing payloads. Use for reported phishing and email gateway investigations. |
| [secrets-scanning-remediation](Security/secrets-scanning-remediation/SKILL.md) | Finds leaked credentials, contains exposure, and plans rotation without logging secret values. Use for repository, CI, and cloud secret hygiene. |
| [security-control-mapping](Security/security-control-mapping/SKILL.md) | Maps security controls to SOC 2, ISO 27001, or NIST frameworks and identifies evidence gaps. Use for audits and compliance readiness. |
| [security-incident-response](Security/security-incident-response/SKILL.md) | Runs containment, eradication, recovery, and evidence handling for security incidents with clear command. Use for suspected breaches and malware events. |
| [soc-alert-triage](Security/soc-alert-triage/SKILL.md) | Triages SIEM alerts with enrichment, severity, false-positive analysis, and escalation evidence. Use for SOC operations and incident intake. |
| [supply-chain-security-review](Security/supply-chain-security-review/SKILL.md) | Assesses dependencies, build provenance, signatures, and SBOMs for supply-chain risk. Use for vendor onboarding and build-system assurance. |
| [threat-intelligence-enrichment](Security/threat-intelligence-enrichment/SKILL.md) | Enriches indicators and incidents with reputation, infrastructure, and campaign context from trusted sources. Use for detection and response. |
| [threat-model-generation](Security/threat-model-generation/SKILL.md) | Builds STRIDE or data-flow threat models with assets, trust boundaries, threats, and mitigations. Use for design reviews and architecture risk assessments. |
| [vulnerability-triage](Security/vulnerability-triage/SKILL.md) | Prioritizes vulnerability findings by reachability, exploitability, exposure, and business impact. Use for scanner backlog reduction and patch planning. |

## Anatomy of a skill

```markdown
---
name: skill-name
description: One sentence on what it does and when to use it.
license: MIT
metadata:
  author: zenvada
  version: "1.0.0"
  domain: finance
---

# Skill Name

## Overview
## When to use
## Workflow
## Validation
## Gotchas
## Output contract
## Checklist
## Related skills
```

The `description` is the trigger: it should say both what the skill does and when an agent should load it. The body should contain commands, schemas, and thresholds that a capable model cannot guess on its own.

## Using a skill

Pick a skill directory for the task and install its whole folder in the client skills location below. Keep the folder name identical to the frontmatter `name`.

### Client setup

Clone this repository once, then run the commands below from the root of the project where you want the skill available. Set `SKILL` to a folder such as `Finance/deterministic-financial-modeling`. Copy the whole skill directory so any supporting files remain alongside `SKILL.md`.

```bash
git clone https://github.com/zenvavaday-cell/Steroid-Agent.git /tmp/Steroid-Agent
SKILL=Finance/deterministic-financial-modeling
```

| Client | Install location | Command |
| --- | --- | --- |
| [OpenCode](https://opencode.ai/docs/skills/) | Project: `.opencode/skills/` | `mkdir -p .opencode/skills && cp -R "/tmp/Steroid-Agent/$SKILL" .opencode/skills/` |
| [Claude Code](https://code.claude.com/docs/en/skills) | Project: `.claude/skills/` | `mkdir -p .claude/skills && cp -R "/tmp/Steroid-Agent/$SKILL" .claude/skills/` |
| [Codex](https://developers.openai.com/codex/skills/) | Project: `.agents/skills/` | `mkdir -p .agents/skills && cp -R "/tmp/Steroid-Agent/$SKILL" .agents/skills/` |
| [OpenClaw](https://docs.openclaw.ai/tools/skills) | Workspace: `skills/` | `mkdir -p skills && cp -R "/tmp/Steroid-Agent/$SKILL" skills/` |

OpenCode also supports user-wide skills in `~/.config/opencode/skills/`; Codex supports user-wide skills in `~/.agents/skills/`. OpenClaw can also load project Agent Skills from `.agents/skills/`. Restart or refresh the client if the skill does not appear, then invoke it by its skill name or give the agent a matching task.

Skills are composable. A financial model can call the spreadsheet verifier, the sandbox, and the citation checker; a workflow can pause for human approval and resume from a checkpoint.

## Validation

Run the repository validator before opening a pull request:

```bash
python3 scripts/validate_skills.py
```

It checks frontmatter, naming, description length, required sections, and the 500-line body limit. All 181 skills currently pass.

## Conventions

- One skill per directory; `SKILL.md` is the entry point.
- Directory name and frontmatter `name` must match.
- Names are lowercase kebab-case, at most 64 characters.
- Descriptions are single-line, 1–1024 characters, and state when to use the skill.
- Bodies stay under 500 lines and include concrete commands, validation gates, and gotchas.
- Reference related skills by directory name so a reader can navigate the repo.
- Changes that touch a skill should keep its checklist, output contract, and cross-references consistent.

## License

MIT. See [LICENSE](LICENSE).
