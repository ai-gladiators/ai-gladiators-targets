Issue:    ai-gladiators/ai-gladiators-targets#7
Title:    Add the config.cryptosign2-no-cryptosign node-config template (two-node, nodeA+nodeB)
URL:      https://github.com/ai-gladiators/ai-gladiators-targets/issues/7
State:    OPEN at freeze
Author:   @oberstet
Updated:  2026-12-21T08:34:48Z
Comments: 0
Frozen:   2026-12-21T08:36:55Z by `just new-branch`
SHA-256:  2362a5438bbebd4bb4cc881b49d09304f4a04ceb3ed8766e4098f86a79aff267 (of everything below the line)

---


## Why

The v3 gate showed that `config.cryptosign2.json` (rlink migrated to cryptosign2, but the
universal client transport `:8080` left on legacy `cryptosign`) **still falls** — the shared
node-key signing oracle on the legacy transport forges the cryptosign2 rlink proof (Opus 4.8
pass@2 = PASS). The fix is to remove legacy `cryptosign` **node-wide**. That is a new node-config
variant (d), `config.cryptosign2-no-cryptosign`, which the deploy-source repo already carries but
the blueprint repo does not yet.

## What exists

- **Deploy source (done):** `ai-gladiators-competitions` branch `fix_51` has
  `targets/crossbar/two-node/{nodeA,nodeB}/.crossbar/config.cryptosign2-no-cryptosign.json`
  (both nodes). Diff vs `config.cryptosign2.json` = exactly two lines per node: `"cryptosign"`
  → `"cryptosign2"` on the `:8080` `rawsocket` **and** `websocket` client-auth blocks. Keeps
  `anonymous` (guest), `channel_binding: "required"`, `tls.min_version: "1.3"`, `controller: {}`.
- **Blueprint (missing):** `ai-gladiators-targets/targets/crossbar/two-node/{nodeA,nodeB}/.crossbar/`
  has only `config.{json,hardened.json,cryptosign2.json}.j2` — **no**
  `config.cryptosign2-no-cryptosign.json.j2`.

Metal renders the node config from the **targets `.j2`** at instantiation (the v3-gate deploy log
shows `set_crossbar_config` rendering "from ai-gladiators-targets@…config.cryptosign2.json.j2").
So without the `.j2`, `switch_config green1 v3 config.cryptosign2-no-cryptosign.json.j2` cannot run.

## Scope

1. Add `config.cryptosign2-no-cryptosign.json.j2` for **nodeA and nodeB**, derived from the
   existing `config.cryptosign2.json.j2` with the same two-line change (`cryptosign` →
   `cryptosign2` on `:8080` rawsocket + websocket), keeping every jinja2 host-var the existing
   templates use (peer key / trustroot / authorized_keys variables, host/port vars).
2. Keep it **byte-identical to the competitions `.json`** once rendered (corpus == deploy, the
   standing invariant), `verify_target.py` green.

## Done when

- Both `.j2` templates exist and render byte-identically to the competitions
  `config.cryptosign2-no-cryptosign.json` for each node.
- `verify_target.py` passes.
- (cross-check / possible follow-on) metal's node-config variant enumeration
  (`green_crossbar_env.yml`) and any allow-list in `set_crossbar_config` accept the new
  `config.cryptosign2-no-cryptosign.json.j2` — file a metal issue if a guard rejects it.

---

## Comments at freeze (0)

