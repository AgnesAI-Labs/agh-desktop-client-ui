# agh-desktop-client-ui

Desktop repair knowledge for the harness. This package registers the `desktop-repair` skill: the repair-mode manual plus six bilingual incident playbooks, shipped as bundled reference text.

## What it contains

- **Skill `desktop-repair`** — the evidence-first repair method: the safe-mode boundary, the untrusted-evidence rule, the explain-back-up-confirm rule before any mutation, the six-step troubleshooting order, and the answer-language rule.
- **`skills/desktop-repair/references/repair-playbooks.md`** — the repair agent manual and the six bilingual incident references: plugin load/import failure, damaged plugin package, Windows `EPERM` symlink in the profiles `node_modules` fallback, corrupt user overlay file, startup timeout, and a user preset that fails to mount. Each entry carries symptom, cause, fix, and — where relevant — what to avoid, in Chinese and English.

The skill resolves its own package root at apply time and states the absolute path of that reference file, so the path stays valid for the installed copy.

## Install

```sh
agh plugins install ./agh-desktop-client-ui-0.1.0.tgz
```

No configuration, credentials or network access are required. The skill is registered and ready after install.

## Conversion notes

The source package was a desktop client UI bundle: browser-side brand occupants registered through the host's client module loader, a `/api/desktop/boot` HTTP route that returned the host's injection table, and a host-owned repair preset. A community plugin cannot load a browser client bundle, own host HTTP routes, or inject a host preset, so those parts have no mapping here and are not claimed. What the source genuinely provided as knowledge — the repair manual, the six playbooks and the safe-mode boundary — is preserved and exposed through the surface the harness does provide (`skills`). The original MIT license and copyright are retained.

## License

MIT. See [LICENSE](LICENSE).
