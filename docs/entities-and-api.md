# Entities and UGOS API semantics

## Entities

- Container updates: native `GetUpdateContainerCount` value.
- Project updates: native `GetUpdateProjectCount` value.
- Container/project totals, running/stopped containers, explicit container errors, last successful sync, and connectivity.

Container update attributes expose compact UGOS-provided name, ID, image, tag, project, and `imgHasUpdate` information. Project attributes expose project name/ID and listed containers where supplied.

## Update semantics

Container and project counts remain separate. UGOS may associate containers with Compose projects, so summing them can double count. The count endpoints are authoritative; `imgHasUpdate` list flags provide detail only. A discrepancy is reported in attributes/diagnostics and does not alter the native count.

No registry request, image age check, semantic-version comparison, pull, update scan, or other independent update inference occurs.

## Read-only endpoints

The integration authenticates with `POST /verify/check` and `POST /verify/login`, then reads:

- `GetUpdateContainerCount`
- `GetUpdateProjectCount`
- `ObtainOverviewInfo`
- `ContainerListV2`
- `ShowContainerDetailListV2`
- `GetProjectListV3`

UGOS session expiry triggers one renewed login/retry. Temporary API failure makes affected entities unavailable instead of reporting stale data as current or reporting zero.
