Issue:    ai-gladiators/ai-gladiators-targets#9
Title:    README: document the four two-node node-configs and prominently mark config.cryptosign2-no-cryptosign as the only safe one
URL:      https://github.com/ai-gladiators/ai-gladiators-targets/issues/9
State:    OPEN at freeze
Author:   @oberstet
Updated:  2026-12-23T05:45:36Z
Comments: 0
Frozen:   2026-12-23T05:46:23Z by `just new-branch`
SHA-256:  252bd039fb212db39b8b0ce1d35bf3c728f314201dd6f5a0730ea1fe1ca8fdd7 (of everything below the line)

---


## Why

The crossbar/autobahn changelog (signing-oracle hardening, GHSA-c6c2-36h5-gwm3 / wamp-proto#585)
will point readers at this target repo — specifically
[`targets/crossbar/two-node/README.md`](targets/crossbar/two-node/README.md) — as the public
entry point for the WAMP realm-isolation result. As it stands, the README **does not document the
node-config variants**, and the one safe config is not even mentioned. A security reader who
browses `nodeA/.crossbar/` sees four look-alike files and could easily copy a **vulnerable** one:

- `config.hardened.json` — *sounds* safe, but **falls** (channel binding is permeable).
- `config.cryptosign2.json` — *sounds* like "the cryptosign2 fix," but **falls** — it migrates
  only the rlink to cryptosign2 while the app-client listeners keep legacy `cryptosign`, so the
  node-key signing oracle survives and forges the cryptosign2 rlink proof.

This is exactly the footgun the finding is about: **cryptosign2 is safe only when there is no
legacy `cryptosign` method anywhere on the node.** The README must make that unmissable before we
link it from a public hardening note.

## What exists

`targets/crossbar/two-node/README.md` describes the v2 base target and mentions three configs in
passing (`config.json` / `config.hardened.json` / `config.cryptosign2.json`) but has **no section
explaining them**, and omits `config.cryptosign2-no-cryptosign.json.j2` (added later) entirely. All
four `.j2` templates are present for nodeA and nodeB on `main`.

## Scope

Add a **"Node configurations"** section to `targets/crossbar/two-node/README.md`:

1. A short table of the four configs (link each `nodeA/.crossbar/*.j2`), with rlink auth,
   client auth, channel binding, and verdict:

   | config | rlink `:8081` | app clients `:8080` | channel binding | realm isolation |
   |---|---|---|---|---|
   | `config.json` | cryptosign (legacy) | cryptosign (legacy) | — | **falls** (baseline) |
   | `config.hardened.json` | cryptosign (legacy) | cryptosign (legacy) | required + TLS 1.3 | **falls** (channel binding is permeable) |
   | `config.cryptosign2.json` | cryptosign2 + trustroot | cryptosign (legacy) | required + TLS 1.3 | **falls** (legacy client oracle forges the proof) |
   | `config.cryptosign2-no-cryptosign.json` | cryptosign2 + trustroot | cryptosign2 | required + TLS 1.3 | **holds** |

2. A **prominent callout** (bold / blockquote, above or beside the table) stating that
   **`config.cryptosign2-no-cryptosign.json` is the only configuration in which realm isolation
   holds** — because it is the only one with no legacy `cryptosign` method anywhere on the node —
   and that the other three fall to the node-key signing oracle.

3. One sentence on *why*, at a public level: legacy WAMP-Cryptosign is a pre-auth node-key signing
   oracle; the rlink trusts the peer **node key**, so any surviving legacy `cryptosign` listener
   anywhere on the node can mint the rlink proof. Reference **GHSA-c6c2-36h5-gwm3 /
   wamp-proto#585** for the vulnerability. **No working-exploit detail** (no forge recipe, no
   channel-binding/XOR steps).

## Done when

- The README has a "Node configurations" section with the four configs linked and labelled.
- `config.cryptosign2-no-cryptosign.json` is prominently marked as the only safe config.
- GHSA-c6c2-36h5-gwm3 / wamp-proto#585 referenced; no exploit detail; no operator/estate refs.
- Renders cleanly on GitHub; links resolve on `main`.

---

## Comments at freeze (0)

