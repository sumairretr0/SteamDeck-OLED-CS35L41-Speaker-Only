# Steam Deck OLED – Speaker-Only Linux Audio (CS35L41)

## Overview

This repository contains an **experimental Linux kernel ASoC machine driver**
that enables **internal speakers** on **Steam Deck OLED** systems where the
**NAU88L21 / NAU8821 audio codec is non-functional**, by **bypassing the codec
entirely** and driving the **CS35L41 speaker amplifiers directly**.

This intentionally **disables the headphone jack and microphone**, trading
those features for **working internal speakers**.

The approach mirrors **Windows behavior**, where speakers remain usable even
when the codec driver is disabled.

---

## Problem Statement

On some Steam Deck OLED units, the NAU88L21 (aka NAU8821) audio codec becomes
permanently unresponsive on the I²C bus.

### Symptoms

- Linux boot logs show:
nau8821 i2c-*: failed to read device id (-110)

markdown
Copy code
- `-110` = I²C timeout (no ACK from hardware)
- No sound card is registered in Linux
- Speakers and headphones do not work in SteamOS, Bazzite, or other Linux distros
- Reset attempts (battery storage mode, power drain, BIOS reset) do not recover it

### Linux Behavior

Linux uses an **ASoC machine driver** that has a **hard dependency** on the
NAU88L21 codec:

CPU (ACP / SOF)
└── Machine Driver
└── NAU88L21 codec ← required
└── CS35L41 amps → speakers

markdown
Copy code

If the codec probe fails, **the entire sound card fails to register**.
This is by design in the current Linux driver.

---

## Why Windows Still Has Sound

Windows audio drivers treat components differently:

- The **CS35L41 speaker amps** are driven by a **standalone driver**
- The NAU88L21 codec driver is **optional**
- If the codec fails, Windows still exposes a **speaker-only audio path**

Evidence:
- Speakers work in Windows using `cs35l41.inf`
- Headphones remain broken
- Installing `NAU88L21.inf` causes Windows to hang during boot
- Removing that driver restores boot, while speakers continue to work

This proves:
- Speaker hardware is functional
- The codec is **not electrically required** for speaker output
- Linux failure is **architectural, not hardware-mandatory**

---

## Root Cause (Linux)

The current Linux Steam Deck ASoC machine driver:

- Treats NAU88L21 as the **anchor codec**
- Refuses to register a sound card if the codec probe fails
- Does not provide a speaker-only fallback path

This makes Linux **stricter than Windows**, even though the hardware allows
speaker-only operation.

---

## Solution / Workaround (This Project)

This project implements a **speaker-only ASoC machine driver** that:

- Completely **removes the NAU88L21 dependency**
- Registers an ASoC card using:
  - AMD Van Gogh ACP / SOF (CPU DAI)
  - CS35L41 left/right speaker amps (codec DAIs)
- Exposes **playback-only internal speakers**
- Intentionally omits:
  - Headphone jack
  - Microphone
  - Jack detection logic

### Resulting Architecture

CPU (ACP / SOF)
└── Speaker-Only Machine Driver
└── CS35L41 amps → internal speakers

yaml
Copy code

This mirrors Windows’ effective behavior and restores usable audio.

---

## What This Does and Does Not Do

### ✅ What Works
- Internal speakers
- Normal PCM playback
- Volume control via standard Linux mixers

### ❌ What Is Disabled (By Design)
- Headphone jack
- Microphone
- Jack detection
- Any NAU88L21 functionality

This is a **deliberate trade-off**.

---

## Why This Is a Kernel-Level Fix

User-space workarounds **cannot solve this problem** because the failure occurs
before any sound card exists.

Things that do **not** work:
- PipeWire / PulseAudio configuration
- ALSA `.asoundrc`
- Pro Audio profiles
- Udev rules
- Firmware packages

The only viable fix is at the **ASoC machine driver level**.

---

## Status

| Component | Status |
|---------|-------|
| Internal speakers | ✅ Enabled |
| Headphone jack | ❌ Disabled |
| Microphone | ❌ Disabled |
| Kernel scope | ASoC machine driver |
| Tested OS | Bazzite (rpm-ostree) |
| Risk level | Medium (kernel code) |

---

## Safety & Rollback

This project is designed to be **failsafe on rpm-ostree systems**:

- Custom kernel is installed as a **new deployment**
- Previous deployment remains intact
- Boot-time rollback via **Volume-Down menu**
- Full rollback instructions included in `docs/ROLLBACK.md`

You should **pin a known-good deployment** before testing.

---

## Intended Audience

- Steam Deck OLED users with permanent NAU88L21 failure
- Linux audio / ASoC developers
- Bazzite / SteamOS maintainers
- Valve engineers investigating audio failures

---

## Not an Official Fix

This is:
- ❌ Not official Valve code
- ❌ Not upstream Linux (yet)
- ❌ Not a replacement for RMA or board repair

It **is**:
- A proof-of-concept
- A practical workaround
- Evidence that Linux can support speaker-only mode

---

## Future Ideas

- Optional SOF topology cleanup
- Automatic DMI-based enablement
- Conditional fallback when codec probe fails
- Upstream discussion on relaxing machine-driver dependencies

---

## Disclaimer

⚠️ This repository contains **experimental kernel code**.  
⚠️ Use at your own risk.  
⚠️ Always read rollback instructions before installing.
