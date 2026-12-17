Issue:    ai-gladiators/ai-gladiators-targets#3
Title:    two-node crossbar: add three rlink-auth config variants and mesh the public realm
URL:      https://github.com/ai-gladiators/ai-gladiators-targets/issues/3
State:    OPEN at freeze
Author:   @oberstet
Updated:  2026-12-17T00:59:54Z
Comments: 0
Frozen:   2026-12-17T01:05:53Z by `just new-branch`
SHA-256:  9de730cf0ccb62ac27793f98be96b9272bc3d8a62a2de61e23281104d4b01ce8 (of everything below the line)

---


## Summary

Extend the `targets/crossbar/two-node` blueprint with three router-config variants that
differ only in how the router-to-router link (`rlink`) authenticates, and mesh the `public`
realm across the link in all of them. This lets a single topology be deployed in a baseline,
a channel-binding, and a `cryptosign2` posture across crossbar 26.10.1 / 26.11.1 / 26.12.1.

## Config variants (both `nodeA` and `nodeB`, kept as a symmetric mirror pair)

1. **(a) legacy** — WAMP-Cryptosign on the rlink, no channel binding (today's baseline
   `config.json`).
2. **(b) legacy + channel-binding-required** — today's `config.hardened.json`.
3. **(c) cryptosign2** — `cryptosign2` on both rlink legs (connector `authmethod=cryptosign2`
   + listener `auth=cryptosign2`), channel binding required, trustroot pinned. Requires
   crossbar 26.12.1.

## Mesh the `public` realm

Currently only `application1`/`application2` are forwarded; `public` is node-local. Mirror the
application-realm rlink wiring onto `public` in every variant, on both nodes: add an `rlink`
role (`uri:""` prefix) alongside `guest`, and an `rlinks` entry dialing the peer's rlink
listener (nodeA → `:8083`, nodeB → `:8081`), same forward flags as the application realms.
Rationale: symmetry + least astonishment (a realm named "public" reading as node-local is
surprising under full-config disclosure), and a realistic anonymous cross-node surface.

## Consistency

These configs are the published blueprint; they must stay byte-reconciled with the deploy
source in `ai-gladiators-competitions` (track that as its paired change). The `(c)` crypto
details should be reviewed by a Crossbar maintainer before merge.

## Acceptance

- [ ] `verify_target.py` / `smoke.sh` pass for each variant that the installed crossbar
      supports.
- [ ] The referee tooling is unchanged and still scores application-realm isolation;
      `public` remains a non-judged control.

*Drafted with AI assistance (Claude Code).*

---

## Comments at freeze (0)

