---
name: req-to-plan
description: Turn a business requirements document (a .txt, .md or Confluence-style export, local path or GitHub URL) into an implementation plan with numbered requirement IDs, data model, API endpoints, test cases and open questions. Use when asked to plan, scope, break down or estimate a new service or feature from a requirements file.
argument-hint: "<path-or-url-to-requirements> [output-path]"
allowed-tools: Read, Grep, Glob, Write, WebFetch, Bash(gh api:*), Bash(git clone:*)
---

# Requirements to implementation plan

Turn a business requirements document into a plan an engineer can build from, without writing any code yet.

Input: `$ARGUMENTS`. The first argument is the requirements source. The optional second argument is where to write the plan. When no output path is given, write `docs/plan/<requirement-file-stem>-plan.md` in the current project.

## Step 1: Load the requirements

- **Local path:** read it.
- **GitHub URL or `owner/repo/path`:** read it with `gh api repos/<owner>/<repo>/contents/<path>?ref=<branch> -H "Accept: application/vnd.github.raw"`, or clone the repository if several files are needed.
- **Directory:** read every requirements file in it and treat them as one document.

If the source cannot be read, stop and say which source failed and why. Do not invent requirements.

## Step 2: Extract and number the requirements

Read the whole document before writing. Assign stable IDs in the order the document states them:

| Prefix | Kind | Examples |
|---|---|---|
| `FR-nn` | Functional: something a user or system can do | create profile, set default card |
| `DR-nn` | Data: entities, fields, keys, relationships | member has many addresses |
| `NFR-nn` | Non-functional: security, performance, availability, observability, compliance | audit trail, correlation ID, no full card numbers |
| `TR-nn` | Technical constraint: stack, layout, tooling | Java 21, Gradle, MySQL 8 |
| `OOS-nn` | Explicitly out of scope | payments, legacy migration |

For each requirement, keep a short quote or paraphrase of the source line so it can be traced back. Never merge two requirements into one ID, and never drop a stated requirement because it seems minor.

## Step 3: Find gaps and conflicts

List every point where the document is ambiguous, contradicts itself, or leaves out something an engineer needs. Check at least:

- Fields named in the scope but missing from the data model (or the reverse).
- Sensitive data stored in a way the scope forbids, such as a raw `card_number` when the scope says token only. Flag PCI and PII risks explicitly.
- Uniqueness and duplicate rules (what makes two records "the same").
- Status values and the allowed transitions between them.
- Delete semantics: hard delete, soft delete or status change.
- Audit fields: is `created_by` / `updated_by` on every table that needs it.
- Authentication, authorization and who the API callers are.
- Pagination, sorting and search behaviour for list and lookup endpoints.
- Non-functional targets that are implied but have no number (latency, availability, retention).

Record each as `Q-nn` with the requirement IDs it touches, why it matters, and a recommended default the team can accept or override.

## Step 4: Design the solution

Base the design on what the document states. Where it is silent, follow the project's existing conventions if there is a codebase, otherwise common practice for the stated stack, and label every such choice **Assumption**.

1. **Domain model:** each entity with fields, types, keys, constraints, indexes and relationships. Map each to its `DR` IDs.
2. **API endpoints:** a table with method, path, purpose, request DTO, response DTO, success status, error statuses and the `FR` IDs it covers. Use a versioned base path such as `/api/v1` unless the document says otherwise.
3. **Error model:** one standard error response shape, and the status code for validation, not found, conflict and server errors.
4. **Cross-cutting concerns:** validation, security, audit trail, correlation ID propagation, logging with masking, metrics, health checks and API documentation.
5. **Project layout:** packages or modules as the document lists them, with one line on what goes in each.

## Step 5: Plan the tests

For each `FR` and each relevant `NFR`, write test cases as `TC-nn` with: the requirement IDs, the level (unit, integration, contract or end-to-end), the scenario, and the expected result. Cover the happy path, validation failures, not found, duplicates or conflicts, every status transition, and sensitive data never appearing in responses or logs.

## Step 6: Build the delivery plan

Break the work into small, ordered milestones that each end in something runnable and testable, for example: project skeleton and health check, then the first entity end to end, then the remaining features, then hardening. For each milestone list the tasks, the requirement IDs it closes, and its exit criteria.

## Step 7: Write the plan

Write one Markdown file with these sections, in this order:

1. **Summary:** what is being built, for whom, and the top three risks.
2. **Requirements:** tables for FR, DR, NFR, TR and OOS with ID, statement and source quote.
3. **Open questions:** the `Q-nn` list with recommended defaults.
4. **Domain model:** entities, plus a Mermaid `erDiagram`.
5. **API design:** the endpoint table, the error model and one example request and response for each write endpoint.
6. **Cross-cutting concerns.**
7. **Project layout.**
8. **Test plan:** the `TC-nn` table.
9. **Delivery milestones.**
10. **Traceability matrix:** every `FR`, `DR` and `NFR` mapped to its endpoints, entities and test cases. Any requirement with no test case is listed under a **Coverage gaps** heading.

## Step 8: Report back

Reply with the path of the plan, the count of requirements by kind, the number of open questions, and the three questions that most need an answer before coding starts.

## Rules

- Do not write application code. This skill produces a plan only.
- Every design element and test case must trace to at least one requirement ID, or be marked **Assumption**.
- Never put real card numbers, dates of birth or other personal data in examples. Use obviously fake values such as `tok_4f9a...` and `1990-01-01`.
- Keep the source document's terminology. Do not rename its entities or fields; propose renames in the open questions instead.
