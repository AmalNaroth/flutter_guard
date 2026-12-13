# FlutterGuard — System Architecture

## 1. Introduction

FlutterGuard follows a modular, extensible, and local-first architecture designed to help Flutter developers analyze source code, identify potential business logic issues, generate test scenarios, and detect regressions.

The system combines deterministic source code analysis with optional AI-assisted capabilities.

Core functionality must remain independent of external AI services.

## 2. Architecture Principles

- Separation of concerns.
- Modular architecture.
- Local-first processing.
- Optional AI integration.
- Developer-controlled verification.
- Security and privacy by design.
- Efficient data processing.
- Independent component testing.
- Extensibility and maintainability.
- Reuse of existing testing frameworks.

## 3. High-Level System Architecture

```mermaid
flowchart TD
    A[Flutter Developer] --> B[FlutterGuard CLI]

    B --> C[Dart Analysis Engine]
    C --> D[AST Extractor]
    D --> E[Business Logic Analyzer]

    E --> F[Dependency Analyzer]
    E --> G[Scenario Generator]

    F --> H[Context Builder]
    G --> H

    H --> I[Developer Confirmation]
    I --> J[Business Rule Storage]

    H --> K[Optional Python AI Service]
    K <--> L[Generative AI Provider]
    K --> I

    J --> M[Test Generator]
    M --> N[Local Test Runner]
    N --> O[Regression Analyzer]
    O --> P[Report Generator]

    P --> B
    P -. Optional Sync .-> Q[Web Dashboard]
```

This diagram represents the planned complete product architecture. Not all components are included in the initial development milestone.

## 4. Architecture Components

### 4.1 FlutterGuard CLI

Technology: Dart

Responsibilities:

- Accept developer commands.
- Detect Flutter and Dart projects.
- Manage project configuration.
- Coordinate source code analysis.
- Display test scenario suggestions.
- Collect developer confirmations.
- Execute approved workflows.
- Display analysis and testing reports.
- Handle errors and exit codes.

Proposed commands:

| Command | Responsibility |
|---|---|
| `flutter_guard init` | Initialize project configuration |
| `flutter_guard scan` | Analyze project source code |
| `flutter_guard verify` | Verify selected or changed business logic |
| `flutter_guard generate` | Generate proposed test scenarios or tests |
| `flutter_guard test` | Execute existing tests |
| `flutter_guard report` | Display analysis and testing reports |
| `flutter_guard connect` | Connect to the optional dashboard |
| `flutter_guard doctor` | Validate the development environment |

These commands are proposed interfaces and may change during implementation.

### 4.2 Dart Source Code Analysis Engine

Technology: Dart and Dart Analyzer

Responsibilities:

- Read Dart source files.
- Parse source code into an Abstract Syntax Tree (AST).
- Extract classes and functions.
- Extract methods and parameters.
- Identify conditional statements.
- Identify return expressions.
- Extract function calls.
- Identify imports and references.
- Collect source file locations.
- Report parsing and analysis errors.

The analyzer provides structured information about source code. It does not independently understand business requirements.

### 4.3 Source Code Change Detection Engine

Technology: Git and SHA-256

Responsibilities:

- Detect newly created files.
- Detect modified files.
- Detect deleted files.
- Compare Git changes.
- Generate SHA-256 content hashes.
- Compare current and previous file hashes.
- Identify files requiring reanalysis.
- Invalidate outdated analysis results.

Proposed workflow:

```mermaid
flowchart TD
    A[Source File] --> B[Generate SHA-256 Hash]
    B --> C[Compare with Stored Hash]
    C --> D{Content Changed?}
    D -->|Yes| E[Reanalyze File]
    D -->|No| F{Dependencies or Configuration Changed?}
    F -->|Yes| E
    F -->|No| G[Reuse Cached Analysis]
    E --> H[Update Analysis Cache]
```

Git-based change detection and content hashing are separate mechanisms.

Git helps identify repository changes, while SHA-256 helps identify changes to file contents and support caching.

