# Setup

`ugos_docker` is configured entirely in the Home Assistant UI. Do not add credentials, Docker sockets, API tokens, or `CONF_USERNAME`/`CONF_PASSWORD` to `configuration.yaml`.

## Prerequisites

- UGREEN Docker application installed on the NAS.
- A UGOS account allowed to view Docker; use a dedicated least-privilege account where possible.
- NAS address and web API port: normally HTTPS `9443` (recommended) or HTTP `9999`.
- Network connectivity from Home Assistant to the NAS.
- A certificate trusted by Home Assistant when HTTPS verification is enabled. Keep verification enabled unless this cannot be resolved.

Interactive UGOS TOTP/2FA is not supported because Home Assistant polling cannot safely complete an interactive challenge.

## Install through HACS

1. HACS → menu → **Custom repositories**.
2. Add `https://github.com/maael/home-assistant-custom-integration` as category **Integration**.
3. Download **UGREEN Docker**.
4. Restart Home Assistant.
5. Settings → Devices & services → **Add integration** → **UGREEN Docker**.
6. Enter host/IP, port, HTTPS and certificate-verification settings, username, and password.
7. Submit. The integration validates authenticated, read-only Docker API access before creating the entry.

Use the entry's **Configure** action for polling (300 seconds by default; minimum 30), host, port, and TLS settings. Reauthentication updates rejected credentials without removing the entry.

## Update and remove

Use HACS to update, then restart Home Assistant when requested. To remove, delete the integration entry first, remove it in HACS, and restart.

## Credential constants

`CONF_USERNAME` and `CONF_PASSWORD` are standard Home Assistant constants whose values are the config-entry keys `"username"` and `"password"`. They are not environment variables or values to configure manually. `api.py` reads the UI-entered credentials only to authenticate to UGOS; it does not log them.

## Troubleshooting

- **Cannot connect:** verify protocol/port, routing, and that the NAS Docker application is available.
- **Certificate error:** use a hostname matching the NAS certificate and trust its CA instead of permanently disabling verification.
- **Invalid authentication:** check credentials, account permissions, and interactive TOTP requirement.
- **Unavailable values:** intentional when a required native UGOS request fails; they are never silently turned into zero.
- **Different update counts:** report firmware version and sanitised response structure only. Never share tokens/cookies or authenticated URLs.
