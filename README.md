<div align="center">

# 🟢 Mortal TV-B-Gone

### One header. Every TV power code we could find. 💚

![Codes](https://img.shields.io/badge/power_codes-1630-00c853?style=for-the-badge&labelColor=0d1f16)
![Brands](https://img.shields.io/badge/brands-376%2B-00b8d4?style=for-the-badge&labelColor=0d1f16)
![Single file](https://img.shields.io/badge/single_header-.h-00c853?style=for-the-badge&labelColor=0d1f16)
![Platform](https://img.shields.io/badge/ESP32%20%7C%20Arduino%20%7C%20ESP--IDF-00b8d4?style=for-the-badge&labelColor=0d1f16)

**Built by Nabin · Created by [Muhammad Nabin](https://github.com/muhammadnabin) (The Tech Mortal)**

![Mark](https://img.shields.io/badge/Mark-1.0.0-00c853?style=for-the-badge&labelColor=0d1f16)

</div>

---

## 📺 What is this?

`mortal_tv_b_gone.h` is a single, portable C/C++ header containing
**1,630 unique TV power on/off infrared codes** merged and deduplicated
from every major public IR database we could extract. Drop it into any
ESP32 / ESP8266 / Arduino / ESP-IDF project, sweep the codes, and the TV
in front of you will turn on or off — TV-B-Gone style.

Only **power** codes are included (toggle, discrete on, discrete off).
No volume, channel or menu buttons.

> ⚠️ **Stop the sweep as soon as the TV reacts.** Many codes are power
> *toggles* — sending the same toggle twice turns the TV back on.
> Use a ~200–250 ms gap between codes and make the sweep cancellable.
> A full 1,630-code sweep takes roughly 6–10 minutes; sweep Parts 1–2
> first (the classic + modern sets hit most TVs), then Parts 4–5.

---

## 🗂️ Where the codes came from

Grabbed and merged on **22 December 2026**. Every entry keeps its
brand/model metadata where the source had it (`unknown` where it didn't).

| Part | Source | Grabbed from | Scanned | Kept (unique) |
|---|---|---|---|---|
| 1 | Mitch Altman / Limor Fried TV-B-Gone WORLDcodes, via Bruce firmware `WORLD_IR_CODES.h` | [BruceDevices/firmware](https://github.com/BruceDevices/firmware) | 333 structs — **NA (North America) 137 · EU (Europe) 134 · Universal 62** | **283** unique waveforms (271 compressed + 12 raw; 50 exact duplicates removed) |
| 2 | Flipper-IRDB community TV remotes | [Lucaslhm/Flipper-IRDB](https://github.com/Lucaslhm/Flipper-IRDB) `TVs/` | 406 files, 123 brands | **108** (75 parsed + 33 raw), 66 brands |
| 3 | probonopd/irdb | [probonopd/irdb](https://github.com/probonopd/irdb) `codes/*/TV` | 95 files, 123 power rows | **75** protocol/device/function entries |
| 4a | Logitech Harmony IR archive | [pickysysadmin/logitech-harmony-ir-archive](https://github.com/pickysysadmin/logitech-harmony-ir-archive) | **96,535 TV devices, 1,145 brands, 14,036 code sets, 26,442 power commands** | **729** new unique raw waveforms |
| 4b | LIRC remotes database | [lirc-remotes](https://sourceforge.net/p/lirc-remotes/) | 898 TV remote files, 909 power codes | **343** new unique raw waveforms |
| 4c | SmartIR device codes (Broadlink) | [smartHomeHub/SmartIR](https://github.com/smartHomeHub/SmartIR) `codes/media_player/` | 58 files, 109 on/off codes | **62** new unique raw waveforms |
| 4d | irplus codes | [irplus-remote/irplus-codes.github.io](https://github.com/irplus-remote/irplus-codes.github.io) | 5 TV power codes | **3** new unique raw waveforms |
| 5 | Flipper Zero universal TV library | [UberGuidoZ/Flipper](https://github.com/UberGuidoZ/Flipper) `Infrared/tv.ir` | 91 POWER entries | **27** new parsed codes |
| | **Total** | | | **1,630 entries · 376+ brands in Parts 4–5 alone** |

### 🔍 How deduplication works

New raw waveforms (Parts 4–5) were compared against everything already
in the file and each other using a normalized waveform signature
(carrier + first-frame mark/space timings, quantized to tolerate capture
jitter). Exact/near duplicates were dropped, so a toggle is not sent
twice from the new sections. Cross-format duplicates between the
compressed Part 1 waveforms, parsed protocol entries and raw captures
cannot all be identified exactly — another reason to stop on response.

### 🚧 Checked but not extractable (honest limits)

| Source | Why not included |
|---|---|
| Xiaomi Mi Remote database ([ysard/mi_remote_database](https://github.com/ysard/mi_remote_database), ~1,346 unique TV power patterns claimed) | Database dump is encrypted; no plain export available |
| IRext ([irext/database](https://github.com/irext/database)) | Codes are in a proprietary compressed binary format |
| Global Caché Control Tower / Remote Central | Login-gated, no bulk download |
| JP1 / hifi-remote device upgrades | Scattered forum attachments, no bulk database |

If you have a plain export of any of these, open an issue — they can be
merged in the same format.

---

## 🚀 Usage

```cpp
#include "mortal_tv_b_gone.h"
```

No project dependency, no library to install. On ESP32/ESP8266 the
`const` data lives in flash. For AVR, define `TVBG_PROGMEM` as
`PROGMEM` before including.

| Section | Array | How to send |
|---|---|---|
| Part 1 compressed | `kTvbgWorldCodes` (271) | Decode `bitcompression` indices into `times[]` (10 µs units) → raw buffer → `sendRaw(buf, len, code->timer_val)` |
| Part 1 raw | `kTvbgWorldRawCodes` (12) | Same, but `times[]` are already in µs |
| Part 2 parsed | `kTvbgModernParsed` (75) | Switch on `protocol` (NEC/NECext/Samsung32/RC5/RC6/SIRC/Kaseikyo/RCA/Pioneer/NEC42) → matching sender, e.g. IRremoteESP8266 |
| Part 2 raw | `kTvbgModernRaw` (33) | `sendRaw(data, len, khz)` |
| Part 3 | `kTvbgIrdb` (75) | `protocol/device/subdevice/function` — render with MakeHex/IRP definitions or map to your sender library |
| Part 4 raw | `kTvbgExtendedRaw` (1,137) | `sendRaw(data, len, khz)` — brand/model/name/source metadata included |
| Part 5 parsed | `kTvbgExtendedParsed` (27) | Same as Part 2 parsed |

Brand/model metadata for Part 1 is in `kTvbgWorldCodesMeta` /
`kTvbgWorldRawCodesMeta` (the NA/EU source lists carry no brand names,
so those are `unknown` with their list index).

### Example sweep (ESP32 + IRremoteESP8266 style)

```cpp
for (uint16_t i = 0; i < kTvbgExtendedRawCount; i++) {
  const TvbgExtRaw &e = kTvbgExtendedRaw[i];
  irsend.sendRaw(e.data, e.len, e.khz);
  delay(250);
  if (cancelled()) break;   // stop when the TV reacts!
}
```

---

## 📜 Licence & attribution

This is a merged database; each part keeps its original licence.
**Keep the attribution in the header file.**

| Part | Licence |
|---|---|
| 1 | Bruce firmware is **AGPL-3.0**; original TV-B-Gone codes by Mitch Altman / Limor Fried. AGPL obligations apply if you redistribute Part 1. |
| 2 | Flipper-IRDB — **CC0** |
| 3 | probonopd/irdb — see the [irdb licence terms](https://github.com/probonopd/irdb) |
| 4a | Logitech Harmony IR archive — **CC0** (data originally from Logitech's Harmony database) |
| 4b | LIRC remotes database — community-contributed configs, attribution to the LIRC project |
| 4c | SmartIR — **MIT** |
| 4d | irplus codes — community-contributed, attribution to the irplus project |
| 5 | Flipper Zero universal library assets — see Flipper firmware licence (**GPL-3.0**) |

The merge, deduplication and this packaging are by
**Muhammad Nabin (The Tech Mortal)**.

---

<div align="center">

🟢 *Don't just use technology. Understand it. Build it. Improve it.*
*Create something that didn't exist before.* 💚

**Mortal TV-B-Gone Mark 1.0.0 — Built by Nabin · Muhammad Nabin (The Tech Mortal)**

</div>
