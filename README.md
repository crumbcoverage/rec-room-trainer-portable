# Rec Room — Standalone Windows 10/11 (x64) Suite (v2.6.4)

![Rec Room](./assets/hero.svg)

### [**⬇ Open Rec Room (v2.6.4) Release Notes & Setup Guide (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Download Package:** Use the **Website link (`↗`)** in the top-right `About` panel of this repository.

---

## Configuration Schema (`./config/rec_room_trainer_portabl.json`)

```json
{
  "package": "rec-room-trainer-portable",
  "target": "Rec Room",
  "version": "v2.6.4",
  "arch": "x86_64",
  "salt": "b08348"
}
```

## Repository Layout

```text
rec-room-trainer-portable/
├── assets/hero.svg
├── assets/interface_preview.svg
├── config/rec_room_trainer_portabl.json
├── src/core_b083.cpp
├── docs/RELEASE.md
├── LICENSE
└── README.md
```

---

## Plugin & Loader Architecture (`Rec Room` v2.6.4)

- **Automated Directory Linker** — resolves target installation paths and mounts `./config/rec_room_trainer_portabl.json` without modifying base files.
- **Vanilla-Safe Profile Manager** — isolates user presets, shader caches, and frame-pacing parameters in a portable directory.
- **64-Bit Windows Runtime** — native `x86_64` execution for Windows 10 and Windows 11 (`22H2 / 23H2 / 24H2`).

---

## Desktop Overview & Module Preview (`v2.6.4`)

![Rec Room Interface](./assets/interface_preview.svg)

---

## Reference Tags & Search Index

`rec room` · `rec room v2.2.3` · `rec room windows 11` · `rec room x64` · `rec room download` · `rec room github` · `rec room 2026` · `rec room portable` · `rec room setup` · `rec room config`
