# FlutterGuard — System Requirements

## 1. Introduction

This document defines the functional and non-functional requirements of FlutterGuard.

FlutterGuard is an open-source verification toolkit designed to improve Flutter application reliability through source code analysis, business logic verification, regression testing, and optional AI-assisted analysis.

## 2. Functional Requirements

Functional requirements describe the features and operations that FlutterGuard must support.

### FR-001: Project Detection

- Detect valid Dart and Flutter projects.
- Identify the project root directory.
- Read project configuration from `pubspec.yaml`.
- Support configurable file and directory exclusions.

### FR-002: Command-Line Interface

- Provide a Dart-based CLI.
- Accept commands and arguments.
- Display meaningful progress and results.
- Provide helpful error messages.
- Support configurable project settings.

### FR-003: Source Code Analysis

- Read Dart source files.
- Generate and traverse the Abstract Syntax Tree (AST).
- Extract classes, methods, functions, and parameters.
- Identify conditional statements and return expressions.
- Extract source file locations and relevant code information.

### FR-004: Source Code Change Detection

- Detect newly created, modified, and deleted files.
- Support Git-based change detection.
- Support SHA-256 content hashing.
- Store previous file hashes.
- Identify files requiring reanalysis.
- Invalidate cached results when relevant dependencies or configurations change.

### FR-005: Business Logic Identification

- Identify potential business logic functions.
- Identify validation rules, calculations, and conditional decisions.
- Support configurable identification rules.
- Allow developers to manually identify business logic.
- Mark uncertain classifications for developer review.

### FR-006: Dependency Impact Analysis

- Identify relationships between functions, classes, and files.
- Build a dependency graph.
- Identify potentially affected components when source code changes.
- Detect circular dependencies where possible.
- Avoid repeated dependency traversal.
- Report dependencies that cannot be resolved.

### FR-007: Test Scenario Generation

- Identify valid and invalid input scenarios.
- Identify boundary conditions.
- Identify null and empty input scenarios.
- Identify exception scenarios.
- Generate combinations of relevant business conditions.
- Remove duplicate scenarios.
- Limit scenario generation to avoid excessive combinations.

### FR-008: Business Rule Confirmation

- Present proposed scenarios to developers.
- Allow developers to confirm or correct expected results.
- Allow developers to skip unresolved scenarios.
- Store developer-approved business rules.
- Reuse previously approved expectations.
- Maintain a history of business rule changes.

### FR-009: Regression Detection

- Compare current behavior against approved expectations.
- Detect unexpected changes in application behavior.
- Identify potentially affected existing tests.
- Distinguish intentional changes from unexpected regressions using developer confirmation.
- Report unsupported or unverified scenarios separately.

### FR-010: Automated Test Generation

- Generate Dart and Flutter test cases.
- Use approved business rules as expected results.
- Support existing testing frameworks.
- Validate generated test syntax.
- Require developer approval before creating or modifying test files.
- Avoid overwriting existing tests without permission.

### FR-011: Test Execution

- Execute supported tests locally.
- Collect passed, failed, and skipped test results.
- Capture execution errors.
- Collect execution duration.
- Support mocks and fixtures.
- Generate test execution summaries.

### FR-012: AI Context Engine

- Extract relevant source code information.
- Select relevant functions and dependencies.
- Retrieve previously approved business rules and tests.
- Filter unnecessary information.
- Remove sensitive information before external transmission.
- Build structured prompts.
- Validate AI response formats.

### FR-013: AI Provider Integration

- Support optional external generative AI providers.
- Support user-provided API keys.
- Provide a replaceable AI provider interface.
- Handle API failures, timeouts, and rate limits.
- Generate suggested test scenarios.
- Provide potential failure explanations.
- Keep AI suggestions separate from verified results.

### FR-014: Reporting

- Generate source code analysis summaries.
- Display identified business logic.
- Display suggested and approved scenarios.
- Report verified regression results.
- Report failed and unverified scenarios.
- Support machine-readable JSON reports.

### FR-015: Web Dashboard

- Allow developers to connect local Flutter projects.
- Display project analysis history.
- Display test execution results.
- Display business rule confirmation status.
- Display regression reports.
- Manage AI provider configuration.
- Display AI usage information.

## 3. Non-Functional Requirements

Non-functional requirements define the quality, reliability, security, and performance of FlutterGuard.

### NFR-001: Performance

- Avoid unnecessary source code analysis.
- Support incremental analysis.
- Use efficient data structures and algorithms.
- Avoid duplicate processing.
- Measure analysis time and memory usage.
- Control the number of generated scenarios.

