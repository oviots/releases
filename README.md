# OVIOTS Releases

This repository is the release channel for OVIOTS downloads and version metadata. OVSunday uses Orbit as its technical platform. OVTeleport is the agent in OVSunday.

| Component | Stable version tag format |
| --- | --- |
| OVSunday desktop | `ovsunday-v<version>` |
| ORB project templates | `templates-v<version>` |
| OVTeleport skills | `skills-v<version>` |
| ORB command-line tool | `orb-v<version>` |

Browse [GitHub Releases](https://github.com/oviots/releases/releases) for release notes, download manifests, and assets. Each component versions independently. Integrations should select a published release by component tag prefix or use an exact tag. The repository-wide latest release does not select a version for each component.

Install ORB with the installer attached to its release, which checks the package SHA-256 before running `npm install -g` (Node.js 24.15 or newer within 24.x):

```sh
curl -fsSL https://github.com/oviots/releases/releases/download/orb-v0.3.0/install.sh | sh
```

On Windows, download `install.ps1` from the same release and run it in PowerShell.

The templates and skills repositories are private development repositories. Releases here identify the source revision and include the approved distribution files or an authenticated asset location. Verify downloaded files against the corresponding SHA-256 checksums.
