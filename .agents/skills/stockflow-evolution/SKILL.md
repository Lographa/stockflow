---
name: stockflow-evolution
description: Use when the user asks to audit, plan, or evolve the StockFlow application, including product management, stock movements, backend, frontend, persistence, cache, or project architecture.
---

# StockFlow Evolution

Use this workflow for requested StockFlow audits and changes. Keep the audit evidence based, preserve the existing architecture, and make implementation scope explicit.

## 1. Audit

- Read the repository `AGENTS.md` files and inspect the relevant existing code before proposing changes.
- For an audit request, examine the requested scope without modifying project code or configuration.
- Record findings with file paths and concrete evidence. Distinguish confirmed defects from risks and recommendations.
- Check the project's existing tests and error-handling patterns when they are relevant to the requested scope.

## 2. Plan

Before implementing a feature or fix, present a concise plan based on the inspected code. Identify the affected layers and files, expected behavior, tests or other validation, and any database schema or dependency impact. Explain schema changes when they are needed; avoid unnecessary dependencies and unrelated changes.

## 3. Authorization

- Treat an audit request as authorization for read-only inspection and reporting.
- Treat a plan request as authorization to prepare the plan, not to implement it.
- Begin implementation only when the user explicitly authorizes the proposed implementation scope. Existing explicit authorization remains valid for that stated scope.
- If the findings require work beyond the authorized scope, report that work and request authorization before expanding the change.

## 4. Implementation

- Preserve the current project organization and separate HTTP handling, business rules, persistence, and API DTOs across the existing Controller, Service, and Repository layers.
- Keep business rules in the appropriate service and avoid duplicating them.
- Preserve StockFlow invariants: SKU uniqueness; nonnegative product prices; positive movement quantities; no negative stock after an exit; and transactional stock updates with movement records.
- Treat MySQL as the authoritative stock source. Redis must not decide whether stock is available.
- Use the project's existing error conventions. Do not change unrelated behavior or the database schema without explaining why.
- Add automated tests for new business rules and focused regression coverage for fixes, following existing project conventions.

## 5. Validation and report

- Validate the authorized change with relevant existing or newly added automated checks and report the commands and outcomes. Do not claim a check passed unless it was run successfully.
- If a check cannot run, state the limitation and what remains unverified.
- Summarize the files changed, behavior affected, and any remaining risks. Keep validation within the authorized scope.
