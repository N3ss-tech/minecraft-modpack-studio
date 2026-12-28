# CurseForge API usage — compliance gate

CurseForge API access must not be integrated on the assumption that every possible use is permitted.

The project is intended to create a user-importable CurseForge modpack archive containing a `manifest.json` and `overrides/`, without hosting or redistributing the mod binaries themselves.

## Question requiring written clarification

The CurseForge third-party API terms include restrictions on storing API data. The planned importer manifest may need official CurseForge project IDs and file IDs.

Before implementing this workflow with API-derived information, obtain written clarification from CurseForge/Overwolf:

> Are official projectID and fileID identifiers retrieved through the API permitted to be included in a user-generated, local CurseForge-compatible manifest.json, when the tool does not maintain a separate database/cache, host mod files, mirror downloads, or redistribute mod binaries?

Do not treat a submitted API application or an issued key as a waiver of API terms. Follow the response and any additional restrictions provided by CurseForge.

Terms: https://support.curseforge.com/en/support/solutions/articles/9000207405-curse-forge-3rd-party-api-terms-and-conditions

## Intended use and safeguards

- Personal, non-commercial use.
- No ads, subscriptions, paid features, donations, or other monetization.
- No public mod hosting, binary mirroring, or re-uploading.
- No use of undocumented API endpoints.
- Respect author distribution permissions.
- Apply request limits and caching rules exactly as authorized.
- Keep any API key private and out of source control.
- If access is not approved or a particular file cannot be distributed, show a clear warning and do not bypass the restriction.

This document records an open compliance question; it is not legal advice or a claim of approval.