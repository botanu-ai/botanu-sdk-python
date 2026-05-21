# Agent Operating Standard - botanu-sdk-python

@../../AGENTS.md

## Repository Role
Python SDK for botanu instrumentation. It provides workflow/event APIs, context propagation, OpenTelemetry setup, auto-instrumentation, LLM/data tracking, content capture controls, and docs for Python customers.

## Enterprise Bar
- This runs in customer production applications. Default behavior must be safe, low overhead, predictable, and easy to disable.
- Never capture prompts, responses, PII, headers, or payload bodies by default unless the documented feature and redaction controls require it.
- API changes must be backward compatible or clearly versioned with migration guidance.
- Customer-facing errors and logs must not expose internals, secrets, endpoint details, or stack traces unless explicitly in debug mode.
- Use "botanu" lowercase in docs except package/import names.

## Coding Rules
- Prefer explicit configuration through env/YAML/API with documented precedence.
- Preserve OpenTelemetry compatibility and coexistence with existing customer OTel setups.
- Keep auto-instrumentation no-op safe when optional libraries are absent.
- Add tests for context propagation, retries, async behavior, and serialization changes.

## Verification
- Run the Python test suite (`python -m pytest`) for code changes.
- Run lint/type checks if configured in the repo.
- Validate docs examples for changed public APIs.
- Check package metadata and exports before release-bound changes.

## Documentation
- Keep README and `docs/` aligned with actual API behavior.
- Document security/privacy defaults prominently for enterprise buyers and security reviewers.
