# FlutterGuard — Architecture Decision Records

## 1. Introduction

This document records important technical and architectural decisions made during the development of FlutterGuard.

Each decision includes its context, selected approach, alternatives, reasons, advantages, disadvantages, and implementation status.

Decisions may change based on implementation findings, performance benchmarks, security requirements, and developer feedback.

## 2. Decision Status

Each architecture decision uses one of the following statuses:

- Proposed: Under consideration.
- Accepted: Selected for implementation.
- Implemented: Successfully implemented.
- Deprecated: No longer recommended.
- Superseded: Replaced by another decision.

---

## ADR-001: Open-Source Licensing

Date: December 13, 2026

Status: Accepted

### Context

FlutterGuard aims to support individual developers, open-source contributors, and enterprise development teams.

### Alternatives

- MIT License.
- Apache License 2.0.
- GPL 3.0.
- AGPL 3.0.

### Decision

Use Apache License 2.0.

### Reasons

- Supports commercial usage.
- Supports modification and distribution.
- Encourages enterprise adoption.
- Provides an explicit patent license.
- Allows future commercial services around the open-source product.

### Trade-offs

- Third parties can commercially use and modify the published software without publishing their modifications.
- Required copyright and license notices must be preserved.

---

## ADR-002: Dart for the CLI and Core Engine

Date: December 13, 2026

Status: Accepted

### Context

FlutterGuard primarily analyzes Dart and Flutter application source code.

### Alternatives

- Dart.
- Python.
- JavaScript or TypeScript.
- Rust.

### Decision

Use Dart for the command-line interface and core source code analysis engine.

### Reasons

- Direct access to Dart Analyzer.
- Strong typing and null safety.
- Native compatibility with the Flutter ecosystem.
- Easy integration with Dart and Flutter testing tools.
- Support for cross-platform command-line applications.
- Distribution through the Dart package ecosystem.

### Advantages

- Reduced language integration complexity.
- Easier maintenance of source code analysis.
- Reusable Dart packages.
- Familiar development environment for Flutter developers.

### Trade-offs

- Fewer AI-specific libraries compared with Python.
- Some advanced AI functionality may require a separate service.

---

## ADR-003: AST-Based Source Code Analysis

Date: December 13, 2026

Status: Accepted

### Context

FlutterGuard needs to understand Dart source code structure, including functions, parameters, conditions, and dependencies.

### Alternatives

- Regular expression-based analysis.
- Manual string parsing.
- Custom Dart parser.
- Abstract Syntax Tree analysis using Dart Analyzer.

### Decision

Use Dart Analyzer to generate and traverse Abstract Syntax Trees.

### Reasons

- Provides structured source code information.
- Supports nested expressions and conditions.
- Reduces the need to implement a custom parser.
- Supports source code locations.
- Enables future dependency analysis.

### Advantages

- More reliable than regular expressions for structural analysis.
- Supports recursive tree traversal.
- Provides a foundation for business logic classification.

### Trade-offs

- Requires understanding Dart Analyzer APIs.
- Analyzer API changes may require maintenance.
- AST analysis alone cannot establish business requirements or resolve every runtime dependency.

---

## ADR-004: Python for the AI Context Engine

Date: December 13, 2026

Status: Accepted

### Context

FlutterGuard requires an independent component for context preparation, AI orchestration, and response validation.

### Alternatives

- Implement AI integration entirely in Dart.
- Python service.
- Node.js service.

### Decision

Use Python for the AI Context Engine.

### Reasons

- Strong AI engineering ecosystem.
- Availability of AI provider libraries.
- Support for retrieval and context processing.
- Support for structured data validation.
- Independent development of AI functionality.

### Advantages

- Easier integration with multiple AI providers.
- Future support for local language models.
- Future support for embeddings and semantic search.
- Independent scaling of AI functionality.

### Trade-offs

- Introduces a second programming language.
- Requires additional environment configuration.
- Adds communication and deployment complexity.

### Constraints

Python must not become a mandatory dependency for basic offline Dart source code analysis.

---

## ADR-005: FastAPI for the Python Service

Date: December 13, 2026

Status: Accepted

### Context

