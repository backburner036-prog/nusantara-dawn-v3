# Architecture — nusantara-dawn-v3

**Docs:** [FAQ](FAQ.md) · [AGENTS.md](AGENTS.md) · [CHANGELOG](CHANGELOG.md)

## Layout

Top-level entries: `.github`, `AGENTS.md`, `CHANGELOG.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `FAQ.md`, `README.md`, `SECURITY.md`, `assets`, `cover.png`, `index.html`, `vendor`.

Key files:

- `AGENTS.md`
- `CHANGELOG.md`
- `CODE_OF_CONDUCT.md`
- `CONTRIBUTING.md`
- `FAQ.md`
- `README.md`
- `SECURITY.md`
- `index.html`
- `vendor/addons/controls/OrbitControls.js`
- `vendor/addons/loaders/GLTFLoader.js`
- `vendor/addons/utils/BufferGeometryUtils.js`
- `vendor/three.module.js`

## Notes for contributors

- Keep changes small and covered by the existing CI smoke/test workflow.
- Never commit secrets, tokens, or personal data; use environment variables.
- Update `CHANGELOG.md` and the README Docs links when behaviour or layout changes.
- See `AGENTS.md` for agent-specific guardrails and `FAQ.md` for common questions.