### 4.4 Business Logic Analyzer

Technology: Dart and configurable analysis rules

Responsibilities:

- Identify potential business logic.
- Detect validation conditions.
- Identify calculations.
- Identify eligibility rules.
- Identify state-dependent decisions.
- Identify boundary conditions.
- Detect potentially relevant exception handling.
- Separate potential business logic from presentation and infrastructure code.
- Allow developers to manually identify business-critical functions.

Classification approaches:

- AST-based analysis.
- Configurable identification rules.
- Function and class naming patterns.
- Directory-based classification.
- Dependency relationships.
- Developer annotations.
- Optional AI-assisted classification.

Business logic classification is heuristic. Uncertain results must be marked for developer review.

### 4.5 Dependency Analysis Engine

Technology: Dart and graph algorithms

Responsibilities:

- Identify relationships between source files.
- Identify relationships between functions and classes.
- Build dependency and reverse-dependency graphs.
- Identify potentially affected components.
- Traverse dependencies efficiently.
- Detect circular dependencies.
- Report unresolved dependencies.

Example application architecture:

```mermaid
flowchart TD
    A[Attendance Screen] --> B[Attendance BLoC]
    B --> C[Punch In Use Case]
    C --> D[Attendance Repository]
    C --> E[Location Validator]
    C --> F[Leave Validator]
    D --> G[Attendance API]
```

If the Leave Validator changes, FlutterGuard can traverse known reverse dependencies to identify the potentially affected use case, BLoC, and screen.

Static analysis may not resolve every runtime dependency, dynamic invocation, or dependency injection configuration.

### 4.6 Scenario Generation Engine

Technology: Dart

Responsibilities:

- Generate candidate input scenarios.
- Identify boundary values.
- Generate boolean condition combinations.
- Identify null and empty input cases.
- Generate invalid input cases.
- Identify possible exception scenarios.
- Remove duplicate scenarios.
- Prioritize important scenarios.
- Limit excessive scenario combinations.

Proposed techniques:

- Rule-based scenario generation.
- Boundary value analysis.
- Decision tables.
- Backtracking.
- Equivalence partitioning.
- Optional AI-assisted scenario suggestions.

Generated scenarios are candidates for verification, not automatically confirmed business requirements.

### 4.7 Developer Confirmation Engine

Responsibilities:

- Present generated scenarios.
- Display relevant source code information.
- Display previously approved expectations.
- Allow developers to confirm expected behavior.
- Allow developers to provide custom expected results.
- Allow developers to skip uncertain scenarios.
- Store approved business rules.
- Track changes to approved expectations.

Example:

An employee attempts to punch in while on approved leave.

FlutterGuard presents the proposed scenario and asks the developer to confirm whether the operation should be allowed or rejected.

The confirmed expectation can later be used to generate a regression test.

### 4.8 Business Rule Storage

Initial technology: SQLite or local structured files.

Future hosted storage: PostgreSQL.

Responsibilities:

- Store approved business rules.
- Store test scenario definitions.
- Store expected results.
- Store source file hashes.
- Store analysis metadata.
- Maintain rule versions.
- Maintain approval history.
- Retrieve relevant previous expectations.

Each approved rule should include:

- Unique rule identifier.
- Project identifier.
- Related function identifier.
- Input scenario.
- Expected result.
- Approval status.
- Rule version.
- Source code reference.
- Creation and modification timestamps.

## 5. AI Context Engine

Technology:

- Python.
- FastAPI.
- Pydantic.
- External generative AI APIs.

The AI Context Engine is an independent service responsible for preparing relevant information and managing optional AI-assisted analysis.

FlutterGuard will not train its own large language model during the initial development phases.

### 5.1 Responsibilities

- Receive selected source code context.
- Validate incoming requests.
- Identify relevant information.
- Retrieve approved business rules where available.
- Retrieve relevant existing test cases.
- Filter unnecessary context.
- Identify and redact sensitive information.
- Build structured prompts.
- Communicate with AI providers.
- Parse structured responses.
- Validate response formats.
- Return scenario suggestions to the CLI.

