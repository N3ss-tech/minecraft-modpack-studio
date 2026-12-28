# Minecraft Modpack Studio

A personal, non-commercial project exploring a safer and more reliable workflow for planning and validating Minecraft modpacks, with export targets for Modrinth and CurseForge.

> **Project status: early development.** The public website and project documentation are being established first. Automated mod discovery, dependency resolution, compatibility validation, and export generation are planned features and are not yet represented as completed functionality.

## Goals

- Help organize modpack requirements and mod selections.
- Validate Minecraft version and mod-loader compatibility.
- Identify required dependencies, duplicate mods, and known incompatibilities.
- Generate a Modrinth `.mrpack` package.
- Generate a CurseForge-compatible ZIP containing a manifest and permitted overrides.
- Keep the user in control: the project is intended to produce importable files only, not install mods or modify local launcher folders.

## Export targets

| Platform | Intended output | Import workflow |
| --- | --- | --- |
| Modrinth | `.mrpack` | Import using a compatible launcher, such as the Modrinth App. |
| CurseForge | `.zip` | Import using the CurseForge app. |

The export formats have different manifests and rules. A future exporter must follow each platform's current format specification and distribution requirements. A mod appearing on one platform does not imply that an equivalent downloadable file is available on the other.

## Important distribution principles

- Do not host, mirror, re-upload, or redistribute mod binaries.
- Resolve downloads through the platforms' permitted distribution mechanisms.
- Respect project authors' distribution settings and each platform's terms.
- Do not claim a mod is compatible unless its metadata and dependencies support that conclusion.
- Do not store or cache API data where the applicable API terms prohibit it.
- Do not silently substitute a different mod or file when an exact requested version is unavailable.

CurseForge API access and the permitted use of API metadata in generated manifests must be confirmed with CurseForge before enabling that integration.

## Current repository contents

This repository currently contains the public project website, project documentation, and a GitHub Pages deployment workflow. These are not the modpack-building engine itself.

## Development roadmap

1. Establish project documentation and website.
2. Confirm the rules and technical requirements for each platform's API and export format.
3. Implement Modrinth metadata lookup and compatibility checks.
4. Implement CurseForge lookup only after API access and use-case approval.
5. Build and validate both exporters.
6. Add automated tests using small fixture modpacks and import checks.

## Non-commercial project

This is a personal, non-commercial hobby project. No advertisements, subscriptions, donations, paid features, or other monetization are planned.

## Disclaimer

Minecraft Modpack Studio is an independent community project and is not affiliated with, endorsed by, or sponsored by Mojang, Microsoft, Modrinth, CurseForge, or Overwolf. All third-party names and trademarks belong to their respective owners.

## Project website

The bilingual project website is prepared for GitHub Pages at the following target URL (available after Pages is enabled in repository settings):

https://n3ss-tech.github.io/minecraft-modpack-studio/

The site includes the project scope, planned export targets, non-commercial principles, a transparent development status, and links to the format documentation.
