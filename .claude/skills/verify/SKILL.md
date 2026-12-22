---
name: verify
description: Check that a change to this Core Lightning fork works before committing it. Use after editing C, Rust or Python code in this repo.
---

# Verify a change in this Core Lightning fork

Tools needed: the CLN build dependencies (see `doc/getting-started` and `DEV.md`), `uv`, `task` (go-task). The full test suite takes a long time; do not run it for every change.

## Checks

- Build: `task build` (generates the gRPC proto, then `uv run make default`). After a change in one daemon, `uv run make` rebuilds only what changed.
- Targeted tests: `uv run pytest -vvv tests/test_<area>.py -k <name>` for the behavior you changed. Write a new test there when none covers it.
- Full suite (`task test`, or `task test-liquid` for the Liquid build) only once at the end, and only for changes to consensus, channel state, HSM or wallet code.
- In an isolated container, as CI does: `task tester-docker-image` once, then `task isotest`.
- Never touch real `hsm_secret` files; tests create their own.

## For each change

- Run the check for the part you changed, once, and run the repo-wide check once at the end. Run more than that only for a risky change (a migration, consensus or money-handling code, a hard-to-reproduce bug).
- Exercise the changed behavior directly, not only through unit tests: call the endpoint, run the binary, or drive the flow it affects.
- Try one input that should fail and confirm it fails the way it should.
- Report the real command output (trimmed to the relevant lines). A report without output does not count as verified.
- If a step here is wrong, slow or flaky, say so in your report so this file gets fixed.