### 5.2 AI Processing Workflow

```mermaid
flowchart TD
    A[Dart Analysis Result] --> B[Context Selection]
    B --> C[Retrieve Relevant Rules and Tests]
    C --> D[Context Filtering]
    D --> E[Secret Redaction and Permission Check]
    E --> F[Prompt Builder]
    F --> G[AI Provider Adapter]
    G <--> H[External AI API]
    G --> I[Response Parser]
    I --> J[Schema Validator]
    J --> K[Scenario Suggestions]
    K --> L[FlutterGuard CLI]
```

### 5.3 AI Provider Abstraction

The system should provide a common interface for AI providers.

Planned providers may include:

- OpenAI.
- Anthropic Claude.
- Google Gemini.
- Local language models.

Only one external AI provider will be integrated during Week 1.

Additional providers will be introduced after the initial workflow is stable.

### 5.4 Context Retrieval Strategy

Initial implementation:

- Keyword matching.
- Function identifier matching.
- Source code metadata filtering.
- Retrieval of relevant approved rules.

Future improvements:

- Retrieval-Augmented Generation (RAG).
- Semantic search.
- Embeddings.
- Vector search.
- Dependency-aware context retrieval.

Advanced retrieval techniques should only be introduced when they provide measurable improvements.

### 5.5 AI Safety Rules

- AI integration must be optional.
- AI responses must be treated as suggestions.
- Source code must not be uploaded without permission.
- API keys must never appear in source code or logs.
- AI-generated code must be validated.
- The backend must not execute arbitrary application code.
- Developer approval is required before writing generated tests.
- Structured response validation does not establish business correctness.

## 6. Testing and Regression Architecture

### 6.1 Test Generation Engine

Responsibilities:

- Convert approved scenarios into test cases.
- Generate expected assertions.
- Support mocks and fixtures.
- Reuse existing testing frameworks.
- Validate generated Dart syntax.
- Request developer approval before writing files.

Planned testing libraries:

- `test`
- `flutter_test`
- `bloc_test`
- `mocktail`
- `integration_test`

### 6.2 Local Test Execution Engine

Responsibilities:

- Execute supported tests locally.
- Capture execution results.
- Collect passed and failed test counts.
- Collect skipped test counts.
- Capture execution duration.
- Capture error messages and stack traces.
- Collect coverage reports where supported.

Tests must use controlled environments and avoid unintended production API or database operations.

### 6.3 Regression Analysis Engine

Responsibilities:

- Compare actual behavior with approved expectations.
- Identify unexpected behavior.
- Compare previous and current test results.
- Identify potentially affected business rules.
- Distinguish confirmed regressions from suspected issues.
- Report unsupported and unverified scenarios.

```mermaid
flowchart TD
    A[Approved Business Rule] --> B[Generate Regression Test]
    B --> C[Execute Test Locally]
    C --> D{Execution Result}
    D -->|Expectation Matched| E[Passed]
    D -->|Expectation Not Matched| F[Potential Regression]
    D -->|Unable to Verify| G[Unverified]
    F --> H[Developer Review]
    H --> I[Fix Code or Approve Requirement Change]
```

A passing test verifies only the behavior covered by that test.

## 7. Web Dashboard Architecture

Planned technology:

- Next.js.
- TypeScript.
- Tailwind CSS.
- REST APIs.
- PostgreSQL.

The dashboard will be an optional interface for managing FlutterGuard projects and viewing analysis results.

Responsibilities:

- User authentication.
- Project management.
- Analysis history.
- Business rule management.
- Scenario review.
- Test execution reports.
- Regression reports.
- Coverage reports.
- AI provider configuration.
- AI usage monitoring.

The dashboard must not be required for local source code analysis or test execution.

Remote commands must require an authorized connection to the local CLI.

## 8. Communication Architecture

### 8.1 CLI to Python Service

Protocol: REST API