The Dart CLI requires a communication interface with the Python AI Context Engine.

### Alternatives

- FastAPI.
- Flask.
- Django REST Framework.
- Direct subprocess communication.

### Decision

Use FastAPI with Pydantic request and response models.

### Reasons

- Lightweight API development.
- Structured request validation.
- Automatic API documentation.
- Support for asynchronous operations.
- Clear API contracts.

### Advantages

- Simplifies communication between Dart and Python.
- Supports independent service testing.
- Enables future dashboard integration.

### Trade-offs

- Requires running a separate service.
- Introduces HTTP communication overhead.
- Requires authentication and additional security controls for remote deployment.

### Initial Implementation

Run the FastAPI service locally during Week 1.

Hosted deployment will be introduced only when required.

---

## ADR-006: REST and JSON Communication

Date: December 13, 2026

Status: Accepted

### Context

The Dart CLI and Python service need to exchange structured analysis data.

### Alternatives

- REST with JSON.
- GraphQL.
- gRPC.
- WebSockets.
- Standard input and output communication.

### Decision

Use REST APIs with JSON for initial communication.

### Reasons

- Simple implementation.
- Easy debugging.
- Broad language compatibility.
- Human-readable request and response formats.
- Suitable for request-response workflows.

### Trade-offs

- JSON introduces serialization overhead.
- REST is not ideal for every real-time communication requirement.

### Future Considerations

WebSockets or Server-Sent Events may be introduced for real-time dashboard updates.

---

## ADR-007: SHA-256 for Internal Content Hashing

Date: December 13, 2026

Status: Accepted

### Context

Repeated analysis of unchanged Dart files can introduce unnecessary processing and increase execution time.

### Alternatives

- File modification timestamps.
- MD5.
- SHA-1.
- SHA-256.
- xxHash.

### Decision

Use SHA-256 for internal file content hashing.

### Reasons

- Strong collision resistance.
- Deterministic content fingerprints.
- Suitable for file content comparison.
- Widely supported.
- Provides a foundation for content-based caching.

### Advantages

- Detects content changes independently of file timestamps.
- Supports incremental source code analysis.
- Reduces unnecessary reanalysis.

### Trade-offs

- Requires reading file contents.
- Introduces hashing computation overhead.
- Generally slower than non-cryptographic hashing algorithms.

### Complexity

- Hash generation: O(n), where n is the number of input bytes.
- HashMap lookup: O(1) on average.

### Cache Invalidation

Cached analysis must also be invalidated when relevant dependencies, analyzer versions, SDK versions, or analysis configurations change.

File hashing alone is not sufficient for complete cache correctness.

### Implementation Phase

Planned for Week 3.

---

## ADR-008: Git Repository Hash Algorithm

Date: December 13, 2026

Status: Accepted

### Context

The Git repository hash algorithm is independent of FlutterGuard's internal content hashing mechanism.

### Decision

Select SHA-1 for the GitHub repository and SHA-256 for FlutterGuard's internal file hashing.

### Reasons

- Maintain compatibility with established Git tooling.
- Reduce integration risks during initial development.
- Keep repository storage and internal analysis independent.

### Trade-offs

SHA-1 has known cryptographic collision weaknesses.

The repository hash algorithm must not be treated as an application security mechanism.

### Future Considerations

Evaluate migration to SHA-256 repositories if ecosystem compatibility and project requirements justify the change.

---

## ADR-009: Modular Monorepo Architecture

Date: December 13, 2026

Status: Accepted

### Context

FlutterGuard contains multiple components written in different programming languages.

### Alternatives

- Single tightly coupled application.
- Multiple independent repositories.
- Modular monorepo.

### Decision

Use a modular monorepo.

### Proposed Structure

- packages/: Dart core packages.
- tools/: Command-line applications.
- backend/: Python AI and backend services.
- dashboard/: Future web application.
- examples/: Demonstration applications.
- docs/: Project documentation.

### Reasons

- Centralized project management.
- Easier documentation maintenance.
- Shared development roadmap.
- Easier coordination between related components.
- Independent component testing.

### Trade-offs

- Repository complexity increases as the product grows.
- Requires clear dependency boundaries.
- CI/CD workflows may become more complex.

