# Building Snipwell

Snipwell is a free, offline Windows 10 and 11 app that captures, annotates and records the screen, reads text from images on your PC, and shares screen content with AI assistants only with your permission.

How to build, test and package Snipwell from source. Everything here comes from the scripts and configuration in the repository. The source code is kept in a private repository; this page describes how the published builds are made. The current release is Snipwell 1.3.18.

- [1. What you are building](#1-what-you-are-building)
- [2. Requirements](#2-requirements)
- [3. Repository layout](#3-repository-layout)
- [4. Build the unpackaged app](#4-build-the-unpackaged-app)
- [5. Build the Store package (MSIX)](#5-build-the-store-package-msix)
- [6. Build gently on a shared PC](#6-build-gently-on-a-shared-pc)
- [7. Tests and checks](#7-tests-and-checks)
- [8. Signing](#8-signing)
- [9. Continuous integration](#9-continuous-integration)
- [10. Release checklist](#10-release-checklist)
- [11. Known rough edges](#11-known-rough-edges)

## 1. What you are building

Snipwell is three programs that ship together:

| Program | Written in | Built with |
| --- | --- | --- |
| `snipwell_core.dll`: the capture, editor and library engine | Rust | `cargo build` |
| `Snipwell.exe`: the app window and tray | C# (.NET 8, WinUI 3, Windows App SDK) | `dotnet publish` |
| `snipwell-mcp.exe`: the AI assistant connector | Rust | `cargo build -p snipwell-mcp` |

The Rust crate is `snipwell` and its library `snipwell_core`. Only the Group Policy key `Policies\Flick`, the `Flick.admx` and `Flick.adml` file names and older `.flick.json` tag files keep an earlier name, so existing policies and captures keep working.

```mermaid
flowchart LR
    R["Rust workspace"] --> D["snipwell_core.dll"]
    R --> M["snipwell-mcp.exe"]
    C["C# WinUI project<br/>ui/Snipwell"] --> S["Snipwell.exe<br/>self-contained"]
    D --> P["Staged folder<br/>dist/Snipwell-win-x64"]
    M --> P
    E --> P
    S --> P
    P --> Z["Zip"]
    P --> X["Snipwell.msix"]
    X --> U["Snipwell.msixupload"]
    class R,C core
    class D,M,E,S ext
    class P warn
    class Z,X,U safe
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

## 2. Requirements

On Windows 10 or 11 (x64):

- Rust (stable, installed with `rustup`) with the `x86_64-pc-windows-msvc` target. The repository's `rust-toolchain.toml` selects stable, adds rustfmt and clippy, and lists the MSVC and GNU Windows targets.
- .NET 8 SDK.
- The Windows 10/11 SDK 10.0.26100 (it provides MakeAppx and SignTool).
- Visual Studio Build Tools with the C++ workload (the MSVC linker).

The WinUI shell is pinned to **Windows App SDK 1.7.260224002**. Do not upgrade it without testing. The repository notes that 1.8 fails on some Windows builds and that the XAML compiler in 1.6 fails silently.

## 3. Repository layout

| Path | What is there |
| --- | --- |
| `src/` | The Rust core (crate `snipwell`, library `snipwell_core`) |
| `crates/snipwell-mcp/` | The connector: `src/`, `tests/`, `input-api-allowlist.txt`, `build.rs` |
| `ui/Snipwell/` | The WinUI 3 app (`Snipwell.csproj` builds `Snipwell.exe`) |
| `packaging/` | `build-winui.ps1`, `build-store.ps1`, smoke and screenshot scripts, `msix/` (manifest and assets), `inno/` (the installer script), `admx/` (policy templates), `wix/` |
| `store/` | Store listing and submission notes |
| `docs/` | Documentation, including these guides |
| `.cargo/config.toml` | Linker hardening flags |
| `deny.toml` | Dependency policy for `cargo deny` |
| `.github/workflows/windows-release.yml` | The CI workflow |

The Rust workspace has two members: the root crate and `crates/snipwell-mcp`. The release profile uses link-time optimisation, one codegen unit, opt-level 3, stripped symbols and no debug info.

## 4. Build the unpackaged app

`packaging\build-winui.ps1` does the whole job in a PowerShell session at the repository root:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File packaging\build-winui.ps1
```

Optional parameters are `-Configuration` (default `Release`) and `-OutDir` (default `dist/Snipwell-win-x64`).

```mermaid
flowchart TD
    A["rustup target add<br/>x86_64-pc-windows-msvc"] --> B["cargo build (release)<br/>core: snipwell_core.dll and snipwell-mcp.exe"]
    B --> C["cargo build (release)<br/>-p snipwell-mcp"]
    C --> D["Copy snipwell_core.dll into<br/>ui/Snipwell/Native"]
    D --> E["dotnet restore, then dotnet publish<br/>self-contained, win-x64, ReadyToRun"]
    E --> F["Copy the dll and<br/>snipwell-mcp.exe beside Snipwell.exe"]
    F --> G["Stage output folder"]
    G --> H["Zip and write a SHA-256 file"]
    class A,B,C,D,E,F,G core
    class H safe
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

What it does, in order:

1. Adds the MSVC target and builds the Rust core in release mode.
2. Builds `snipwell-mcp` in release mode.
3. Copies `snipwell_core.dll` into `ui\Snipwell\Native`.
4. Runs `dotnet publish` for `win-x64`, self-contained, with `WindowsPackageType=None` and `WindowsAppSDKSelfContained=true` into `_publish_snipwell`. It stops with an error if `Snipwell.exe` is missing.
5. Copies the DLL and `snipwell-mcp.exe` into the same folder and deletes any `.pdb` or `.map` file.
6. Stages the result in the output folder, zips it, and writes a SHA-256 checksum next to the zip.

To check a download or your own zip: `Get-FileHash -Algorithm SHA256 <zip>`.

## 5. Build the Store package (MSIX)

First build the Rust parts in release mode (the script looks for `snipwell_core.dll` and `snipwell-mcp.exe` under `target\x86_64-pc-windows-msvc\release` and stops with a clear message if they are missing):

```powershell
rustup target add x86_64-pc-windows-msvc
cargo build --release --target x86_64-pc-windows-msvc
cargo build --release --target x86_64-pc-windows-msvc -p snipwell-mcp
powershell -NoProfile -ExecutionPolicy Bypass -File packaging\build-store.ps1
```

Output goes to `dist\`:

| Output | Use |
| --- | --- |
| `Snipwell-win-x64\` and `Snipwell-win-x64.zip` | The unpackaged build |
| `msix-layout\` | The folder that is packed into the MSIX |
| `Snipwell.msix` | The unsigned package. Sign it for local installs ([section 8](#8-signing)) |
| `Snipwell.msixupload` | For the Store upload. It contains the unsigned MSIX |

```mermaid
flowchart TD
    A["dotnet publish<br/>self-contained, -m:1"] --> B["Copy snipwell_core.dll,<br/>snipwell-mcp.exe,<br/>user docs"]
    B --> C["Delete every .pdb"]
    C --> D["dist/Snipwell-win-x64<br/>and zip"]
    D --> E["Copy into msix-layout<br/>with AppxManifest.xml and Assets"]
    E --> F{"MakeAppx found?"}
    F -->|"yes"| G["MakeAppx pack<br/>Snipwell.msix"]
    G --> H["Zip it as<br/>Snipwell.msixupload"]
    F -->|"no"| I["Stop with the zip only.<br/>Install the Windows SDK"]
    H --> J["dotnet list package<br/>vulnerable check"]
    class A,B,C,D,E core
    class F warn
    class G,H,J safe
    class I bad
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

Notes:

- **NuGet sources.** The script restores from a default feed that is set at the top of `build-store.ps1` and falls back to nuget.org. To choose another primary feed, set `KC_NUGET_SOURCE` first:

  ```powershell
  $env:KC_NUGET_SOURCE = 'https://api.nuget.org/v3/index.json'
  ```
- **Version and identity.** The package version is `1.3.0.0` in `packaging\msix\AppxManifest.xml`. Raise it for every Store submission. The manifest's identity name and publisher are placeholders for local builds. Before uploading, replace them with the values Partner Center shows under Product identity.
- **What the manifest declares.** The app `Snipwell` with a start-up task, and a second, hidden app `SnipwellMcp` with the `snipwell-mcp.exe` execution alias. See [ARCHITECTURE.md](ARCHITECTURE.md#9-packaging-one-msix-two-entries).
- **No debug symbols.** The Rust release profile strips symbols and has no debug info (LTO, one codegen unit), local paths are remapped, and debug-level logging is compiled out. The .NET build makes no PDB, the WinUI app is published trimmed, and the scripts delete any `.pdb` or `.map` file before packing.
- Files from `docs\` (not its sub-folders) are copied into a `Docs` folder in the package.
- The script submits nothing anywhere.

## 6. Build gently on a shared PC

Builds can use a lot of CPU and memory. If you build on a PC you are also working on, limit them:

- Run the shell at below-normal priority: `(Get-Process -Id $PID).PriorityClass = 'BelowNormal'` in the PowerShell session before building.
- Limit Rust to two parallel jobs: `cargo build --release -j 2 ...`.
- `build-store.ps1` already runs `dotnet publish` with `-m:1` (one MSBuild node). Keep it that way.
- Build one thing at a time rather than running the two scripts together.

## 7. Tests and checks

```mermaid
flowchart LR
    A["cargo fmt (check only)"] --> B["cargo clippy<br/>warnings as errors"]
    B --> C["cargo test"]
    C --> D["No-input-injection scan<br/>(part of the connector tests)"]
    D --> E["cargo audit and<br/>cargo deny"]
    E --> F["dotnet list package<br/>vulnerable check"]
    F --> G["Smoke test of the<br/>built app"]
    class A,B,C,D core
    class E,F,G safe
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

### Rust

```powershell
cargo fmt --all -- --check
cargo clippy --release --target x86_64-pc-windows-msvc --all-targets
cargo test --release --target x86_64-pc-windows-msvc
cargo audit
```

In a Cargo workspace, a plain `cargo test` in the root tests only the root package. To test the connector as well, add `--workspace`, or test it on its own:

```powershell
cargo test -p snipwell-mcp
```

For the v1.3 source, `cargo test -p snipwell-mcp` ran **123 tests in the library plus 2 in the no-input-injection scan, all passing**. They use a fake backend, so they need no screen. They cover each tool, consent, rate limits, policy, the sandbox, the audit log, idempotency and the client-connect code.

### The no-input-injection scan

`crates/snipwell-mcp/tests/no_input_injection.rs` reads every source file of the connector and fails if it finds a Windows interface for sending input, changing focus, driving the UI, controlling other processes or using the network, unless the use is listed in `input-api-allowlist.txt`. A stale allow-list entry also fails the test. Details: [SECURITY.md](SECURITY.md#10-the-input-injection-ban-and-the-build-time-scan). The scan covers the connector only, not the app.

### Cross-checking the connector from another system

The connector's Windows code can be type-checked and linted from a Linux or macOS machine with the GNU Windows target:

```bash
rustup target add x86_64-pc-windows-gnu
cargo check  -p snipwell-mcp --target x86_64-pc-windows-gnu --all-targets
cargo clippy -p snipwell-mcp --target x86_64-pc-windows-gnu --all-targets -- -D warnings
```

This checks the code. It does not produce a release build. Use MSVC for releases (the GNU notes in `.cargo/config.toml` say the same).

### Hardening flags

For the MSVC target, `.cargo/config.toml` adds linker flags: ASLR (`/DYNAMICBASE`), high-entropy addresses (`/HIGHENTROPYVA`), DEP (`/NXCOMPAT`), Control Flow Guard (`/GUARD:CF`) and CET shadow stack (`/CETCOMPAT`).

### Supply chain

`deny.toml` sets the dependency policy for `cargo deny`. `cargo audit` checks the Rust lockfile for known problems. `dotnet list package --vulnerable --include-transitive` checks the NuGet packages (`build-store.ps1` runs it and prints the result; it is informational there). The connector uses the MCP library with only the server, macros, standard-input/output transport, schema and base64 features. It has no network transport.

## 8. Signing

- **Local test installs only:** sign the MSIX with a self-signed test certificate that is trusted on that PC (in LocalMachine\TrustedPeople), then install it:

  ```powershell
  signtool sign /fd SHA256 /sha1 <test-cert-thumbprint> /s My dist\Snipwell.msix
  Add-AppxPackage dist\Snipwell.msix
  ```
- **For the Store, do not sign.** Upload `Snipwell.msixupload`. The Store signs the package with its own certificate.
- **Never commit or ship a certificate** (`.pfx` or `.cer`) or its password.

Snipwell releases are not Authenticode-signed at the time of writing.

## 9. Continuous integration

The workflow `.github/workflows/windows-release.yml` runs on pushes, tags beginning with `v`, pull requests and manual runs.

```mermaid
flowchart TD
    T["Push, tag v*,<br/>pull request"] --> W["Job: Windows build<br/>windows-latest"]
    T --> U["Job: supply chain<br/>ubuntu-latest"]
    W --> W1["fmt check, clippy,<br/>cargo build (release)"]
    W1 --> W2["cargo audit, cargo deny,<br/>CycloneDX SBOM (Rust)"]
    W2 --> W3["packaging/build-winui.ps1"]
    W3 --> W4["NuGet vulnerability check<br/>and SBOM"]
    W4 --> W5["Smoke test of the app,<br/>connector --version check"]
    W5 --> W6["Upload zip, checksum,<br/>SBOMs, screenshots"]
    U --> U1["cargo deny check<br/>cargo audit"]
    class T,W,U core
    class W1,W2,W3,W4,W5,U1 ext
    class W6 safe
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

The workflow checks formatting and lints, builds, audits dependencies, makes software bills of materials in CycloneDX format, builds the app with `build-winui.ps1` and runs smoke tests. It does not run `cargo test`, so run the tests yourself before a release.

## 10. Release checklist

```mermaid
flowchart LR
    A["Update CHANGELOG<br/>and version numbers"] --> B["Build and test<br/>(sections 4 to 7)"]
    B --> C["Install the signed test MSIX<br/>and smoke-test"]
    C --> D["Windows App Certification<br/>Kit (store/WACK.md)"]
    D --> E["Upload Snipwell.msixupload<br/>in Partner Center"]
    E --> F["Tag the release and publish<br/>the zip with its SHA-256"]
    class A,B,C,D core
    class E,F safe
    classDef core fill:#E8F1FF,stroke:#2F6FDB,stroke-width:1.5px,color:#0B1F44
    classDef safe fill:#E6F6EC,stroke:#2E8B57,stroke-width:1.5px,color:#0B3D20
    classDef warn fill:#FFF4DB,stroke:#D18A00,stroke-width:1.5px,color:#4A3200
    classDef bad fill:#FDE8E8,stroke:#C73B3B,stroke-width:1.5px,color:#4A0F0F
    classDef ext fill:#F1F1F4,stroke:#6B6B7B,stroke-width:1.5px,color:#222233
```

1. Update [CHANGELOG.md](../CHANGELOG.md) and the package version.
2. Build as above and install the signed test MSIX. Smoke-test a capture, the editor, a recording, and the assistant connection (connect an assistant, turn on access, capture a window, check the prompt and the activity log).
3. Run the Windows App Certification Kit on the MSIX (see `store/WACK.md`).
4. Upload `dist\Snipwell.msixupload` using `docs/STORE_LISTING.md` and [PRIVACY.md](../PRIVACY.md).

## 11. Known rough edges

- The CI workflow's clippy step allows some lint groups (`-A dead_code -A unused` and the unwrap lints).
- GNU cross-checks do not produce release binaries.
