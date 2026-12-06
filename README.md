# Silkscreen Audiobook Mod

Adding wired MP3 audiobook playback to the **Silkscreen 1.0.0** ESP32-S3-WROOM-1 e-reader (`crosspoint-reader`) using an external **PCM5102A** I2S DAC connected to the **`J6` expansion header**.

> **Status:** Working on-hardware prototype on **Silkscreen 1.0.0** + **GY-PCM5102A** (`pio run -e silkscreen` builds cleanly; bench-tested with headphones).

---

## Architecture & Design Decisions

1. **Dedicated Player Screen (Foreground):** Opening an `.mp3` file from the File Browser launches `AudiobookPlayerActivity`. Exiting or sleeping stops I2S and frees the decoder.
2. **MP3 Only (`dr_mp3.h`):** Streams directly from `HalFile` (4-bit SDMMC) into ESP-IDF's `driver/i2s_std.h` without Arduino `SD.h`/`FS.h` conflicts.
3. **Folder Playlist:** Queues all `.mp3` files in the selected directory (naturally sorted) with auto-advance and Next/Prev track navigation. Put each multi-track audiobook in its own subfolder for isolated playlists and per-book resume state.
4. **Hardened Resume State & Auto-Sleep:** Saves global volume (`/.crosspoint/audio/volume.txt`) and per-folder track/frame position (`/.crosspoint/audio/<hash>.txt`) on pause, track change, exit, sleep, and every 30 s. Uses `.tmp` → `.bak` rotation, FNV-1a `crc` validation, and dirty-check gating (skips writes when paused/unchanged). Auto-sleep is suppressed while actively playing and re-enabled when paused.
5. **32-bit I2S + `< 32 kHz` Upsampling:** Uses 32-bit stereo Philips I2S slots (`64fs`) with `SCK` tied to `GND` (internal PLL). Sample rates below 32 kHz except 16 kHz (`8`, `11.025`, `12`, `22.05`, `24 kHz`) are integer-upsampled (`32`, `44.1`, `48 kHz`) so the PCM5102A PLL locks reliably without MCLK.
6. **Pause Idle-Off:** Automatically tears down the I2S peripheral and parks `BCK`/`DIN`/`LCK` LOW after **5 s** paused (and on track finish), re-initializing I2S seamlessly on resume.
7. **Software Volume:** Perceptual dB curve (`-45 dBFS` to `0 dBFS` across `5%–100%`), defaulting to `35%` (≈ `−30 dBFS`) to protect headphones against the PCM5102A's 2.1 Vrms full-scale output.
8. **Pinout & Strap Safety:** Aligned with [silkscreen-audio-attachment](https://github.com/iandchasse/silkscreen-audio-attachment): `BCK = IO46`, `DIN = IO45`, `LCK = IO3`. All three pins are parked LOW as floating outputs on `stop()` (never `gpio_reset_pin()`, which enables internal pull-ups on `IO45`/`IO46` boot straps).
9. **UI & Touch Lockout:** Shows an immediate `FAST_REFRESH` `Loading...` screen while scanning/opening MP3s, and honors the swipe-down quick menu's Touch toggle (`SETTINGS.touchReaderControls == TOUCH_READER_OFF`) to ignore accidental player taps.

---

## Hardware Wiring (`J6` → PCM5102A)

> [!WARNING]
> **Verify `J6` orientation with a multimeter before plugging anything in.** Rev 1.0 boards print the two rows of the `J6` silkscreen table swapped relative to Rev 1.01+ ([`silkscreen-pcb/docs/HARDWARE.md §11`](silkscreen-pcb/docs/HARDWARE.md)).

Looking into the top-edge `J6` socket with the **display facing you**:

```text
         (Away from display / outer row)
  ┌──────┬──────┬──────┬──────┬────────┬──────┐
  │  1   │  2   │  3   │  4   │   5    │  6   │
  │ GND  │ IO46 │ IO45 │ GND  │ LED_SW │  W-  │
  ├──────┼──────┼──────┼──────┼────────┼──────┤
  │  7   │  8   │  9   │  10  │   11   │  12  │
  │ 3V3  │ SDA  │ IO3  │ SCL  │   C-   │  P+  │
  └──────┴──────┴──────┴──────┴────────┴──────┘
           (Next to display / inner row)
```

| Silkscreen `J6` Pin | Signal | PCM5102A Pin | Notes |
|---|---|---|---|
| **Pin 7** | `3V3` | `VCC` / `VIN` | 3.3 V rail (`U3` 500 mA LDO on Silkscreen 1.0.0; unplug when not testing so idle DAC doesn't drain battery) |
| **Pin 1** or **Pin 4** | `GND` | `GND` | Ground |
| **Pin 1** or **Pin 4** | `GND` | `SCK` | Tie `SCK` to `GND` for internal PLL (no MCLK) |
| **Pin 2** | `IO46` | `BCK` | 33 Ω series resistor (`R65`); must stay LOW at reset |
| **Pin 9** | `IO3` | `LCK` | 33 Ω series resistor (`R69`); word select / LRCLK |
| **Pin 3** | `IO45` | `DIN` | 33 Ω series resistor (`R68`); must stay LOW at reset |

- On GY-PCM5102A breakouts, ensure `FLT`, `DEMP`, and `FMT` are tied to `GND` and `XSMT` is pulled to `3V3` (unmute) if not pre-bridged.
- **Power pin note (`3V3` vs `P+`):** GY-PCM5102A boards include dual `LG33` (`MIC5219-3.3`) LDOs on `VIN` (~2.1 mA idle draw with the red power LED). You can power `VIN` from `J6 Pin 7 (3V3)` or `J6 Pin 12 (P+)` (`VBAT`/`VBUS` via `U2`, avoiding extra load on `U3`). Unplug `VIN` when not using audio so the idle LDO/LED doesn't drain the battery.
- **Prototype caveat:** The PCM5102A is a 2.1 Vrms line-out DAC rated for `≥ 1 kΩ` loads. Low-volume (`~35%`) headphone testing works on the bench, while a future plug-and-play module should add a headphone amplifier (e.g., `TPA6138A2`) and optionally its own `P+`-fed LDO.

---

## Firmware Changes (`crosspoint-reader/`)

- `lib/FsHelpers/FsHelpers.h`, `lib/FsHelpers/FsHelpers.cpp`: Added `hasMp3Extension()` and `hasAudioExtension()`.
- `src/activities/home/FileBrowserActivity.cpp`: Included audio files in file browser listings.
- `lib/AudioPlayer/dr_mp3.h`: Vendored single-header `dr_mp3` decoder.
- `lib/AudioPlayer/AudioPlayer.h`, `lib/AudioPlayer/AudioPlayer.cpp`: FreeRTOS MP3 decode + 32-bit I2S output engine with `< 32 kHz` upsampling, dB volume scaling, and LOW pin parking on stop.
- `src/activities/audio/AudiobookPlayerActivity.h`, `src/activities/audio/AudiobookPlayerActivity.cpp`: Player UI (buttons + touch), folder playlist, and `/.crosspoint/audio/` persistence.
- `src/activities/ActivityManager.cpp`: Dispatches audio files to `AudiobookPlayerActivity`.
- `platformio.ini`: Excluded `activities/audio/` from `[env:silkscreen-test]`.

---

## Build & Flash

```sh
cd crosspoint-reader
./.venv/bin/pio run -e silkscreen
./.venv/bin/pio run -e silkscreen -t upload
./.venv/bin/pio device monitor -b 115200
```

*(If `upload` doesn't auto-detect the port, pass `--upload-port /dev/cu.usbmodemXXXX`. Ensure the reader is awake, not in deep sleep, when flashing.)*

---

## Controls

| Action | Physical Button | Touch |
|---|---|---|
| Play / Pause | `Confirm` | Tap `PLAY` / `PAUSE` |
| Seek −15 s / +30 s | `Left` / `Right` | Tap `-15s` / `+30s` |
| Prev / Next Track | Long-press `Left` / `Right` (or `PageBack` / `PageForward`) | Tap `\|<` / `>\|` |
| Volume −5% / +5% | `Down` / `Up` | Tap `Vol -` / `Vol +` |
| Exit to Folder | `Back` | Tap header `<` |

---

## Progress Log

- **2026-11-12:** Inspected `silkscreen-pcb` (`J6` schematic/docs) and `crosspoint-reader`; locked down design; implemented `AudioPlayer` (`dr_mp3` + `driver/i2s_std.h`) and `AudiobookPlayerActivity`; verified `pio run -e silkscreen` build.
- **2026-11-12:** Validated against `silkscreen-audio-attachment` and TI PCM5102A datasheet; updated to `BCK=IO46 / DIN=IO45 / LCK=IO3`, 32-bit I2S slots, `< 32 kHz` upsampling, LOW pin parking on stop, and `~−30 dBFS` default volume; verified `pio run -e silkscreen` build (`RAM: 34.4%`, `Flash: 83.9%`).
- **2026-11-13:** Bench-tested on Silkscreen 1.0.0 + GY-PCM5102A (`BAT+` → `VIN`, headphones). Clean audio across all tested volumes; measured DAC module current draw:
  - Sleep / awake idle (no audio): **2.1 mA**
  - Paused (I2S clocks active): **23 mA** → updated `AudioPlayer` to tear down I2S and park pins LOW after **5 s** paused (and on track finish), dropping paused idle draw to **2.1 mA** and re-initializing I2S on resume.
  - Playing at `55%` / `80%` / `100%`: **36.0 mA** / **36.2 mA** / **37.0 mA**.
- **2026-11-13 (UI & Persistence Polish):**
  - Fixed duplicate header title, header/track overlap, wrapped `"Play/Pause"` hint, and progress-percentage overlap with `PLAY`/`PAUSE`.
  - Fixed `onExit()` overwriting resume position with `frame=0` after `player.stop()`; added `.tmp` → `.bak` rotation, FNV-1a `crc` validation, and dirty-check gating.
  - Added immediate `FAST_REFRESH` `Loading...` screen on MP3 open and gated player taps on `SETTINGS.touchReaderControls != TOUCH_READER_OFF`.
  - Verified `pio run -e silkscreen` build (`RAM: 34.4%` — 112,588 B, `Flash: 83.9%` — 5,501,570 B).
