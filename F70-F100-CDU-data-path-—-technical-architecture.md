F70/F100 CDU data path — technical architecture
> Applies to OpenAvionicsBridge `1.0.0-rc2`.
>
> The current reader is verified against the analyzed Just Flight F100 Professional 1.3 build. The same profile is intended for the F70, but F70 compatibility should be treated as unverified until it has been tested against the same runtime module/build.
Overview
OpenAvionicsBridge does not obtain the Fokker CDU through SimConnect, LVars, a browser/HTML gauge, screen capture, OCR, or image scaling.
For the current Just Flight F70/F100 integration, the bridge reads the CDU's already-prepared text buffers directly from the aircraft WASM runtime memory inside the running Microsoft Flight Simulator process. It then reconstructs the CDU as a normalized 24 × 14 character display and sends that display to MobiFlight's WinWing CDU WebSocket endpoint.
```mermaid
flowchart LR
    A[Microsoft Flight Simulator 2024] --> B[Loaded F70/F100 WASM runtime module]
    B --> C[WASM linear-memory pointer]
    C --> D[CDU title / label / large / small / scratchpad buffers]
    D -->|ReadProcessMemory only| E[OpenAvionicsBridge reader]
    E --> F[32-bit character decoding]
    F --> G[24 x 14 normalized CDU frame]
    G --> H[MobiFlight JSON serialization]
    H --> I[Local WebSocket]
    I --> J[MobiFlight]
    J --> K[WinWing MCDU]
```
The simulator side is strictly read-only. OpenAvionicsBridge opens the MSFS process with `PROCESS_VM_READ | PROCESS_QUERY_INFORMATION`; it does not request process write access and does not call `WriteProcessMemory`.
---
1. Detecting Microsoft Flight Simulator
The Windows reader uses the Tool Help API (`CreateToolhelp32Snapshot`) to enumerate running processes. It currently accepts these process names:
`FlightSimulator2024.exe`
`FlightSimulator.exe`
`MicrosoftFlightSimulator.exe`
When the bridge is not attached, process/module discovery is throttled to approximately once per second. Once attached, it does not continuously enumerate all system processes; the regular memory reads effectively act as the liveness check.
---
2. Finding and validating the aircraft runtime module
The F70/F100 CDU is implemented in Just Flight's WASM code. In the analyzed simulator build, the relevant running WASM instance is represented inside the MSFS process by a loaded runtime module named:
```text
m14f2f2d272d86b96_0.dll
```
OpenAvionicsBridge enumerates the modules loaded into the MSFS process with `Module32FirstW` / `Module32NextW` and searches for a module name defined by the active aircraft build profile.
Finding a module with the expected name is not sufficient. Memory offsets are build-specific, so the bridge hashes the backing module file with SHA-256 and compares it to the hash stored in the profile.
Current built-in profile:
```text
Profile ID:      jf-f100-1.3-analyzed
Display name:    Just Flight F70/F100 Professional - compatible 1.3 build
Runtime module:  m14f2f2d272d86b96_0.dll
SHA-256:         04ec747e90bb07e88a55e977856d47d5dd0cfc5a7cbee0e899ae2770b6cace87
```
If the module name matches but the hash does not, OpenAvionicsBridge does not continue with the known offsets. The GUI reports the unknown SHA-256 and waits for a supported profile. This prevents an aircraft update from silently turning old offsets into reads from unrelated memory.
The calculated hashes are cached for the lifetime of the bridge process, so the DLL is not re-hashed every 100 ms.
---
3. Obtaining the WASM linear-memory base address
The CDU offsets used by the bridge are offsets inside the aircraft's WASM linear memory, not normal offsets relative to the Windows DLL image.
For the verified build, the runtime module contains a pointer to the WASM linear memory at this module-relative RVA:
```text
Linear-memory pointer RVA: 0x417040
```
After the runtime module has been validated, the bridge:
opens the MSFS process read-only;
calculates `moduleBase + 0x417040`;
reads an unsigned 64-bit value from that address;
treats that value as the base address of the F70/F100 WASM linear memory.
Conceptually:
```text
MSFS virtual address space

runtime module base
       |
       + 0x417040
       |
       v
+----------------------+       contains an 8-byte pointer
| WASM memory pointer  | ------------------------------------+
+----------------------+                                     |
                                                             v
                                                   +-------------------+
                                                   | WASM linear memory|
                                                   +-------------------+
                                                             |
                                               CDU offsets are relative
                                               to this address
```
A basic sanity check rejects implausibly small pointer values before the bridge begins reading the CDU buffers.
---
4. CDU memory layout used by the current profile
The Fokker CDU display is not stored as one ready-made 24 × 14 text array. The bridge reads several separate text layers and combines them.
Captain CDU
Buffer	WASM linear-memory offset	Bytes read
Title layer A	`0x1805F0`	`0x60`
Title layer B	`0x1806B0`	`0x60`
Label layer	`0x180770`	`0x480`
Large-text layer	`0x181070`	`0x480`
Small-text layer	`0x181970`	`0x480`
Scratchpad	`0x182270`	`0x60`
First Officer CDU
Buffer	WASM linear-memory offset	Bytes read
Title layer A	`0x180650`	`0x60`
Title layer B	`0x180710`	`0x60`
Label layer	`0x180BF0`	`0x480`
Large-text layer	`0x1814F0`	`0x480`
Small-text layer	`0x181DF0`	`0x480`
Scratchpad	`0x1822D0`	`0x60`
A complete sample therefore reads 3,744 bytes from MSFS in six small `ReadProcessMemory` calls. At the current 10 Hz sampling rate this is only about 36.6 KiB/s of simulator memory data.
---
5. Character encoding
Each Fokker CDU text field contains a maximum of 24 characters. A character occupies four bytes in the analyzed WASM memory layout.
OpenAvionicsBridge interprets each character as a little-endian 32-bit Unicode code point:
```text
24 characters × 4 bytes = 96 bytes = 0x60
```
Strings are terminated at the first zero code point.
This is why a `0x60` buffer corresponds to one 24-character field.
The three `0x480` display-layer buffers contain twelve such fields:
```text
0x480 / 0x60 = 12 fields
```
Those twelve fields are interpreted as:
```text
index 0..5   = left side, LSK 1..6 rows
index 6..11  = right side, RSK 1..6 rows
```
They are therefore not twelve consecutive screen rows. They are six left/right field pairs that must be placed onto six physical CDU rows.
---
6. Special-character translation
Some characters used internally by the Fokker do not directly correspond to the glyph expected by the WinWing display. The current renderer performs a small translation step:
Source code point	Output
`0x7E` (`~`)	`☐`
`0x7D` (`}`)	`→`
`0x7B` (`{`)	`↑`
`0x7C` (`	`)
`0x2B26`	`°`
`0x25A1`	`☐`
NUL / ordinary space / NBSP	space
Invalid Unicode scalar values are converted to a blank space rather than being forwarded to the hardware.
The selectable-field square (`☐`) is always emitted with the small WinWing font. This is a presentation adjustment made after comparing the hardware output to the in-cockpit Fokker CDU.
---
7. Reconstructing the 24 × 14 display
The normalized internal display consists of:
```go
type cell struct {
    Ch   string
    Size int // 0 = large, 1 = small
}

type displayFrame struct {
    Rows  [14]string
    Cells [336]cell
}
```
`336` cells are simply:
```text
24 columns × 14 rows = 336 cells
```
The screen is reconstructed in this order:
```text
row  0       title
row  1       L/R label 1
row  2       L/R value 1
row  3       L/R label 2
row  4       L/R value 2
...
row 11       L/R label 6
row 12       L/R value 6
row 13       scratchpad
```
For each of the six LSK/RSK pairs:
the label layer is rendered onto the label row with the small font;
the large-text layer is rendered onto the following value row with the large font;
the small-text layer is then rendered onto the same value row with the small font;
left fields start at column 0;
right fields are right-aligned to column 23;
spaces in a layer do not overwrite an already populated cell.
The title buffers are currently both rendered on row 0 using the small WinWing font. The scratchpad is rendered on row 13 using the large font.
This composition step is important: copying any individual `0x480` buffer directly would not produce the CDU seen in the cockpit.
---
8. Internal normalized frame vs. hardware output
After reconstruction, the aircraft-specific memory format is no longer relevant to the output side. Internally the bridge has two useful representations:
Plain rows
```text
[14]string
```
Each string represents one 24-character CDU row. This is what the GUI preview uses.
Per-cell representation
```text
[336]cell
```
Each cell contains the character and the large/small font state. This is the representation currently used for the WinWing output.
This separation is intentional. A future generic WebSocket, JSON, plain-text, serial, HID, Raspberry Pi or DIY MCDU output can consume the normalized frame without knowing anything about Fokker WASM offsets.
---
9. Conversion to the MobiFlight / WinWing payload
The current WinWing transport flattens the 24 × 14 frame in row-major order and serializes every cell as:
```json
["character", "g", fontSize]
```
where:
```text
"g" = current green display color
0   = large font
1   = small font
```
The complete message has this form:
```json
{
  "Target": "Display",
  "Data": [
    [" ", "g", 0],
    ["I", "g", 1],
    ["N", "g", 1],
    ["I", "g", 1],
    ["T", "g", 1]
  ]
}
```
The real `Data` array always contains 336 entries.
OpenAvionicsBridge does not send a bitmap of the cockpit CDU. MobiFlight/WinWing receives characters and font-size states and performs the final rendering on the hardware display.
---
10. WebSocket transport
The bridge connects locally to MobiFlight using these endpoints:
```text
Captain:       ws://localhost:8320/winwing/cdu-captain
First Officer: ws://localhost:8320/winwing/cdu-co-pilot
```
The WebSocket client is implemented directly in OpenAvionicsBridge without a third-party Go WebSocket dependency. It performs the RFC 6455 HTTP upgrade, validates `Sec-WebSocket-Accept`, masks client-to-server frames, detects socket closure and responds to WebSocket ping frames with pong frames.
There is deliberately no separate application-level ping loop.
Instead, the current CDU frame itself acts as the health traffic:
CDU memory is sampled every 100 ms (10 Hz);
a changed frame is sent immediately on the next sample;
if nothing changes, the current frame is resent every 2 seconds as a safety refresh;
failed MobiFlight connections are retried approximately every 2 seconds;
WebSocket writes use a 1.2 second timeout so a blocked local socket cannot indefinitely stall the bridge worker.
The two-second refresh therefore does not mean that CDU changes have a two-second delay.
---
11. Failure and recovery behavior
The bridge is designed to fail closed when its assumptions are no longer valid.
Unsupported aircraft build
If the expected runtime module is present but its SHA-256 does not match the profile, no CDU memory offsets are used. The application waits for a compatible profile/build.
Simulator closes or memory becomes invalid
If `ReadProcessMemory` fails, the bridge closes its MSFS handle and MobiFlight socket, logs the error and returns to detection mode.
MobiFlight is not running
The aircraft reader can continue reconstructing the CDU and updating the local preview. The WebSocket connection is retried periodically until MobiFlight becomes available.
Privilege mismatch
If MSFS is running elevated and Windows prevents normal module/process access, OpenAvionicsBridge may also need to be run at the same privilege level.
---
12. Build profiles
The Fokker implementation is intentionally protected by a build profile instead of assuming that the same offsets are valid forever.
The built-in profile contains:
one or more runtime module names;
the expected module SHA-256;
the RVA of the WASM linear-memory pointer;
Captain CDU buffer offsets;
First Officer CDU buffer offsets;
output WebSocket URLs.
For development, an optional `profiles.json` placed next to the executable can replace the built-in profile list. Its current structure is equivalent to:
```json
{
  "profiles": [
    {
      "id": "example-build",
      "displayName": "Example aircraft build",
      "moduleNames": ["runtime-module.dll"],
      "moduleSha256": "...",
      "linearMemoryExportRva": 0,
      "captain": {
        "titleLarge": 0,
        "titleSmall": 0,
        "labelLayer": 0,
        "largeLayer": 0,
        "smallLayer": 0,
        "scratchpad": 0,
        "url": "ws://localhost:8320/winwing/cdu-captain"
      },
      "copilot": {
        "titleLarge": 0,
        "titleSmall": 0,
        "labelLayer": 0,
        "largeLayer": 0,
        "smallLayer": 0,
        "scratchpad": 0,
        "url": "ws://localhost:8320/winwing/cdu-co-pilot"
      }
    }
  ]
}
```
This profile mechanism is useful for another build that uses the same basic Fokker memory layout. It should not be mistaken for a universal aircraft adapter API: another aircraft may expose its CDU in a completely different way and require a different reader implementation.
---
13. What the bridge does not do
For clarity, the current F70/F100 integration does not:
use SimConnect to obtain CDU text;
read the CDU from HTML/JavaScript DOM elements;
capture or OCR the cockpit display;
scale a CDU bitmap to the WinWing display;
modify Just Flight package files;
inject code into the aircraft;
write to the aircraft WASM linear memory;
bypass aircraft licensing or DRM;
emulate CDU key presses.
Key input remains a separate concern handled by the user's MobiFlight configuration. OpenAvionicsBridge `1.0.0-rc2` is the display-data bridge.
---
14. Why this approach is build-specific
The decisive technical limitation is that the Fokker integration reads an internal data structure rather than a documented public API.
The high-level pipeline is stable:
```text
Aircraft-specific reader
        ↓
Normalized CDU frame
        ↓
Output transport
```
But the first step may change when the aircraft is updated. A new Just Flight build can change:
the runtime module filename;
the module hash;
the location of the linear-memory pointer;
the CDU buffer offsets;
the internal representation itself.
For that reason, an aircraft update should be treated as unsupported until its build has been validated and, if necessary, a new profile has been added.
---
15. Future architecture
The long-term goal is to make the middle and output layers aircraft-independent:
```mermaid
flowchart TB
    A1[F70/F100 reader] --> N[Normalized CDU frame]
    A2[Future aircraft reader] --> N
    A3[Future aircraft reader] --> N

    N --> O1[MobiFlight / WinWing]
    N --> O2[Generic JSON WebSocket]
    N --> O3[Plain text]
    N --> O4[DIY hardware adapter]
```
The existing `displayFrame` is already close to that boundary: it contains a plain 14-row representation plus a 336-cell representation carrying character and font-size information.
A future refactor can therefore move the F70/F100 memory reader behind an aircraft-adapter interface while keeping the renderer, GUI and output transports reusable.
---
Short version
In one sentence:
> OpenAvionicsBridge validates the loaded F70/F100 WASM runtime build, obtains the WASM linear-memory base from the MSFS process, reads the CDU's build-specific text-layer buffers using read-only Windows process memory access, reconstructs those layers into a 24 × 14 character grid with per-character font-size information, and forwards the resulting 336 cells to MobiFlight over a local WebSocket for rendering on the WinWing MCDU.