### NFR-002: Scalability

- Support projects with increasing numbers of source files.
- Handle increasing numbers of business rules and test scenarios.
- Allow future support for concurrent analysis.
- Allow backend services to scale independently.

### NFR-003: Security

- Never hardcode API keys or credentials.
- Prevent sensitive information from being committed to Git.
- Validate external inputs.
- Use secure communication for remote services.
- Never execute arbitrary application code directly on the backend.
- Protect stored credentials and project data.

### NFR-004: Privacy

- Require explicit permission before transmitting source code externally.
- Support file and directory exclusions.
- Remove secrets and sensitive information from AI requests.
- Avoid uploading complete repositories by default.
- Minimize stored source code and sensitive data.

### NFR-005: Reliability

- Handle invalid Dart source files safely.
- Handle unexpected API responses.
- Handle network failures and timeouts.
- Provide meaningful error messages.
- Preserve approved business rules.
- Never report unverified scenarios as successful tests.

### NFR-006: Maintainability

- Follow modular architecture.
- Maintain clear separation of responsibilities.
- Follow SOLID principles where appropriate.
- Use consistent naming conventions.
- Maintain technical documentation.
- Minimize unnecessary dependencies.

### NFR-007: Extensibility

- Support additional AI providers.
- Support custom business logic identification rules.
- Support additional testing adapters.
- Support future reporting formats.
- Allow new features without unnecessary changes to existing modules.

### NFR-008: Portability

Target support for:

- macOS.
- Windows.
- Linux.

Platform compatibility must be verified through testing.

### NFR-009: Offline Support

- Core source code analysis must work without internet access.
- Local hashing and change detection must work offline.
- Approved business rules should be accessible locally.
- AI integration and hosted dashboard features must remain optional.

### NFR-010: Testability

- Support independent testing of core modules.
- Maintain unit and integration tests.
- Validate generated test scenarios.
- Test failure and exception handling.
- Introduce automated testing through CI/CD.

### NFR-011: Usability

- Provide simple CLI commands.
- Display understandable analysis results.
- Provide clear developer confirmation options.
- Maintain installation and usage documentation.
- Avoid unnecessary developer interactions.

### NFR-012: Compatibility

- Reuse existing Dart and Flutter testing frameworks.
- Support configurable project architectures.
- Avoid requiring unnecessary changes to existing applications.
- Maintain backward compatibility where practical.
- Document supported Dart and Flutter versions.

## 4. Week 1 Requirements

The first development milestone will focus on a limited working prototype.

| Requirement | Scope |
|---|---|
| CLI | Basic command-line interface |
| Source analysis | One Dart file |
| AST extraction | Functions, parameters, and conditions |
| Data organization | Lists, HashMaps, and Sets |
| Python service | Basic FastAPI endpoint |
| AI context | Selected non-sensitive source information |
| AI integration | One external AI provider |
| Validation | Structured response validation |
| Output | Suggested test scenarios in the terminal |

## 5. Week 1 Acceptance Criteria

The first milestone is considered complete when:

- [ ] The CLI accepts a Dart source file.
- [ ] The analyzer extracts functions and parameters.
- [ ] The analyzer extracts conditional statements.
- [ ] Extracted information is organized into structured data.
- [ ] Basic source analysis works without AI.
- [ ] The Python service accepts a structured request.
- [ ] Permitted context can be sent to one AI provider.
- [ ] The AI response format is validated.
- [ ] Suggested scenarios are displayed in the terminal.
- [ ] Basic error handling is implemented.
- [ ] The prototype has tests and usage documentation.

## 6. Future Requirements

The following features will be implemented in later development phases:

- Full-project analysis.
- Git-based change detection.
- SHA-256-based caching.
- Dependency graph analysis.
- Developer confirmation workflow.
- Persistent business rule storage.
- Automated regression detection.
- Automated test generation and execution.
- Local AI model integration.
- Web dashboard.
- CI/CD integration.

## 7. System Constraints

- Source code alone cannot establish complete business correctness.
- Developer-approved expectations or documented requirements are necessary for meaningful business verification.
- AI-generated suggestions must not be treated as verified results.
- Existing testing frameworks should be reused.
- Core analysis must not depend on AI services.
- Performance targets will be established using actual benchmarks.

## 8. Development Status

These requirements define the planned FlutterGuard product.

Features will be implemented incrementally according to the development roadmap. This document does not represent completed functionality.

Requirements may be updated based on technical discoveries, testing results, and developer feedback.