---

## ADR-010: Local-First Architecture

Date: December 13, 2026

Status: Accepted

### Context

FlutterGuard may process proprietary application source code and sensitive business logic.

### Alternatives

- Cloud-first processing.
- Fully offline processing.
- Local-first processing with optional cloud services.

### Decision

Use a local-first architecture with optional external services.

### Reasons

- Protect developer source code.
- Reduce unnecessary network dependency.
- Support offline source code analysis.
- Allow developers to control external data sharing.
- Reduce hosted infrastructure requirements.

### Advantages

- Improved privacy.
- Reduced network latency for local operations.
- Independent operation without a dashboard or AI provider.

### Trade-offs

- Local performance depends on the developer's machine.
- Cross-platform compatibility requires testing.
- Team synchronization requires additional infrastructure.

---

## ADR-011: Optional AI Integration

Date: December 13, 2026

Status: Accepted

### Context

AI can improve scenario discovery and code analysis but introduces additional cost, latency, privacy concerns, and unpredictable outputs.

### Alternatives

- AI-first verification.
- Completely deterministic verification.
- Deterministic core with optional AI assistance.

### Decision

Build a deterministic analysis core with optional AI assistance.

### Reasons

- Core functionality should remain available offline.
- AI-generated suggestions may be incorrect.
- Developers should control AI usage.
- Reduces unnecessary token consumption.
- Allows support for multiple AI providers.

### Trade-offs

- Requires maintaining separate deterministic and AI-assisted workflows.
- Some advanced suggestions may be unavailable without AI.

### Constraints

AI-generated suggestions must never be presented as verified business requirements.

---

## ADR-012: External AI Providers Instead of Training a Model

Date: December 13, 2026

Status: Accepted

### Context

FlutterGuard requires AI-assisted analysis without the infrastructure and expense of training a large language model.

### Alternatives

- Train a custom language model.
- Fine-tune an existing model.
- Integrate external generative AI APIs.
- Use existing local language models.

### Decision

Initially integrate one external generative AI API and develop a custom Python Context Engine around it.

### Reasons

- Reduces development complexity.
- Reduces infrastructure requirements.
- Enables faster experimentation.
- Allows focus on context engineering and AI evaluation.
- Supports future provider replacement.

### Trade-offs

- External API usage may incur costs.
- Provider availability affects AI functionality.
- External transmission introduces privacy considerations.
- AI responses may vary between requests.

### Future Considerations

Support additional providers and existing local models after the initial workflow is stable.

No custom model training is planned for the initial product.

---

## ADR-013: Developer-Confirmed Business Rules

Date: December 13, 2026

Status: Accepted

### Context

Source code can describe existing behavior but cannot independently establish whether that behavior is correct.

### Alternatives

- Assume current behavior is correct.
- Use AI to determine expected behavior.
- Require reliable business expectations.

### Decision

Use developer-confirmed expectations, existing trusted tests, or documented business requirements as verification references.

### Reasons

- Prevents incorrect assumptions.
- Supports intentional requirement changes.
- Provides meaningful regression testing.
- Maintains developer control.

### Trade-offs

- Requires developer involvement.
- Confirmation may take additional time.
- Approved expectations must be maintained as requirements evolve.

### Constraints

Unresolved or unsupported scenarios must be reported as unverified.

---

## ADR-014: Reuse Existing Testing Frameworks

Date: December 13, 2026

Status: Accepted

### Context

Flutter already provides established tools for unit, widget, and integration testing.

### Alternatives

- Build a custom testing framework.
- Reuse existing testing frameworks.
- Implement a complete independent test execution engine.

### Decision

Reuse existing Dart and Flutter testing tools.

### Planned Libraries

- test.
- flutter_test.
- bloc_test.
- mocktail.
- integration_test.

### Reasons

- Avoids reinventing existing functionality.
- Supports familiar developer workflows.
- Improves ecosystem compatibility.
- Reduces maintenance requirements.

### Trade-offs

- Depends on external testing framework behavior.
- Package updates may introduce compatibility issues.

---

## ADR-015: Graph-Based Dependency Analysis

