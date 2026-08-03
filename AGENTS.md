## Cursor Cloud specific instructions

This is a **documentation-only repository** containing Markdown prompt templates and AI coding workflow guidelines. There is no source code, no build system, no test framework, no linter, and no runnable application.

### Repository structure

- `daily_prompts/` — Reusable analytical prompt templates (e.g. "横纵分析法" / Horizontal-Vertical Analysis Method) for deep research reports.
- `vibe_coding/commands/` — Structured prompt snippets for AI coding assistants (e.g. `any-question`, `plan-for-approval`, `load-context`).
- `vibe_coding/rules/` — Rules to enforce on AI coding assistants (e.g. TDD norms).

### Development notes

- No dependencies to install, no services to start, no tests to run.
- All content is Markdown. Changes are reviewed by reading the files directly.
- The update script is intentionally a no-op (`echo "No dependencies to install"`).
