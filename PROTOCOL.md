# MINI KeyBoard / "Typewriter" HID Protocol Reference

Reverse-engineered from the vendor Windows app `MINI KeyBoard.exe` (namespace
`HIDTester`, original project *"C#上位机统一协议"* — "C# host-side unified protocol"),
which shipped with full PDB debug symbols. This documents everything needed to
read/write these macro pads over raw HID (including WebHID).

> Source of truth: `MINI KeyBoard.exe` decompiled with ILSpy. Key methods:
> `FormMain.Download_Click`, `Send_SwLayer`, `Send_WriteFlash_Cmd`,
> `KeyBoardVersion_Check`, `myHidLib.Connect_Device`, `myHidLib.WriteDevice`,
> and the `KeyParam` static buffer class.

---

## 1. Device identity

**Vendor ID is always `0x1189` (4489).** The app enumerates a *family* of PIDs
under that VID and — crucially — selects a **specific USB interface** by matching
a substring in the Windows device path (`mi_00` / `mi_01`). This is a composite
device: one interface is the actual keyboard, another is the vendor/config
interface. Config traffic must go to the **config interface**, not the keyboard.

| PID (hex) | PID (dec) | USB interface | `Sd_Protocol_Type` | `New_Mul_Mouse` | Notes |
|-----------|-----------|---------------|--------------------|-----------------|-------|
| `0x8890`  | 34960     | **mi_01**     | 0 (legacy per-key) | 0               | 6key+1knob class; what the v3.3 configurator implements |
| `0x8870`  | 34864     | mi_00         | 1 (`0xFE` packet)  | 0               | |
| `0x8871`  | 34865     | mi_00         | 1                  | 0               | |
| `0x8872`  | 34866     | mi_00         | 1                  | 0               | |
| `0x8873`  | 34867     | mi_00         | 1                  | 0               | |
| `0x8874`  | 34868     | mi_00         | 1                  | 0               | |
| `0x8840`  | 34880     | mi_00         | 1                  | **1**           | 6key + **2/3 knob** variant (Hardware ID `USB\VID_1189&PID_8840&MI_00`) |
| `0x8850`  | 34832     | mi_00         | 1                  | 0               | |

Enumeration order in `Connect_Device()` is: `0x8890` first (→ `mi_01`, protocol 0),
then the `mi_00` PIDs (→ protocol 1). `0x8840` additionally sets `New_Mul_Mouse = 1`,
which changes the slot numbering (see §5).

**WebHID note:** filter by `{ vendorId: 0x1189, productId: <pid> }`. Because it is a
composite HID device, `navigator.hid` may return multiple `HIDDevice` objects /
collections; pick the one exposing a **vendor-defined output report** (usage page
`0xFF00`+). The Windows keyboard collection (Generic Desktop / usage page `0x01`)
is often blocklisted for WebHID and is *not* the one you write config to.

---

## 2. Report framing

- **Report is a 64-byte HID output report** (payload after the Report ID byte).
- **Report ID is auto-detected** by `KeyBoardVersion_Check()`: it probes IDs in the
  order `{0x03, 0x00, 0x02}` (protocol-1 path tries `0x03` first) and keeps the
  first that a write accepts. `0x03` is the common working ID.
- Protocol 0 only populates payload bytes `[0..7]`.
- Protocol 1 populates payload bytes `[0..45]` (46 bytes) — see `WriteDevice`,
  which copies `Data[0..7]` always and `Data[8..45]` when `Sd_Protocol_Type == 1`.
- After every config write, the host sends a **commit** packet to flash it (§4).

All multi-byte values are little-endian.

---

## 3. Key/action types (the low nibble of the "type" byte)

| Nibble | Meaning        | App page      |
|--------|----------------|---------------|
| `0x0`  | null / cleared | (clear)       |
| `0x1`  | keyboard (modifier + HID keycode) | "KEY" / "Ctrl Shift Alt" |
| `0x2`  | multimedia / HID consumer control | "Multimedia" |
| `0x3`  | mouse          | "Mouse"       |
| `0x8`  | LED            | "LED"         |

Keyboard entries are `(modifier, keycode)` **pairs**; a slot can hold multiple
pairs (a keystroke sequence). Modifier bit flags: `Ctrl=0x01, Shift=0x02, Alt=0x04,
Win/GUI=0x08` (right-hand variants use the high nibble, per USB HID).

---

## 4. Command packets (fixed headers)

These use only bytes `[0]` and `[1]` of the payload:

| Purpose                    | `[0]`  | `[1]`             |
|----------------------------|--------|-------------------|
| Version probe              | `0x00` | `0x00`            |
| **Switch active layer**    | `0xA1` | layer `1..3` (0→1)|
| **Commit config to flash** | `0xAA` | `0xAA`            |
| Commit LED config          | `0xAA` | `0xA1`            |

`Send_SwLayer()` sends `[0xA1, layer]`. After writing a key's data you must send the
commit packet `[0xAA, 0xAA]` (`Send_WriteFlash_Cmd`) for it to persist.

---

## 5. Slot numbering (`KeySet_KeyNum`)

Every programmable input (key, or one direction of a knob) is a **slot number**.
A rotary encoder is **three slots**: CCW turn / press / CW turn.

### Standard mode (`New_Mul_Mouse == 0`, e.g. PID `0x8890`)
```
KEY1..KEY12 = slots 1..12
Knob 1      = 13 (CCW) / 14 (press) / 15 (CW)
Knob 2      = 16 (CCW) / 17 (press) / 18 (CW)
Knob 3      = 19 (CCW) / 20 (press) / 21 (CW)
```

