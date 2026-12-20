Issue:    ai-gladiators/ai-gladiators-targets#5
Title:    two-node mesh configs: ship Jinja2 templates for the deploy-time substitutions (peer node key, peer host)
URL:      https://github.com/ai-gladiators/ai-gladiators-targets/issues/5
State:    OPEN at freeze
Author:   @oberstet
Updated:  2026-12-20T03:49:40Z
Comments: 0
Frozen:   2026-12-20T03:50:09Z by `just new-branch`
SHA-256:  49dbae69fe4a0f7133d5ceb8c53e3da234840bec49a1c66d9490dfcf601b6600 (of everything below the line)

---


**Summary.** The two-node mesh configs under
`targets/crossbar/two-node/node{A,B}/.crossbar/` (`config.json`, `config.hardened.json`,
`config.cryptosign2.json`) carry **deploy-time placeholders** a deployment must fill before
use:

- the rlink peer's node Ed25519 **public key**, shipped as the literal placeholder
  `(a0){32}` / `(b0){32}`, and
- the co-located peer **host**, shipped as `localhost` (both routers on one host in the
  checked-in config; a distributed deployment runs them on separate hosts).

Today a deployment fills these by text substitution over the literal strings. Replace that
with proper **Jinja2 templates** (`config.*.json.j2`) rendered with named variables, so a
deployment renders a config deterministically instead of string-replacing placeholders.

**Proposed change.**

- Convert each `config.*.json` to `config.*.json.j2` with named variables for the
  deploy-time values:
  - `{{ rlink_peer_pubkey }}` — the peer node's 64-hex Ed25519 public key
  - `{{ rlink_peer_host }}` — the peer router's address (`localhost` when co-located)
- Keep all three variants (`config.json` / `config.hardened.json` /
  `config.cryptosign2.json`) and both nodes (`nodeA`, `nodeB`).

**Guardrail (please keep).** Template variables fill **deployment specifics only** — the
peer key and peer host. They must **never** parameterize a **security knob** (TLS
`min_version`, `channel_binding`, auth method). The security posture is already expressed
as *different files* (`config.json` / `config.hardened.json` / `config.cryptosign2.json`) —
keep it that way. Folding a posture knob into a variable would make one template silently
represent several security configurations, which defeats the point of shipping the posture
as a distinct, reviewable file.

**Acceptance.**

- Rendering a `config.*.json.j2` with known `rlink_peer_pubkey` / `rlink_peer_host`
  produces output byte-identical to the current `config.*.json` after the documented
  substitutions.
- `crossbar check` passes on a rendered config.
- A test covering the render and the guardrail (no security knob appears as a template
  variable).

**Why.** Deterministic, reviewable rendering for deployments; removes brittle literal-string
substitution; keeps this blueprint the single source of truth both for the configs and for
how they are parameterized for deployment.

---

## Comments at freeze (0)