Date: December 13, 2026

Status: Proposed

### Context

Changes to one function may affect multiple dependent functions, classes, and application layers.

### Alternatives

- Reanalyze every source file.
- Use simple import tracking.
- Build dependency and reverse-dependency graphs.

### Decision

Use directed graphs to represent statically resolvable source code dependencies.

### Proposed Algorithms

- Breadth-first search.
- Depth-first search.
- Cycle detection.
- Reverse-dependency traversal.

### Proposed Data Structures

- Adjacency lists.
- HashMaps.
- Sets.
- Queues.

### Complexity

BFS and DFS traversal using adjacency lists typically requires O(V + E) time, where V represents nodes and E represents edges.

### Advantages

- Supports dependency impact analysis.
- Reduces unnecessary processing.
- Provides meaningful relationships between application components.

### Trade-offs

- Static dependency resolution is incomplete for some runtime behavior.
- Graph construction and maintenance introduce processing overhead.
- Dependency injection and dynamic dispatch may require additional handling.

### Implementation Phase

Planned for Week 5.

---

## ADR-016: Local Persistent Storage

Date: December 13, 2026

Status: Proposed

### Context

FlutterGuard needs to preserve analysis metadata, file hashes, approved business rules, and expected results.

### Alternatives

- JSON files.
- SQLite.
- Hive.
- PostgreSQL.

### Decision

Use simple structured files for early prototypes where sufficient.

Evaluate SQLite when persistent querying, indexing, transactions, and rule history are required.

### Reasons

- Minimal infrastructure requirements.
- Supports local-first operation.
- SQLite provides structured queries and transactional storage.
- Allows future data model evolution.

### Trade-offs

- Local storage does not automatically support distributed collaboration.
- Schema migrations may be required.
- Backup and recovery strategies must be considered.

### Future Considerations

PostgreSQL may be used for optional hosted team services.

---

## ADR-017: Rule-Based Scenario Generation

Date: December 13, 2026

Status: Proposed

### Context

FlutterGuard needs to generate potential test scenarios without requiring AI.

### Alternatives

- AI-only scenario generation.
- Manual scenario creation.
- Deterministic rule-based generation.
- Hybrid scenario generation.

### Decision

Implement deterministic scenario generation with optional AI-assisted suggestions.

### Proposed Techniques

- Boundary value analysis.
- Equivalence partitioning.
- Boolean combinations.
- Backtracking.
- Decision tables.
- Duplicate detection.

### Advantages

- Supports offline operation.
- Provides reproducible results.
- Reduces AI dependency.

### Trade-offs

- Complex conditions may generate excessive combinations.
- Some generated scenarios may be infeasible.
- Developers must confirm expected outcomes.

### Constraints

Introduce scenario limits and report unsupported conditions.

---

## ADR-018: Secure API Key Management

Date: December 13, 2026

Status: Accepted

### Context

FlutterGuard requires credentials when communicating with external AI providers.

### Decision

Load API keys from environment variables during local development.

### Security Requirements

- Never hardcode API keys.
- Never commit API keys to Git.
- Exclude local environment files from version control.
- Never include credentials in analysis reports.
- Prevent credentials from appearing in application logs.
- Require permission before external source code transmission.
- Redact sensitive information from AI requests.

### Future Considerations

Use operating system credential storage or a dedicated secrets management solution when appropriate.

Hosted services must encrypt stored credentials and enforce authorization.

---

## ADR-019: Incremental Development Strategy

Date: December 13, 2026

Status: Accepted

### Context

FlutterGuard has a broad product vision involving source code analysis, AI, testing, backend development, and a dashboard.

Attempting to implement all components simultaneously would increase development complexity and delay usable releases.

### Decision

Develop FlutterGuard incrementally through small, independently testable milestones.

### First Milestone

- Basic Dart CLI.
- Single-file AST extraction.
- Structured analysis data.
- Basic Python FastAPI service.
- One optional AI provider.
- Structured scenario suggestions.

### Deferred Functionality

- Full-project dependency analysis.
- Persistent business rule management.
- Automated regression execution.
- Hosted infrastructure.
- Web dashboard.
- Advanced retrieval systems.