### Multi-mouse mode (`New_Mul_Mouse == 1`, e.g. PID `0x8840`)
Key slots extend to 15, so the knobs shift up by 3:
```
KEY1..KEY15 = slots 1..15
Knob 1      = 16 (CCW) / 17 (press) / 18 (CW)
Knob 2      = 19 (CCW) / 20 (press) / 21 (CW)
Knob 3      = 22 (CCW) / 23 (press) / 24 (CW)
```

> **This repo's `0x8840` device = 6 keys + 2 knobs:**
> keys `1..6`, Knob 1 = `16/17/18`, Knob 2 = `19/20/21`.

---

## 6. Layers

- Three layers, `KEY_Cur_Layer ∈ {1,2,3}`. On the `0x8840` device the **active
  layer is chosen by a physical 3-position switch**; the app/config still stores
  all three layers on-device.
- The app edits/downloads **one layer at a time**: set `KEY_Cur_Layer`, program the
  slots, commit. Repeat for each layer.
- Protocol 0 encodes the layer in the **high nibble** of the type byte
  (`byte1 = (layer<<4) | typeNibble`) when Report ID ≠ 0, and emits a `[0xA1,layer]`
  layer-select first. Protocol 1 puts the layer in its own byte (`[2]`).

---

## 7. Protocol 0 — legacy per-key (PID `0x8890`, interface `mi_01`)

Payload bytes `[0..7]` only. Sequence to program one keyboard slot:

1. *(if Report ID ≠ 0)* `Send_SwLayer()` → `[0xA1, layer]`
2. For each `(mod,code)` pair `b = 0..charCount`:
   ```
   [0] = slot
   [1] = (layer<<4) | 0x01            ; keyboard type, layer in high nibble
   [2] = charCount                    ; number of pairs
   [3] = b                            ; pair index
   [4] = modifier                     ; (b==0 sends modifier, code=0)
   [5] = keycode
   ```
3. Commit `[0xAA, 0xAA]`.

**Media (consumer):** `[0]=slot, [1]=(layer<<4)|0x02, [2]=consumerCode, [3]=0`, then commit.
**Null/clear:** `[0]=slot, [1]=(layer<<4)|0x00, ...`, then commit.

> This is exactly what `keypad-configurator-v3.3.html` implements
> (`buildSlotPackets()`), confirmed against `test_layers.pcap`.

---

## 8. Protocol 1 — unified `0xFE` single packet (PIDs on `mi_00`, incl. `0x8840`)

One 46-byte packet fully describes a slot (from `Download_Click`, `Sd_Protocol_Type==1`):

```
[0]  = 0xFE                          ; protocol-1 config marker
[1]  = slot                          ; 1..24 (see §5)
[2]  = layer                         ; 1..3   (KEY_Cur_Layer)
[3]  = type nibble                   ; 1=kbd, 2=media, 3=mouse, 8=led
[4]  = interKeyDelay low byte        ; from the "Delay" spinner (0 if none)
[5]  = interKeyDelay high byte
[6]  = 0
[7]  = 0
[8]  = 0
[9]  = charCount                     ; number of (A,B) pairs that follow
[10] = pair1 A                       ; kbd: modifier   | media: consumerCode
[11] = pair1 B                       ; kbd: keycode    | media: 0
[12] = pair2 A
[13] = pair2 B
 ...                                 ; up to 18 pairs
[44] = pair18 A
[45] = pair18 B
```

Then send the commit packet `[0xAA, 0xAA]` to flash it.

- **Keyboard shortcut** (single combo): `type=1, charCount=1, [10]=modifier, [11]=keycode`.
- **Media**: `type=2, charCount=1, [10]=consumerCode, [11]=0`.
- **Multi-key macro**: `charCount=N`, N pairs in `[10..]` (device replays the sequence).

### Media consumer codes (Report ID = 3 / standard HID Consumer page)
| Function     | Code (hex) |
|--------------|------------|
| Play/Pause   | `0xCD`     |
| Prev track   | `0xB6`     |
| Next track   | `0xB5`     |
| Mute         | `0xE2`     |
| Volume Up    | `0xE9`     |
| Volume Down  | `0xEA`     |

(The app has alternate bit-flag encodings for Report ID 0 and 2; Report ID 3 uses the
standard single-byte consumer usage codes above.)

---

## 9. WriteDevice details (HidLibrary path, `WriteMode == 1`)

```csharp
HidReport r = device.CreateReport();
r.ReportId = <auto-detected id>;
r.Data[0..7]  = payload[0..7];            // always
if (Sd_Protocol_Type == 1)
    r.Data[8..45] = payload[8..45];       // protocol-1 extended payload
device.WriteReport(r, 500 /*ms timeout*/);
```

WebHID equivalent: `await device.sendReport(reportId, payload /* Uint8Array(64) */)`.

---

## 10. Practical recipe to program the `0x8840` (6-key / 2-knob / 3-layer) device

For each layer L in `{1,2,3}`:
1. `sendReport(rid, [0xA1, L, 0x00, …])`  — select layer.
2. For each assigned slot (keys `1..6`, knob1 `16/17/18`, knob2 `19/20/21`):
   build the §8 `0xFE` packet for `(slot, L, assignment)` and `sendReport(rid, packet)`.
3. `sendReport(rid, [0xAA, 0xAA, 0x00, …])` — commit/flash the layer.

Report ID `rid` is whatever `KeyBoardVersion_Check` settled on (try `0x03` first,
fall back to `0x00`, `0x02`). Use "Scan HID Descriptor" to confirm the output
report ID and the vendor collection before sending.
