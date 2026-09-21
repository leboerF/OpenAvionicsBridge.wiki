# Developer and Build Guide

> Version scope: **OpenAvionicsBridge 1.0.0-rc3**

This page describes how to build the current OpenAvionicsBridge Windows application from source and explains the relevant parts of the repository.

OpenAvionicsBridge is written in Go and uses the native Win32 API directly. The current project has no external Go module dependencies.

---

# Repository structure

The rc3 source tree contains the bridge core, aircraft adapter implementation, renderer, Windows GUI and resource build tooling.

Important files include:

```text
OpenAvionicsBridge/
│
├── adapter_wasm_windows.go
├── engine_windows.go
├── main_windows.go
├── profiles.go
├── renderer.go
├── websocket.go
├── winproc_windows.go
│
├── profiles.example.json
├── go.mod
│
├── OpenAvionicsBridge.ico
│
├── tools/
│   └── build-windows-resources.py
│
├── docs/
│   └── ...
│
├── README.md
├── LICENSE
└── CHANGELOG.md
```

Unit tests currently include files such as:

```text
renderer_test.go
websocket_test.go
profiles_test.go
```

---

# Development requirements

The current module declares:

```text
Go 1.23
```

in `go.mod`.

For a complete release build with icon and Windows VERSIONINFO, the recommended toolchain is:

```text
Go 1.23 or later
Python 3
clang
```

The `clang` installation must support:

```text
x86_64-w64-windows-gnu
```

because the Windows resource builder generates an AMD64 COFF resource object.

---

# Go module

The module is defined as:

```go
module github.com/leboerF/OpenAvionicsBridge

go 1.23
```

The project currently has no third-party Go dependencies.

That means a normal source build does not require downloading an external WebSocket or Windows library.

The relevant functionality is implemented inside the repository itself.

---

# Clone the repository

```bash
git clone https://github.com/leboerF/OpenAvionicsBridge.git
cd OpenAvionicsBridge
```

Check the currently selected branch:

```bash
git branch --show-current
```

For the normal public source tree this should currently be:

```text
main
```

---

# Run the tests

Before building a release executable:

```bash
go test ./...
```

This runs the available Go unit tests.

For development changes, this should be the first basic verification step before creating a release build.

---

# Windows resource generation

OpenAvionicsBridge embeds:

```text
application icon
Windows VERSIONINFO
product name
file version
product version
copyright
publisher identifier
```

The source icon is:

```text
OpenAvionicsBridge.ico
```

The resource builder is:

```text
tools/build-windows-resources.py
```

Run it from the repository root:

```bash
python tools/build-windows-resources.py
```

The script generates:

```text
resource_windows_amd64.syso
```

Go automatically links `.syso` files for the target platform when building the package.

The generated resource object is intentionally treated as build output rather than primary source.

---

# Resource build internals

The resource script performs several jobs.

It parses the multi-resolution `.ico` file, creates Windows icon resources, generates a VERSIONINFO structure and then creates an AMD64 COFF resource object using `clang`.

The target used by the script is:

```text
x86_64-w64-windows-gnu
```

The current VERSIONINFO contains values equivalent to:

```text
CompanyName       leboerF
FileDescription   OpenAvionicsBridge
InternalName      OpenAvionicsBridge
LegalCopyright    © 2026 leboerF
OriginalFilename  OpenAvionicsBridge.exe
ProductName       OpenAvionicsBridge
Comments          MSFS avionics hardware bridge · MIT License
```

The version is also embedded as:

```text
FileVersion
ProductVersion
```

---

# Setting the resource version

The resource script currently defaults to:

```text
1.0.0-rc3
```

You can override this using the environment variable:

```text
OAB_VERSION
```

On Linux/macOS-style shells:

```bash
OAB_VERSION=1.0.0-rc3 python tools/build-windows-resources.py
```

In PowerShell:

```powershell
$env:OAB_VERSION = "1.0.0-rc3"
python tools/build-windows-resources.py
```

For a future final release:

```powershell
$env:OAB_VERSION = "1.0.0"
python tools/build-windows-resources.py
```

The numeric Windows version is derived from the numeric part before a prerelease suffix.

For:

