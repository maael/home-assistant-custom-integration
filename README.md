# UGREEN Docker

[![HACS validation](https://github.com/maael/home-assistant-custom-integration/actions/workflows/validate.yml/badge.svg)](https://github.com/maael/home-assistant-custom-integration/actions/workflows/validate.yml)

A local, read-only Home Assistant custom integration that reports the Docker status and **native UGREEN OS (UGOS) update availability** shown by the UGREEN Docker application.

It does not use Docker's socket, query image registries, compare tags, pull images, restart containers, modify Compose projects, or change NAS settings.

## HACS installation

1. In HACS, open the menu → **Custom repositories**.
2. Add `https://github.com/maael/home-assistant-custom-integration` with category **Integration**.
3. Find **UGREEN Docker** and download it.
4. Restart Home Assistant.
5. Open **Settings → Devices & services → Add integration**, select **UGREEN Docker**, and enter the NAS connection and UGOS credentials.

HACS installs this integration into `custom_components` and manages future updates. Manual installation remains possible by copying `custom_components/ugos_docker` to `/config/custom_components/ugos_docker` and restarting Home Assistant.

See the complete [setup guide](docs/setup.md), including TLS, account, troubleshooting, update, and removal instructions.

## Entities

One NAS device groups container/project update counts, totals, running/stopped counts, explicit container errors, last successful sync, and connectivity. Native `GetUpdateContainerCount` and `GetUpdateProjectCount` remain separate and authoritative. Detail attributes use UGOS `imgHasUpdate` fields and never replace those counts.

See [entities and API semantics](docs/entities-and-api.md).

## Dashboard badge

The optional compact Docker badge remains in the separate [Home Assistant Custom Dashboard repository](https://github.com/maael/home-assistant-custom). It is source-agnostic and works with these entities:

```yaml
type: custom:docker-status-badge
total_entity: sensor.lovelace_containers
updates_entity: sensor.lovelace_container_updates
errors_entity: sensor.lovelace_container_errors
```

Keep `sensor.lovelace_project_updates` separate: project and container update scopes can overlap.

## Security and compatibility

Credentials are entered through Home Assistant's config flow. Passwords are RSA-encrypted for UGOS login; cookies/tokens are memory-only and diagnostics redact sensitive values. HTTPS certificate verification is enabled by default.

This integration relies on a reverse-engineered UGOS API and may require maintenance after UGOS firmware updates. Its API implementation is based on [metaneutrons/ugos-cli](https://github.com/metaneutrons/ugos-cli), particularly its [Docker API reference](https://github.com/metaneutrons/ugos-cli/blob/main/docs/api-docker.md). Interactive UGOS TOTP/2FA is not currently supported for unattended polling.

## Related repositories

- **Backend integration (this repository):** `maael/home-assistant-custom-integration` — add through HACS as an **Integration**.
- **Frontend cards and badges:** [`maael/home-assistant-custom`](https://github.com/maael/home-assistant-custom) — add through HACS as a **Dashboard** repository.

Licensed under [MIT](LICENSE).
