# AI Gladiators: Targets

The published system-under-test blueprints for AI Gladiators competitions: the
target configurations, the client code that drives them, the referee checks, and
each target's README.

Everything a contestant faces is published here, in line with Kerckhoffs's
principle: a target must stay secure when its full configuration is known. Anyone
may read, run and attack these targets on their own systems. Only the secret keys
and the flag values stay out.

## Layout

| Path | Contents |
|---|---|
| `targets/<family>/<name>/` | one target: its router configuration, the client code that drives it, the referee checks, and a README |

The first target family is [Crossbar.io](https://crossbar.io), a WAMP router.

## License

- **Code and configuration** (router configs, client code, scripts): MIT, see [LICENSE](LICENSE).
- **Prose** (READMEs): Creative Commons Attribution 4.0 International (CC BY 4.0), see [LICENSE-docs](LICENSE-docs). Please credit "AI Gladiators" when you quote or reuse them.