Data format: JSON

Proposed endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Check service availability |
| POST | `/api/v1/scenarios/suggest` | Generate scenario suggestions |
| POST | `/api/v1/analysis/explain` | Explain potential analysis issues |
| POST | `/api/v1/tests/generate` | Generate proposed test cases |
| POST | `/api/v1/failures/analyze` | Analyze test failures |

Only the health and scenario suggestion endpoints are required for the initial prototype.

### 8.2 Example Request

```json
{
  "function_name": "canPunchIn",
  "source_code": "bool canPunchIn(bool onLeave) => !onLeave;",
  "parameters": [
    {
      "name": "onLeave",
      "type": "bool"
    }
  ],
  "business_rules": [
    "Employees cannot punch in during approved leave."
  ]
}
```

### 8.3 Example Response

```json
{
  "function_name": "canPunchIn",
  "status": "suggested",
  "scenarios": [
    {
      "description": "Employee has approved leave",
      "inputs": {
        "onLeave": true
      },
      "proposed_expected_result": false,
      "requires_confirmation": true
    },
    {
      "description": "Employee does not have approved leave",
      "inputs": {
        "onLeave": false
      },
      "proposed_expected_result": true,
      "requires_confirmation": true
    }
  ]
}
```

These examples define a proposed communication contract. They are not actual execution results.

## 9. Data Structures and Algorithms

FlutterGuard will use appropriate data structures and algorithms based on actual engineering requirements.

| Concept | Application |
|---|---|
| Lists | Store functions, scenarios and analysis results |
| HashMaps | Fast lookup of functions, rules and file hashes |
| Sets | Remove duplicates and track visited nodes |
| Stacks | Iterative AST and dependency traversal |
| Queues | Manage pending questions and execution jobs |
| Trees | Represent and traverse Dart AST structures |
| Graphs | Represent source code dependencies |
| BFS | Traverse affected dependencies by distance |
| DFS | Traverse ASTs and dependency relationships |
| Recursion | Process nested source code structures |
| Backtracking | Generate candidate scenario combinations |
| Priority queues | Prioritize important analysis tasks |
| Sorting | Organize and prioritize analysis results |
| SHA-256 | Generate source file content hashes |
| Caching | Reuse valid previous analysis results |

Algorithms must be selected based on correctness, complexity, and actual project needs.

Unnecessary algorithms should not be introduced solely for learning purposes.

## 10. Project Repository Structure

```text
flutter_guard/
├── packages/
│   └── flutter_guard_core/
│       ├── lib/
│       │   ├── src/
│       │   │   ├── analyzer/
│       │   │   ├── ast/
│       │   │   ├── hashing/
│       │   │   ├── dependency/
│       │   │   ├── rules/
│       │   │   ├── scenarios/
│       │   │   ├── models/
│       │   │   ├── storage/
│       │   │   └── reporting/
│       │   └── flutter_guard_core.dart
│       ├── test/
│       └── pubspec.yaml
│
├── tools/
│   └── flutter_guard_cli/
│       ├── bin/
│       ├── lib/
│       │   └── src/
│       │       ├── commands/
│       │       ├── services/
│       │       └── output/
│       ├── test/
│       └── pubspec.yaml
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── api/
│   │   ├── ai/
│   │   ├── providers/
│   │   ├── context/
│   │   ├── schemas/
│   │   ├── services/
│   │   └── core/
│   ├── tests/
│   └── requirements.txt
│
├── dashboard/
├── examples/
├── docs/
│   ├── PROBLEM_STATEMENT.md
│   ├── REQUIREMENTS.md
│   ├── ARCHITECTURE.md
│   ├── ROADMAP.md
│   ├── DECISIONS.md
│   └── PROGRESS.md
│
├── .github/
│   └── workflows/
├── .gitignore
├── LICENSE
└── README.md
```

This is the proposed long-term repository structure. Directories and packages will be created incrementally as their functionality is implemented.

## 11. Technology Stack

