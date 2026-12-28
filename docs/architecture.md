# Initial architecture and implementation plan

## Target output formats

### Modrinth

The intended `.mrpack` export is a ZIP archive containing a valid `modrinth.index.json` and any permitted override content. Each mod entry must use supported metadata and file references, including integrity information where required by the format. The generator must validate the archive structure before offering the file.

Reference: https://support.modrinth.com/en/articles/8802250-modrinth-modpack-format-mrpack

### CurseForge

The intended CurseForge export is a ZIP archive with a `manifest.json` at its root and an `overrides/` directory when overrides are present. The manifest must identify the Minecraft version, mod loader, and eligible project/file references in the format accepted by CurseForge's importer.

Reference: https://support.curseforge.com/en/support/solutions/articles/9000198508-creating-a-custom-profile

## Proposed internal data model

A project should record:
- Minecraft game version.
- Mod loader and loader version.
- Selected mods and source platform.
- Project identifier and selected file/version identifier.
- Required, optional, incompatible, and embedded dependencies.
- Client/server/environment restrictions, where available.
- User notes, exclusions, and validation warnings.

The internal project model must be independent from either export format. Separate exporters should transform the same validated model into the Modrinth and CurseForge structures.

## Validation stages

1. Confirm that every selected project supports the target Minecraft version and mod loader.
2. Resolve mandatory dependencies recursively.
3. Detect duplicates and incompatible projects.
4. Check environment restrictions and missing project files.
5. Distinguish metadata validation from an actual game launch test.
6. Build each archive independently.
7. Re-open each archive and validate required paths, JSON schema/fields, and checksums.
8. Produce a report listing included, excluded, unavailable, and unverified items.

A successful archive check does not guarantee that Minecraft will launch successfully. A real launch test remains a separate validation step.

## Distribution constraints

The tool should not act as a mod-file mirror. Users should retrieve mod binaries through the platform's intended distribution workflow. Platform restrictions and author-level distribution permissions take precedence over convenience.

## Implementation status

The architecture above is a plan, not a claim that the resolver or exporters already exist. The current repository milestone is the project website and documentation.