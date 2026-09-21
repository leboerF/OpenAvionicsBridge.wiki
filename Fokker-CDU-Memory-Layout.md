# Fokker CDU Memory Layout

> Version scope: **OpenAvionicsBridge 1.0.0-rc3**
>
> This page documents the currently implemented Just Flight F70/F100 CDU memory layout used by OpenAvionicsBridge. The offsets described here are specific to the currently analyzed 1.3-compatible profile and must not be assumed to remain valid after an aircraft update.

## Overview

The Just Flight F70/F100 implementation does not capture the CDU as an image.

Instead, OpenAvionicsBridge reads textual CDU data directly from the aircraft's WASM linear memory and reconstructs the visible display as a normalized:

```text
24 columns × 14 rows
```

This produces:

```text
336 display cells
```

Each cell contains:

```text
character
font size
```

The reconstructed display is then sent to the WinWing MCDU through MobiFlight.

The complete path is:

```text
F70/F100 WASM runtime
        ↓
WASM linear memory
        ↓
CDU text buffers
        ↓
decode 32-bit characters
        ↓
combine left/right fields
        ↓
combine large/small layers
        ↓
24 × 14 normalized frame
        ↓
MobiFlight / WinWing
```

---

## Linear-memory base

The offsets on this page are **not absolute process addresses**.

They are offsets relative to the base address of the aircraft's WASM linear memory.

Conceptually:

```text
absolute address =
    WASM linear-memory base
    +
    CDU buffer offset
```

The WASM linear-memory base is determined dynamically at runtime.

OpenAvionicsBridge first locates the appropriate aircraft runtime module through its exported WASM symbols and then resolves:

```text
*_WASM_linearmemory0
```

The value stored in that exported variable points to the current WASM linear-memory allocation.

Because both the native module base address and the WASM memory allocation can change between simulator runs, OpenAvionicsBridge never relies on a fixed process address.

---

# Current F70/F100 CDU buffers

The built-in rc3 profile is:

```text
justflight-f70-f100-1.3
```

## Captain CDU

```text
Title large : 0x1805F0
Title small : 0x1806B0

Label layer : 0x180770
Large layer : 0x181070
Small layer : 0x181970

Scratchpad  : 0x182270
```

## First Officer CDU

```text
Title large : 0x180650
Title small : 0x180710

Label layer : 0x180BF0
Large layer : 0x1814F0
Small layer : 0x181DF0

Scratchpad  : 0x1822D0
```

The Captain and First Officer CDU therefore use separate display-buffer regions while following the same logical layout.

---

# Character representation

The CDU text is decoded as 32-bit little-endian character values.

One character therefore occupies:

```text
4 bytes
```

A single 24-character CDU field occupies:

```text
24 × 4 = 96 bytes
```

or:

```text
0x60 bytes
```

OpenAvionicsBridge reads a code point using the equivalent of:

```text
uint32 little-endian
```

and converts it into the character used by the normalized display.

A NUL code point terminates the current string.

---

# The 0x480 layer blocks

The most important detail of the Fokker layout is the interpretation of the three large display layers:

```text
Label layer
Large-font layer
Small-font layer
```

Each layer occupies:

```text
0x480 bytes
```

Since one 24-character field is `0x60` bytes:

```text
0x480 / 0x60 = 12 fields
```

It would be tempting to interpret those as twelve consecutive screen rows.

That is not how the current layout works.

Instead, the twelve fields are arranged as:

```text
Fields 0–5   = six left-side fields
Fields 6–11  = six right-side fields
```

Conceptually:

```text
index 0   left row 1
index 1   left row 2
index 2   left row 3
index 3   left row 4
index 4   left row 5
index 5   left row 6

index 6   right row 1
index 7   right row 2
index 8   right row 3
index 9   right row 4
index 10  right row 5
index 11  right row 6
```

The renderer combines each pair into one 24-column display row.

For example:

```text
labels[0]  → left side of label row 1
labels[6]  → right side of label row 1

large[0]   → left side of data row 1
large[6]   → right side of data row 1

small[0]   → left side of data row 1
small[6]   → right side of data row 1
```

The same pattern continues for all six CDU line-select-key rows.

---

# Resulting 14-row CDU layout

OpenAvionicsBridge converts the source buffers into this normalized display:

```text
Row  0   Title

Row  1   Label row 1
Row  2   Data row 1

Row  3   Label row 2
Row  4   Data row 2

Row  5   Label row 3
Row  6   Data row 3

Row  7   Label row 4
Row  8   Data row 4

Row  9   Label row 5
Row 10   Data row 5

Row 11   Label row 6
Row 12   Data row 6

Row 13   Scratchpad
```

This directly corresponds to:

```text
14 × 24 = 336 cells
```

---

# Left and right alignment

