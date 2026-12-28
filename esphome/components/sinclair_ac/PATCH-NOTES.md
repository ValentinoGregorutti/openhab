# sinclair_ac: patched local copy

- Origin: https://github.com/piotrva/esphome_gree_ac
- Commit: `48cc9d49e9ce2faf00a3d7b6ebba8075fb84c4ca` (2026-01-26, merge of pull request #21), written for ESPHome 2026.1.1
- License: GPL-3.0 (see `LICENSE` in this folder). This modified copy remains GPL-3.0.
- Built with ESPHome 2026.11.0.

## Patch 1, 2026-11-18: ESPHome 2026.11 compatibility

File: `esppac.cpp`.

ESPHome deprecated `ClimateTraits::set_supported_custom_fan_modes()` in 2026.5.0 and removed it in 2026.11.0. The call was removed from `SinclairAC::traits()` and is now made on the climate entity in `SinclairAC::setup()`.

## Patch 2, 2026-11-22: commands ignored by the unit

Files: `esppac_cnt.h`, `esppac_cnt.cpp`.

Added `TIME_TURNAROUND_MS = 15`: `send_packet()` does not send if fewer than 15 ms have passed since the last valid report. Before this, only about one command in five was accepted.

## Patch 3, 2026-11-30: fan, Quiet, Turbo, Power

Files: `climate.py`, `esppac.h`, `esppac.cpp`, `esppac_cnt.h`, `esppac_cnt.cpp`.

- Fan modes are `0 - Auto` and `1` to `5`; the Quiet and Turbo fan modes were removed.
- New `quiet_select` (`off`, `auto`, `quiet`).
- New `turbo_switch` and `power_switch` (on restores the last mode reported by the unit).
- Quiet and Turbo exclude each other and keep the fan speed; choosing a speed turns both off.
- 