| Technology | Purpose |
|---|---|
| Dart | CLI and core analysis engine |
| Flutter | Example applications and testing |
| Dart Analyzer | AST and static source code analysis |
| Git | Version control and change detection |
| SHA-256 | Content hashing and cache invalidation support |
| Python | AI context engine |
| FastAPI | Backend REST APIs |
| Pydantic | Request and response validation |
| SQLite | Proposed local persistent storage |
| PostgreSQL | Future hosted application data |
| Redis | Future caching and job management if required |
| Next.js | Future web dashboard |
| TypeScript | Dashboard development |
| Tailwind CSS | Dashboard styling |
| Docker | Future deployment infrastructure |
| GitHub Actions | Automated testing and CI/CD |

## 12. Security Architecture

FlutterGuard must follow security and privacy principles throughout development.

- Store API keys securely.
- Exclude secrets from Git repositories.
- Validate incoming requests.
- Validate AI-generated responses.
- Require permission before transmitting source code.
- Support configurable source code exclusions.
- Use encrypted communication for remote APIs.
- Prevent unauthorized project access.
- Avoid unnecessary source code storage.
- Execute application tests locally.
- Prevent automatic overwriting of developer files.
- Maintain clear separation between suggestions and verified results.

## 13. Performance and Scalability

Planned optimization strategies:

- Incremental source code analysis.
- SHA-256-based file change detection.
- Dependency-aware cache invalidation.
- Efficient HashMap and Set lookups.
- Dependency graph traversal.
- Duplicate scenario removal.
- Controlled scenario generation.
- Context filtering to reduce AI token usage.
- Optional parallel processing.
- Independent backend scaling.

Performance targets will be established using actual benchmarks.

Concurrency, distributed caching, and background job infrastructure will only be introduced when required.

## 14. Week 1 Architecture

Week 1 focuses on a minimal working prototype.

```mermaid
flowchart TD
    A[Single Dart File] --> B[Dart CLI]
    B --> C[Dart Analyzer]
    C --> D[Extract Functions and Conditions]
    D --> E[Structured Context]
    E --> F[Python FastAPI Service]
    F --> G[Prompt Builder]
    G <--> H[One AI Provider]
    G --> I[Response Validation]
    I --> J[Display Suggested Scenarios in CLI]
```

### Week 1 Components

- Basic Dart CLI.
- Single-file AST parser.
- Function and parameter extractor.
- Conditional statement extractor.
- Structured analysis models.
- Python FastAPI service.
- Basic context builder.
- One AI provider adapter.
- Structured response validator.
- Terminal output.

### Week 1 Constraints

- Analyze only one Dart file at a time.
- Focus on simple functions and conditions.
- Keep source code analysis independent of AI.
- Do not implement complete dependency analysis.
- Do not implement persistent business rule storage.
- Do not implement automated regression execution.
- Do not build the web dashboard.
- Do not introduce unnecessary infrastructure.

### Week 1 Expected Outcome

A working prototype that accepts a Dart source file, extracts relevant source information, optionally sends approved context to an AI provider, validates the returned response, and displays suggested test scenarios.

## 15. Architecture Limitations

FlutterGuard cannot independently establish complete business correctness from application source code.

Static analysis may not resolve all runtime dependencies.

Scenario generation may produce incomplete or infeasible scenarios.

AI providers may generate incorrect suggestions.

Developer-approved expectations and actual test execution are necessary for meaningful business behavior verification.

## 16. Architecture Evolution

The architecture will evolve incrementally based on:

- Implementation findings.
- Performance benchmarks.
- Developer feedback.
- Testing results.
- Security requirements.
- Actual product usage.

Major technical changes must be documented in `docs/DECISIONS.md`.

Development progress must be maintained in `docs/PROGRESS.md`.

## 17. Document Information

- Project: FlutterGuard
- Architecture version: 0.1.0
- Created: December 13, 2026
- Status: Initial architecture proposal
- License: Apache License 2.0

This document describes the planned architecture and does not indicate that all components have been implemented.