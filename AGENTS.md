# Agent instructions

This repository distributes only Home Assistant backend custom integrations through HACS. The current integration is `custom_components/ugos_docker`.

## Scope and safety

- This integration is strictly read-only. Do not add Docker socket access, registry scanning, image pulls, update/restart actions, project changes, or NAS mutation endpoints.
- UGOS native update counts are authoritative. Do not derive update availability from image tags, versions, registry state, or image age.
- Never log, commit, fixture, diagnose, or expose passwords, tokens, cookies, or authenticated URLs.
- Preserve the UGOS API attribution to `metaneutrons/ugos-cli` and account for firmware schema changes.

## Development

- Follow Home Assistant async/config-entry/coordinator conventions.
- Add mocked/sanitised tests for parser, auth/session, and failure-path changes.
- Run `python -m compileall custom_components` and `pytest` with `requirements_test.txt` before release.
- HACS validates this as an **Integration** repository. Do not add dashboard frontend resources here.

## Related repository

`https://github.com/maael/home-assistant-custom` is the separate HACS **Dashboard** repository. It contains the reusable `custom:docker-status-badge`; keep the badge integration-agnostic and document new entity examples there rather than moving frontend code here.
