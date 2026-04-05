# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Background

**dspforge** is a desktop application for designing and applying biquad filter coefficients to an ADAU1452 DSP running the companion [sigma-tcp](../sigma-tcp) firmware on an ESP32. It replaces SigmaStudio for day-to-day crossover and EQ work — the only time SigmaStudio is needed is to compile and flash a new fixed DSP program to the device.

The app communicates with the ESP32 over WiFi via two protocols:
- **SigmaTCP** (port 8086) — writes biquad coefficients directly to DSP parameter memory
- **REST HTTP** (port 8080) — volume, mute, and config upload

The DSP program loaded on the device is fixed (compiled once in SigmaStudio). dspforge knows the memory layout of that program and only ever updates filter coefficients in-place using safeload writes.

## Tech Stack

- **Tauri 2** — desktop shell
- **Svelte + TypeScript** — frontend
- **Rust** — backend (SigmaTCP client, biquad math, profile persistence)

```bash
# Install dependencies
npm install

# Development (hot reload)
npm run tauri dev

# Build release
npm run tauri build
```

## Architecture

```
Frontend (Svelte)
  ConnectionPanel   — IP address, connect/disconnect
  ChannelEditor     — per-channel filter chain (LW, RW, LT, RT)
    FilterStage     — type, frequency, Q, gain per biquad slot
  FrequencyPlot     — Bode plot, all channels overlaid (Canvas, client-side math)
  DelayControl      — per-channel sample delay for time alignment
  PresetManager     — save/load named presets (local JSON files)
       │
       │ Tauri commands (invoke)
       ▼
Rust backend
  sigma_tcp.rs      — TcpStream client, packet framing
  filters.rs        — biquad coefficient math (AudioEQ cookbook, 5.27 fixed-point)
  dsp_layout.rs     — hardcoded address map for the fixed DSP program
  profile.rs        — preset serialization/deserialization
  commands.rs       — Tauri command handlers
```

## DSP Program Layout

The fixed DSP program on the device provides 4 output channels, each with 8 biquad stages, a delay block, and a gain cell. The address map below was derived from the SigmaStudio Address Table export.

```
Channel         Base Address    Stages
────────────────────────────────────────
Left Woofer     TBD             8
Right Woofer    TBD             8
Left Tweeter    TBD             8
Right Tweeter   TBD             8
```

Each biquad stage occupies 5 consecutive 32-bit parameter words:
```
offset +0: b0
offset +1: b1
offset +2: b2
offset +3: a1  (negated — SigmaDSP convention)
offset +4: a2  (negated)
```

**TODO**: Fill in base addresses after the fixed DSP program is compiled in SigmaStudio and the Address Table is exported. Record the SigmaStudio project filename here for reference.

## SigmaTCP Packet Format

The firmware's `SigmaTcpServer` (port 8086) accepts raw TCP connections and parses this binary format:

```
byte[0]     command  (0x09 = WRITE, 0x1b = WRITE_E2PROM)
byte[1]     safeload (0x00 = direct, 0x01 = safeload)
bytes[2-7]  padding  (zeros; IP field in the Analog Devices spec, ignored by firmware)
bytes[8-11] data length in bytes (big-endian u32)
bytes[12-13] DSP address (big-endian u16)
bytes[14+]  data
```

Use safeload (`0x01`) for all biquad coefficient writes to avoid audio glitches. Use direct (`0x00`) for gain/delay writes.

After writing coefficients, send a `WRITE_E2PROM` (`0x1b`) packet (no data, length=0) to persist the current DSP state to flash on the device — this is what survives a power cycle.

## Coefficient Format

ADAU1452 parameter memory uses **5.27 fixed-point**: multiply a `f64` coefficient by `2^27 = 134_217_728.0`, round to `i32`, and store big-endian.

Standard biquad design (AudioEQ cookbook) produces coefficients in the range approximately ±2. The valid range for 5.27 is ±16, so headroom is not a concern for typical audio filter designs.

## REST API (volume / mute)

The firmware's `RESTServer` (port 8080) provides:

```
GET /volumeUp
GET /volumeDown
GET /mute
GET /unmute
GET /toggleMute
POST /uploadConfig    multipart, uploads config.json to LittleFS
```

Volume and mute use the control names defined in the device's `config.json`. dspforge uses these endpoints for the master volume and mute controls in the UI.

## Preset File Format

Presets are stored as JSON on the host machine (Tauri's app data directory). Each preset describes the complete filter state for all channels:

```json
{
  "name": "My Crossover",
  "channels": [
    {
      "id": "lw",
      "stages": [
        { "type": "LowPass", "freq": 2000.0, "q": 0.707, "gain_db": 0.0 },
        { "type": "Bypass" },
        ...
      ]
    },
    ...
  ]
}
```

## Development Notes

- Biquad math lives in both Rust (`filters.rs`, authoritative for writes) and TypeScript (`src/lib/filterMath.ts`, for the live frequency plot). Keep them in sync.
- The frequency plot computes H(z) at 512 log-spaced points on the unit circle entirely client-side — no Tauri invoke needed.
- The firmware only accepts one SigmaTCP connection at a time. If SigmaStudio is also running and connected, dspforge will be refused. Disconnect SigmaStudio first.
- "Apply" writes coefficients to the running DSP (takes effect immediately). "Save to device" additionally sends WRITE_E2PROM so the state persists across reboots.
