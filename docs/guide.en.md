# Illustrated setup guide

<img src="images/result-effect.jpg" alt="Earlier side-flush comparison prints" width="768">

[简体中文](guide.zh-CN.md) · [Full installation](../README.md) · [Precautions](safety.en.md)

For **v0.2 for Creality Print 7.3.3.6461**. Screenshots show earlier interface locations; current preset names include **v0.2**. Each side flush includes 5 seconds of cooling, plus extrusion and travel. Skip these settings if print time is your priority.

## 1. Install

Follow README Option A first: copy the **7.3.3.6461 official SPARKX i8 0.4 nozzle** preset and replace only **Machine G-code → Change filament G-code**.

<img src="images/machine-gcode.png" alt="Where to paste the filament-change template" width="768">

Use [with-tower TXT](../gcode/Hands3DLab-Sparki8-0.4-with-tower.txt) or [no-tower TXT](../gcode/Hands3DLab-Sparki8-0.4-no-tower.txt). Set **Time flush interval = 0 seconds** and match **Prime tower** to the template. This disables periodic machine-side flushing; filament idle-flush settings still participate in changes.

For Option B, open the matching `*-test.3mf`, or import the printer, process, and filament JSON files from the same folder.

<img src="images/import-configs-menu.png" alt="Import Configs menu" width="768">

| Filename suffix | Purpose |
| --- | --- |
| `-printer.json` | Matching with/no-tower printer marked v0.2 |
| `-process.json` | Matching process; check Prime tower |
| `-filament.json` | Updated Generic PLA, 220°C and 12 mm³/s |
| `-test.3mf` | Small project to reslice |

Use your calibrated filament temperatures and flow limits. With a tower, start with the new **18 mm³ pre-flush, 25 mm³ minimum tower flush, 20-minute idle threshold, and 72 mm³ maximum idle flush**. Replace the old 0/12 settings. A custom 215°C profile should only be used for its corresponding filament, rather than as a general PLA temperature.

## 2. Check the slice

Reslice and export G-code. Count standalone `; I8_SIDE_PURGE_BEGIN` lines, excluding template copies in the settings footer. Each supplied project should have five blocks. Each feeds 5 + 5 + 24 + 3 mm, totaling 37 mm, with `G4 P5000` for PLA cooling.

After `I8_SIDE_PURGE_END`, the slicer generates return travel and retract recovery. With a tower, it moves in XY, lowers Z, then restores the retract length. Without a tower, it retains the updated official restart compensation. Do not add another manual recovery move. Actual feed rates must stay within the selected filament's maximum volumetric speed.

## 3. Adjust or restore

Find `EDIT SIDE_PURGE_MM` and change `37` in `G1 E{37 - 13}` to the desired total feed length. Keep it above 13 mm; the other stages feed 5 + 5 + 3 mm. Side feed length and tower flush volume in mm³ are separate settings.

Observe several changes. Check waste pickup and extrusion on the first line after returning. v0.2 physical print validation is pending. To restore factory behavior, select the official presets and reslice.

[Official 7.3.3 release notes](https://github.com/CrealityOfficial/CrealityPrint/releases/tag/v7.3.3) · [Official change-filament code matching the local installation](../gcode/upstream/Hands3DLab-Sparki8-0.4-CrealityPrint-7.3.3.6461-default.txt)