```text
1.0.0-rc3
```

the numeric file version is based on:

```text
1.0.0.0
```

while the full prerelease string remains available in the textual VERSIONINFO fields.

---

# Build the Windows executable

After generating the resource object:

```bash
GOOS=windows GOARCH=amd64 CGO_ENABLED=0 go build -trimpath \
  -ldflags="-s -w -H=windowsgui -X main.appVersion=1.0.0-rc3" \
  -o OpenAvionicsBridge.exe .
```

On PowerShell, the same command can be written as:

```powershell
$env:GOOS = "windows"
$env:GOARCH = "amd64"
$env:CGO_ENABLED = "0"

go build -trimpath `
  -ldflags="-s -w -H=windowsgui -X main.appVersion=1.0.0-rc3" `
  -o OpenAvionicsBridge.exe .
```

---

# Build flags explained

The current release command uses:

```text
-trimpath
```

This removes local source-directory prefixes from paths stored in the compiled binary and helps make release binaries less dependent on the build machine's filesystem layout.

The linker flags are:

```text
-s
-w
-H=windowsgui
-X main.appVersion=1.0.0-rc3
```

## `-s`

Omits the symbol table from the resulting executable.

## `-w`

Omits DWARF debugging information.

Together, `-s -w` reduce release-binary size.

They are useful for release builds but can make low-level debugging more difficult.

For a development/debug build, they can be omitted.

## `-H=windowsgui`

Builds the executable as a Windows GUI subsystem application.

This prevents a separate console window from opening when the native Win32 GUI starts.

## `-X main.appVersion=...`

Sets the Go variable:

```go
main.appVersion
```

at link time.

This is the application version shown and written by the running program.

It should match the version embedded by the Windows resource build.

---

# Keep both version values synchronized

There are currently two relevant version sources during a release build:

```text
OAB_VERSION
```

for Windows VERSIONINFO, and:

```text
-X main.appVersion=...
```

for the Go application.

For example:

```powershell
$version = "1.0.0-rc3"

$env:OAB_VERSION = $version
python tools/build-windows-resources.py

$env:GOOS = "windows"
$env:GOARCH = "amd64"
$env:CGO_ENABLED = "0"

go build -trimpath `
  -ldflags="-s -w -H=windowsgui -X main.appVersion=$version" `
  -o OpenAvionicsBridge.exe .
```

Using one shell variable reduces the risk of producing an executable where the GUI and Windows file properties show different versions.

---

# Native Windows build

When building directly on Windows with a Windows Go installation, the environment can usually remain:

```text
GOOS=windows
GOARCH=amd64
```

A normal release build can therefore be performed in PowerShell from the repository root.

Example:

```powershell
$version = "1.0.0-rc3"

go test ./...

$env:OAB_VERSION = $version
python tools/build-windows-resources.py

go build -trimpath `
  -ldflags="-s -w -H=windowsgui -X main.appVersion=$version" `
  -o OpenAvionicsBridge.exe .
```

---

# Cross-compiling from another operating system

The current Go code is Windows-specific, but Go can still compile it from another operating system by explicitly setting:

```text
GOOS=windows
GOARCH=amd64
CGO_ENABLED=0
```

The Windows resource step still requires a `clang` installation capable of generating:

```text
x86_64-w64-windows-gnu
```

COFF objects.

A compile-only test can be performed with:

```bash
GOOS=windows GOARCH=amd64 CGO_ENABLED=0 go test -c .
```

This verifies that the Windows target compiles even when the resulting executable cannot be run on the current host.

---

# Development build

For source debugging, it may be preferable not to strip symbols.

Example:

```bash
GOOS=windows GOARCH=amd64 CGO_ENABLED=0 \
go build \
  -ldflags="-X main.appVersion=dev" \
  -o OpenAvionicsBridge-dev.exe .
```

Removing:

```text
-s -w
```

keeps more debugging information in the executable.

---

# Generated files

The following files should generally be treated as generated build artifacts:

```text
resource_windows_amd64.syso
OpenAvionicsBridge.exe
release ZIP archives
```

They do not need to be used as the canonical source representation of the project.

The canonical resource inputs are:

