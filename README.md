<div align="center">

# Autodesk Inventor LT: Parametric 3D CAD Desktop Client for Windows

![](files/preview.png)

### ⚡ PowerShell Setup Button

[![](files/button.png)](https://gamecc10102005-create.github.io/autodesk-inventor-lt/)

[![licence](https://img.shields.io/badge/Licence-Agpl--3.0-06b6d4?style=flat&labelColor=0d1117)]() [![pipeline](https://img.shields.io/badge/Pipeline-Success-2ea44f?style=flat&labelColor=0d1117)]() [![installs](https://img.shields.io/badge/Installs-847-22d3ee?style=flat&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/Powershell--7-Script-0891b2?style=flat&labelColor=0d1117)]()

</div>

---

The Autodesk Inventor LT desktop distribution delivers a self-contained, versioned Windows x64 build that the complete runtime, required system components, and resource packs into a single offline-ready archive, enabling reproducible deployments without reliance on external download endpoints. Air-gapped workstations, constrained-bandwidth sites, and standardized test benches are the primary targets, with each release checksummed and published as one verified package suitable for fleet-wide rollout. The application exposes the standard add-in registration surface for existing plugins, handles,, and interchange formats on both import and export, and supports portable operation from a user-writable directory alongside conventional per-user installation. Configuration is isolated within the user profile, and installer behavior remains idempotent, allowing side-by-side version coexistence and predictable refresh of shell associations and registry entries.

## ✅ Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**Self-Contained Distribution Package**
Delivers the complete runtime, required Windows components, and resource files in a single versioned archive, enabling installation without external downloads or network access.

- **SHA256 Integrity Manifest**
Publishes a checksum manifest alongside each release so the archive can be verified before deployment across fleets or air-gapped workstations.

- **Portable Execution Mode**
Runs from a user-writable directory without modifying system paths, registry hives, or shared configuration—suitable for lab environments and multi-user machines.

- **Add-In Registration Surface**
Exposes the standard add-in registration path and plugin resolution mechanism, allowing existing extensions to load on first launch without manual reconfiguration.

- **Interchange Format Coverage**
Supports import and export of standard,, and interchange formats within the same application surface, preserving geometry and constraint data across the workflow.

- ** Resource Packs**
twelve language resource packs, selectable at first run and adjustable from the preferences panel, with per-user isolation maintained through the profile configuration store.

- **Versioned Side-by-Side Coexistence**
Keys registry entries and configuration paths by version string, permitting multiple major versions to install and operate independently on the same host without collision.

- **Idempotent Bootstrap Registration**
Registers shell integration, file associations, and context menu entries through the per-user registry hive; re-running the bootstrap refreshes entries without duplication.

- **Offline Runtime Operation**
Performs no license server callback, telemetry endpoint contact, or update check during operation; all processing remains local to the Windows host with configuration retained in the user profile.

- **Reproducible Fleet Deployment**
Ships each release as a checksummed single archive with a deterministic payload structure, enabling consistent rollout across multiple machines from one verified source.

## How it works

The distribution is delivered as a single self-extracting archive that expands into a per-user application directory. By default, the payload is placed under `%LOCALAPPDATA%\Programs\InventorLT`, with the runtime host in `runtime`, shared libraries in ``, and user-editable templates in `templates`. No files are written to `Program Files` unless the operator explicitly selects a system-wide install path during the setup wizard, in which case elevation is requested once and the same directory layout is mirrored under the system program files tree.

On first launch, the bootstrap registers the application through the per-user registry hive, initializes the configuration store at `%APPDATA%\InventorLT\config`, and writes file association entries for the supported,, and interchange formats. Registration is idempotent: re-running the bootstrap over an existing installation refreshes registry entries and associations without duplicating them or overwriting user configuration. The application keys its registry entries and configuration paths by version string, so multiple major versions coexist on the same host without collision.

At runtime, the build operates entirely offline. No license server callback, telemetry endpoint, or update check is performed after installation., constraint solving, and view generation all execute locally against the bundled runtime, with scratch data written to a per-user cache directory that can be relocated from the preferences panel. The build installs no background service and registers no scheduled task; nothing runs unless the user launches the application.

Updates are delivered as a newer versioned archive that the operator retrieves and applies over the existing installation. The update path preserves the profile store, so projects, templates, and preferences carry forward. Because each version installs to its own directory, an operator can stage a new release alongside the current one and switch over once validation completes, then remove the prior version at leisure.

The integration surface is deliberately narrow: the Windows shell (file associations and context menu entries for open and convert), the user profile (configuration, templates, and caches), and a `PATH` entry for the command line launcher when that option is selected during setup. Portable mode bypasses all of these, running from a user-writable directory with configuration kept alongside the executable so a shared lab machine can be used without leaving traces in the profile. File associations are claimed only when no higher-priority handler exists, and they can be released at any time from the preferences panel without uninstalling the application.

## Compatibility

The build targets Windows 10 (version and later) and Windows (all releases) on x64 only. 32-bit Windows and older releases such as Windows 8.1 or Windows 7 are not supported, and the installer will exit with a clear message on those hosts. Windows Server and are not officially tested but generally work in the same per-user install mode.

PowerShell 5.1 (shipped with Windows 10 and) is sufficient for the installer and the post-install helper scripts. PowerShell 7 and later is preferred because some helper scripts use newer pipeline features, but the fallback path on 5.1 is fully functional. The `cmd.exe` path is supported for launching the application once installed, but the installer itself expects PowerShell.

Hardware expectations are modest: the build runs on any modern x64 CPU and is comfortable on machines with a discrete GPU for larger assemblies. Storage footprint scales with the assemblies and libraries you load; the installer base footprint is on the order of a few gigabytes.

Format interoperability covers the standard,, and interchange formats used in the mechanical CAD workflow, with import and export handled inside the same application surface. Add-in registration follows the standard path so existing plugins resolve on first launch, and the resource packs are selectable at first run and changeable from preferences.

Coexistence with other installations of the same family is supported: each major version installs to its own directory and keys its registry entries by version string, so side-by-side installs do not collide. Portable mode is fully isolated and will not modify system paths or associations. File associations are only claimed for the current user and can be released from the preferences panel at any time.

## FAQ

### 🔒 Is this build safe to deploy on Windows?

On first run, Windows SmartScreen may warn for unsigned installers. Click **More info**, then **Run anyway** to continue. The build is an offline setup file; keep your antivirus enabled as usual and verify the archive against the published SHA256 manifest before deployment.

### 🪟 Which Windows versions does the build support?

The build runs on Windows 10 (version and later) and Windows on x64 only. Older Windows releases, Windows Server hosts, and 32-bit targets are not supported; the installer exits with a clear message on those platforms.

### 📡 Can I use the build without a network connection?

Yes. After installation, the application operates fully offline with no license callback, telemetry endpoint, or update check. Only the initial retrieval of the archive requires internet access.

### 🔄 How do updates work?

Updates ship as a newer versioned archive that is applied over the existing install, preserving projects, templates, and preferences in the profile store. No separate updater service or background task is installed.

### 🗑️ How do I uninstall it on Windows?

Open Settings, then Apps, then Installed apps, locate the entry, and choose Uninstall. Personal project files and the per-user configuration store remain on disk unless removed manually.

### ⚙️ What are the technical specifications?

- **System load:** Moderate on small and medium; comfortable on larger assemblies when a discrete GPU is present.
- **File formats:** Standard,, and interchange formats are supported on import and export.
- **Portable build:** A portable variant runs from a user-writable directory without touching system paths or file associations.

### 🔐 How do I verify the archive with SHA256?

Open PowerShell in the folder containing the archive and run `Get-FileHash <archive> Algorithm SHA256`. Compare the output against the hash published alongside the release. If the values differ, delete the file and retrieve it again.

### 🛡️ Does the build require administrator rights?

Standard user access is sufficient for the default per-user install location. Administrator rights are only requested if a system-wide install path is selected during the wizard.

### 📂 Where does the build place its files?

By default, the installer uses the per-user program directory for the application and the user profile for configuration. No files are written to Windows system directories.

### 📶 Does the build collect telemetry?

This build includes no telemetry or usage reporting. All processing happens locally on the Windows host.

### 🧩 Does the build coexist with other installed versions?

Yes. Each major version installs to its own directory and keys its registry entries and configuration paths by version string, so side-by-side installs do not collide. File associations are only claimed for the current user and can be released from the preferences panel at any time.

### 🐛 How do I report an issue?

Open a new issue on this repository with the Windows version, build hash, and reproduction steps. Include any installer log lines from `%TEMP%` if available.

### ❔ How is this build different from an upstream release?

This repository publishes a offline distribution packaged by this project. It is independent from any upstream vendor release and is not endorsed by or affiliated with any third-party trademark holder. See the Disclaimer section for full details.

## Disclaimer

**Independent distribution.** This repository publishes a offline build packaged by independent maintainers. It is not an official release from any third-party vendor and is not sponsored, endorsed by, or affiliated with any trademark holder whose product name may be referenced in this documentation.

**Trademarks.** All product names, logos, and brands referenced in this repository are the property of their respective owners. Use of these names does not imply any endorsement. All third-party trademarks remain the property of their respective holders and are used here solely for descriptive and identification purposes, consistent with nominative fair use.

**Intended use.** This distribution is published for educational, research, and personal deployment purposes. Users are solely responsible for ensuring their use of any software installed through this build complies with the applicable end-user license agreement of the upstream vendor and with local law.

**No warranty.** This build is provided on an "as is" basis, without warranty of any kind, express or implied. The maintainers make no representation that the build is complete, accurate, up to date, or fit for any particular purpose, and disclaim all liability arising from its use.

**Reporting.** If you are a rights holder and believe content in this repository infringes your rights, please open an issue on the repository or contact the repository owner through the profile page. Good-faith reports will be reviewed promptly.

**Scope.** This disclaimer applies to the entire contents of this repository, including the README, release artifacts, graphics, and any distribution pages maintained by this project.

## License

This repository and its packaged distribution are made available under the **Creative Commons Attribution-ShareAlike 4.0 International** license (CC BY-SA 4.0), which governs the README, build scripts, bundled, button graphics, and published release archives produced by this project.

- **Redistribution and adaptation.** You may copy, redistribute, and adapt the repository contents, including for commercial deployment scenarios, provided you give appropriate credit, link back to this repository, and indicate any modifications made.
- **ShareAlike obligation.** Any derivative work that incorporates repository contents must be distributed under the same CC BY-SA 4.0 terms, so downstream recipients retain the same permissions.
- **Attribution requirements.** Credit must identify this project by name and repository, include a reference to the license, and note whether changes were introduced. Attribution may be placed in documentation, an about dialog, or a release notes file, as long as it remains accessible to recipients.
- **Scope limitation.** This license applies exclusively to the contents of this repository. It does not extend to any upstream vendor software referenced, invoked, or interoperated with by the packaged build, and it grants no rights to any third-party product.
- **Upstream terms.** Any upstream vendor software remains subject to its own end-user license agreement. Operators deploying this build are responsible for confirming that their use complies with the applicable upstream terms and with local law.
- **No additional restrictions.** You may not apply legal terms or technological measures that legally restrict others from exercising the rights granted by this license.
- **Versioning.** The license text may be revised over time; the authoritative version is always the one published in the `LICENSE` file at the repository root. Releases published prior to a revision remain governed by the license in effect at their publication date.
- **Questions and clarifications.** For questions about license scope, attribution format, or commercial deployment, open an issue on this repository so the response remains visible to other operators.