### Reasons

- Reduces scope creep.
- Provides early working functionality.
- Supports continuous learning.
- Allows technical assumptions to be tested.
- Enables architecture improvements based on evidence.

---

## ADR-020: Data Structure and Algorithm Selection

Date: December 13, 2026

Status: Accepted

### Context

FlutterGuard provides an opportunity to learn and apply data structures and algorithms through real-world development.

### Decision

Select algorithms based on actual product requirements, correctness, readability, and computational complexity.

### Planned Applications

| Data Structure or Algorithm | Application |
|---|---|
| Lists | Store extracted functions and scenarios |
| HashMaps | Identifier and rule lookup |
| Sets | Duplicate detection |
| Stacks | Nested structure traversal |
| Queues | Pending verification tasks |
| Trees | AST representation and traversal |
| Graphs | Source dependency relationships |
| BFS and DFS | Dependency impact analysis |
| Backtracking | Candidate scenario generation |
| Priority queues | Risk-based task prioritization when required |
| SHA-256 | File content hashing |

### Constraints

Do not introduce algorithms solely to increase the number of DSA topics covered by the project.

Measure performance before introducing unnecessary optimization.

---

## ADR-021: Documentation and Progress Tracking

Date: December 13, 2026

Status: Accepted

### Context

FlutterGuard is a long-term project with evolving technical requirements and learning objectives.

### Decision

Maintain project documentation alongside source code in the GitHub repository.

### Documentation Files

- PROBLEM_STATEMENT.md.
- REQUIREMENTS.md.
- ARCHITECTURE.md.
- ROADMAP.md.
- DECISIONS.md.
- PROGRESS.md.

### Reasons

- Preserve technical context.
- Record architectural reasoning.
- Support future contributors.
- Maintain development continuity.
- Support technical interview preparation.
- Track implementation and learning progress.

### Requirements

Update development progress at the end of each development session.

Record new architecture decisions when significant technical changes are introduced.

Do not mark features as implemented until their functionality has been verified.

---

## 3. Decision Summary

| ADR | Decision | Status |
|---|---|---|
| ADR-001 | Apache License 2.0 | Accepted |
| ADR-002 | Dart CLI and core engine | Accepted |
| ADR-003 | AST-based analysis | Accepted |
| ADR-004 | Python AI Context Engine | Accepted |
| ADR-005 | FastAPI and Pydantic | Accepted |
| ADR-006 | REST and JSON | Accepted |
| ADR-007 | Internal SHA-256 hashing | Accepted |
| ADR-008 | Git repository SHA-1 | Accepted |
| ADR-009 | Modular monorepo | Accepted |
| ADR-010 | Local-first architecture | Accepted |
| ADR-011 | Optional AI integration | Accepted |
| ADR-012 | External AI providers | Accepted |
| ADR-013 | Developer-confirmed rules | Accepted |
| ADR-014 | Existing testing frameworks | Accepted |
| ADR-015 | Graph-based dependency analysis | Proposed |
| ADR-016 | Local persistent storage | Proposed |
| ADR-017 | Rule-based scenario generation | Proposed |
| ADR-018 | Secure API key management | Accepted |
| ADR-019 | Incremental development | Accepted |
| ADR-020 | Requirement-driven DSA selection | Accepted |
| ADR-021 | Documentation and progress tracking | Accepted |

## 4. Template for Future Decisions

### ADR-XXX: Decision Title

Date:

Status: Proposed

### Context

Describe the problem or requirement.

### Alternatives

Describe the available technical approaches.

### Decision

Describe the selected approach.

### Reasons

Explain why this approach was selected.

### Advantages

Describe the expected benefits.

### Trade-offs

Describe disadvantages, risks, and limitations.

### Implementation Phase

Specify the planned implementation milestone.

### References

Include relevant documentation, benchmarks, or technical resources.

---

## 5. Document Information

- Project: FlutterGuard
- Document version: 0.1.0
- Created: December 13, 2026
- Initial decision records: 21
- Status: Initial architecture planning
- License: Apache License 2.0

Accepted decisions represent selected technical approaches, not completed implementations. Proposed decisions require further evaluation before implementation.