Left-side fields are rendered starting from column 0.

Right-side fields are stripped of surrounding whitespace and right-aligned to the 24-column row.

Conceptually:

```text
LEFT FIELD               RIGHT FIELD
|                               |
v                               v

XXXXXXXXXXXXXXXX        XXXXXXXX
012345678901234567890123
```

This is necessary because the aircraft stores left and right content independently rather than storing one already-composed 24-character screen row.

---

# Large and small font layers

The Fokker CDU does not expose one single string together with font metadata.

Instead, font size is represented by separate memory layers.

The current renderer uses:

```text
Size 0 = large
Size 1 = small
```

For each CDU data row, OpenAvionicsBridge first overlays the large-text layer and then the small-text layer.

Conceptually:

```text
large layer
      +
small layer
      ↓
final data row
```

Only non-space characters replace existing cells.

This means characters from the small layer can coexist with large characters on the same visual row.

Example:

```text
     250
FL350     ----
```

can contain both font sizes even though it is represented as one normalized 24-character row.

---

# Title row

The source layout exposes two title buffers:

```text
TitleLarge
TitleSmall
```

During development testing of the F100, rendering the complete title row using the small WinWing font produced the closest match to the aircraft CDU.

Therefore rc3 deliberately renders both title buffers using:

```text
Size = small
```

This is an implementation decision based on observed F100 display behavior rather than simply mirroring the source-buffer name.

---

# Scratchpad

The scratchpad is a single:

```text
0x60-byte
```

24-character buffer.

It becomes:

```text
Row 13
```

of the normalized display.

The current implementation renders scratchpad text using the large font state.

---

# Special characters

Several Fokker-specific character values require mapping before being sent to the WinWing display.

The current rc3 mapping is:

```text
Source       Output

0x7E   ~  →  ☐
0x7D   }  →  →
0x7B   {  →  ↑
0x7C   |  →  ↓
0x2B26    →  °
0x25A1    →  ☐
```

Normal valid Unicode code points are passed through unchanged.

Invalid Unicode values or UTF-16 surrogate-range values are converted to spaces.

---

# Selectable-field square

The square:

```text
☐
```

is used by the Fokker CDU as a selectable/input-field marker.

Even if the symbol originates from a large source layer, OpenAvionicsBridge forces it to:

```text
small font
```

The reason is visual: the compact WinWing rendering more closely matches the square shown by the aircraft CDU.

The current renderer therefore contains a specific rule:

```text
if character == "☐"
    size = small
```

---

# Overlay algorithm

Each normalized row starts as:

```text
24 spaces
```

with every cell initially using the large font state.

Content is then overlaid according to its source layer.

Simplified:

```text
create empty 24-column row

overlay left large field
overlay right large field

overlay left small field
overlay right small field
```

For label rows:

```text
overlay left label field as small
overlay right label field as small
```

Spaces in a source layer do not erase characters already written by another layer.

This allows the separate aircraft layers to be merged into one display representation.

---

# Why the memory layout is validated

A matching WASM export signature alone does not prove that the CDU offsets are still correct.

An aircraft update could keep the same runtime architecture while moving the CDU buffers.

Before attaching, rc3 therefore verifies that every configured display region is readable and contains plausible 32-bit display characters.

For each Captain and First Officer CDU, the bridge checks:

```text
title-large
title-small
labels
large text
small text
scratchpad
```

Only when both CDU layouts pass validation is the profile accepted.

This is especially important for unknown module hashes.

---

# Known hash vs runtime-validated layout

A module hash already included in the profile produces:

```text
Verified build
```

A different module hash can still be accepted if:

```text
required WASM exports are present
        +
linear-memory pointer is valid
        +
Captain layout validates
        +
First Officer layout validates
```

Such a build is shown as:

```text
Runtime validated
```

This allows the bridge to work across systems where the generated native runtime binary differs without blindly trusting unknown memory offsets.

---

# Updating the layout for another build

If a future F70/F100 update changes the display layout, the preferred solution is to create another profile rather than weaken validation.

For example:

```text
justflight-f70-f100-1.3
justflight-f70-f100-1.4
```

Each profile can contain its own:

```text
known hashes
required exports
Captain offsets
First Officer offsets
```

The rest of OpenAvionicsBridge does not need to change as long as the aircraft continues to use the same acquisition mechanism.

---

# Relevant source files

Current implementation:

```text
renderer.go
profiles.go
adapter_wasm_windows.go
winproc_windows.go
engine_windows.go
```

Repository:

https://github.com/leboerF/OpenAvionicsBridge

The current built-in profile is defined in:

https://github.com/leboerF/OpenAvionicsBridge/blob/main/profiles.go

The CDU reconstruction algorithm is implemented in:

https://github.com/leboerF/OpenAvionicsBridge/blob/main/renderer.go