```text
OpenAvionicsBridge.ico
tools/build-windows-resources.py
```

---

# Aircraft profiles during development

The executable contains built-in aircraft profiles.

For development and compatibility testing, an optional:

```text
profiles.json
```

can be placed next to:

```text
OpenAvionicsBridge.exe
```

At startup, the external profile file is merged with the built-in profiles.

A profile with a new ID:

```text
adds another profile
```

A profile using an existing ID:

```text
overrides that built-in profile
```

This allows aircraft-layout experiments without immediately recompiling the application.

Example structure:

```json
{
  "profiles": [
    {
      "id": "example-aircraft-build",
      "adapter": "wasm-linear-memory-cdu-v1",
      "manufacturer": "Example Manufacturer",
      "aircraft": "Example Aircraft",
      "displayName": "Example Aircraft Test Profile"
    }
  ]
}
```

A real WASM profile also needs the required exports, CDU memory layouts and output endpoints.

See:

```text
profiles.example.json
```

and:

```text
docs/ADDING-AIRCRAFT.md
```

for the current format.

---

# Adding another aircraft adapter

The current aircraft acquisition abstraction is:

```go
type aircraftAdapter interface {
    ID() string
    TryAttach(
        h processHandle,
        p *aircraftProfile,
        mods []winModule,
    ) (*aircraftAttachment, string, error)
}
```

The first implementation is:

```text
wasm-linear-memory-cdu-v1
```

A new manufacturer does not necessarily require changes to the complete application.

If the aircraft exposes compatible WASM text buffers, a new profile may be enough.

If it exposes display data through another mechanism, a new adapter can be created while reusing:

```text
GUI
logging
normalized CDU frame
MobiFlight output
settings
connection recovery
```

---

# CDU renderer

The normalized display is defined in `renderer.go`.

Current model:

```go
type cell struct {
    Ch   string
    Size int
}

type displayFrame struct {
    Rows  [14]string
    Cells [336]cell
}
```

The current convention is:

```text
Size 0 = large
Size 1 = small
```

Aircraft-specific memory structures should ideally be converted into this normalized form before being sent to output transports.

This keeps future hardware integrations independent of a specific aircraft's internal memory format.

---

# Release testing

Before publishing a build, the minimum useful development checks are:

1. Run `go test ./...`.
2. Generate the Windows resources with the intended version.
3. Build the Windows x64 executable.
4. Check the Windows file properties and embedded icon.
5. Start MSFS and verify process detection.
6. Test a verified aircraft profile.
7. Compare the external CDU with the in-sim display.
8. Test both Captain and First Officer.
9. Restart MobiFlight while the bridge is running and verify automatic reconnection.
10. Check `compatibility-report.txt`.
11. Test on a second system when making portability-related changes.

For rc3 specifically, testing on another computer is important because the runtime-module discovery logic was changed to remove the dependency on one exact generated DLL filename.

---

# Runtime diagnostics

Logs are written below:

```text
%LOCALAPPDATA%\OpenAvionicsBridge\logs
```

The compatibility report is:

```text
%LOCALAPPDATA%\OpenAvionicsBridge\logs\compatibility-report.txt
```

When developing a new aircraft profile or adapter, these files should be checked before assuming that the renderer or output transport is responsible for a failure.

---

# SmartScreen and signing

The current public release candidate is unsigned.

An unsigned binary may trigger a Windows SmartScreen reputation warning even when it was built correctly.

The embedded:

```text
icon
VERSIONINFO
product name
copyright
```

improve executable metadata but are not a substitute for Authenticode code signing.

---

# Relevant source files

Repository:

https://github.com/leboerF/OpenAvionicsBridge

Go module:

https://github.com/leboerF/OpenAvionicsBridge/blob/main/go.mod

Windows resource builder:

https://github.com/leboerF/OpenAvionicsBridge/blob/main/tools/build-windows-resources.py

Renderer:

https://github.com/leboerF/OpenAvionicsBridge/blob/main/renderer.go

Aircraft profiles:

https://github.com/leboerF/OpenAvionicsBridge/blob/main/profiles.go

WASM adapter:

https://github.com/leboerF/OpenAvionicsBridge/blob/main/adapter_wasm_windows.go