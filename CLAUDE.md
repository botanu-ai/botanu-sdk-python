# botanu-sdk-python

@../../AGENTS.md
@AGENTS.md

> Claude entrypoint: read [AGENTS.md](AGENTS.md) first. It is the enterprise operating contract for this repo; this file adds Python-SDK-specific context.

Python SDK for botanu instrumentation. It runs inside customer production services, so default behavior must be safe, low-overhead, and privacy-conscious.

## Commands

```bash
python -m pytest
python -m build
```

Run configured lint/type commands when present in the local environment.

## Guardrails

- Preserve backward compatibility for public APIs unless the change is explicitly versioned.
- Do not capture sensitive content by default. Keep content capture opt-in and documented.
- Keep README and `docs/` examples synchronized with actual SDK behavior.
