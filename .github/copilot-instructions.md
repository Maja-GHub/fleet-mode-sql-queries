# Copilot instructions

## Project context

The README describes SQL queries for fleet-mode task orchestration and dependency-chain tracking. The repository currently contains no SQL, schema, sample data, or implementation beyond its README and these instructions.

## Architecture and validation

No build, test, or lint commands are configured. Do not assume a database engine or SQL dialect. For implementation tasks, first confirm the expected schema, dialect, and result shape from user-provided context. There is no repository test command; validate SQL only against a specified target engine or a provided schema.

## Working guidance

- Inspect repository files and task context before inferring requirements; do not invent tables or columns.
- Make focused changes and keep examples consistent with their documented schema.
- Report validation that could not be performed because no database or tooling is configured.
- Avoid dependencies and unrelated files unless required.
- Never expose credentials or other secrets. Ask when missing requirements affect query semantics.
