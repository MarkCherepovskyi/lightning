# Review guide

## What counts as Important here

Anything that can lose or lock funds, put channel state out of sync with the peer, expose `hsm_secret` or key material, or ship a database migration that can't run on an existing node. Breaking a JSON-RPC or gRPC field that the plugins, ember or the wallet depend on is also Important.

## How to report

- A claim about behavior needs a file and line as evidence. If you can't point to one, leave the claim out.
- When a problem is a pattern, say so and list every instance, so all of them get fixed in one pass.
- Skip lockfiles, generated code, and anything CI already checks (formatting, clippy warnings, the test suite passing).
- Style and naming are Nit. Report five of those at most.
