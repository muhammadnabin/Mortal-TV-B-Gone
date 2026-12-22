<div align="center">

# 🟢 Mortal TV-B-Gone

### One header. Every TV power code we could find. 💚

![Mark](https://img.shields.io/badge/Mark-1.0.0-00c853?style=for-the-badge&labelColor=0d1f16)
![Codes](https://img.shields.io/badge/power_codes-1630-00c853?style=for-the-badge&labelColor=0d1f16)
![Brands](https://img.shields.io/badge/brands-376%2B-00b8d4?style=for-the-badge&labelColor=0d1f16)
![Single file](https://img.shields.io/badge/single_header-.h-00c853?style=for-the-badge&labelColor=0d1f16)
![Platform](https://img.shields.io/badge/ESP32%20%7C%20Arduino%20%7C%20ESP--IDF-00b8d4?style=for-the-badge&labelColor=0d1f16)

**Built by Nabin · Created by [Muhammad Nabin](https://github.com/muhammadnabin) (The Tech Mortal)**

✅ **Fully verified — compile pass · 1,630 entries verified · Mark 1.0.0**

[⬇️ Download Mark 1.0.0](https://github.com/muhammadnabin/Mortal-TV-B-Gone/releases) ·
[📄 mortal_tv_b_gone.h](https://github.com/muhammadnabin/Mortal-TV-B-Gone/blob/main/mortal_tv_b_gone.h) ·
[🐛 Issues](https://github.com/muhammadnabin/Mortal-TV-B-Gone/issues)

</div>

---

## 📑 Contents

- [What is this?](#-what-is-this)
- [How does it work?](#-how-does-it-work)
- [Where can you use it?](#-where-can-you-use-it)
- [Download](#-download--mark-100)
- [Usage](#-usage)
- [Where the codes came from](#-where-the-codes-came-from)
- [Licence & attribution](#-licence--attribution)
- [Limits](#-checked-but-not-extractable-honest-limits)

---

## 📺 What is this?

**TV-B-Gone** is a classic idea: a tiny device that can turn almost
**any TV on or off**, without knowing its brand. Instead of one remote
for one TV, it carries the **power codes of hundreds of TV brands**
inside it.

`mortal_tv_b_gone.h` is that idea as a single, portable C/C++ header:
**1,630 unique TV power on/off infrared codes**, merged and
deduplicated from every major public IR database we could extract.
Drop it into your project, sweep the codes, and the TV in front of you
will turn on or off.

Only **power** codes are included (toggle, discrete on, discrete off).
No volume, channel or menu buttons.

---

## 🔄 How does it work?

Simple — no pairing, no setup, no brand selection:

1. **Point** your IR LED at the TV, like a normal remote.
2. **Sweep:** your device sends the power codes **one after another** —
   Samsung's code, then Sony's, then LG's, and so on through the list.
3. **The TV ignores** every code that is not its own… until its own
   power code arrives. Then it reacts: **on → off, or off → on.**
4. **Stop immediately** when the TV reacts (see below).

That is the whole trick: the right code is somewhere in the list, so
you send them all until one hits. A full 1,630-code sweep takes
roughly **6–10 minutes** at a ~200–250 ms gap between codes — sweep
Parts 1–2 first (the classic + modern sets hit most TVs), then
Parts 4–5.

> ⚠️ **Stop-on-response — why it matters:** many codes are power
> *toggles* (the same code turns the TV both on and off). If the sweep
> keeps going and sends that toggle again, the TV turns **back on**.
> So watch the TV, keep the sweep cancellable (a button press to stop),
> and stop the moment it reacts.

---

## 🛠️ Where can you use it?

Anywhere you can blink an infrared LED:

| Platform | Notes |
|---|---|
| **ESP32 / ESP32-S3 / ESP32-C5 / ESP8266** | `const` data lives in flash; works with IRremoteESP8266-style senders |
| **Arduino** (Uno, Nano, …) | Define `TVBG_PROGMEM` as `PROGMEM` before including, so the data stays in flash |
| **ESP-IDF / PlatformIO** | Plain C/C++ header, no project dependency |
| **Flipper Zero-style IR blasters** | Use the parsed/raw entries as a universal TV power library |
| **Your own IR blaster / remote project** | One `#include`, no library to install |

You need: a microcontroller, an IR LED (with a transistor driver for
good range), and a way to stop the sweep — a button, a touch screen,
anything.

---

## ⬇️ Download — Mark 1.0.0

- **Release:** [Mortal TV-B-Gone — Mark 1.0.0](https://github.com/muhammadnabin/Mortal-TV-B-Gone/releases)
  — download `mortal_tv_b_gone.h` from the release assets, anytime.
- **Or grab the file directly:**
  [`mortal_tv_b_gone.h`](https://github.com/muhammadnabin/Mortal-TV-B-Gone/blob/main/mortal_tv_b_gone.h)

One file. No installer, no dependencies.

---

## 🚀 Usage

```cpp
#include "mortal_tv_b_gone.h"
```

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

---

## 🚧 Checked but not extractable (honest limits)

| Source | Why not included |
|---|---|
| Xiaomi Mi Remote database ([ysard/mi_remote_database](https://github.com/ysard/mi_remote_database), ~1,346 unique TV power patterns claimed) | Database dump is encrypted; no plain export available |
| IRext ([irext/database](https://github.com/irext/database)) | Codes are in a proprietary compressed binary format |
| Global Caché Control Tower / Remote Central | Login-gated, no bulk download |
| JP1 / hifi-remote device upgrades | Scattered forum attachments, no bulk database |

If you have a plain export of any of these, open an issue — they can be
merged in the same format.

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
