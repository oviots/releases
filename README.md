# OVIOTS Releases

This repository is the release channel for OVIOTS downloads and version metadata. OVSunday uses Orbit as its technical platform. OVTeleport is the agent in OVSunday.

| Component | Stable version tag format |
| --- | --- |
| OVSunday desktop | `ovsunday-v<version>` |
| ORB project templates | `templates-v<version>` |
| OVTeleport skills | `skills-v<version>` |

Browse [GitHub Releases](https://github.com/oviots/releases/releases) for release notes, download manifests, and assets. Each component versions independently. Integrations should select a published release by component tag prefix or use an exact tag. The repository-wide latest release does not select a version for each component.

The templates and skills repositories are private development repositories. Releases here identify the source revision and include the approved distribution files or an authenticated asset location. Verify downloaded files against the corresponding SHA-256 checksums.
