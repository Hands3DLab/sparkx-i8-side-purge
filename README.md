# SPARKX i8 Side Flush

[简体中文](README.zh-CN.md) · [Hands3DLab Software](https://hands3dlab.com/soft)

**[v0.2 for Creality Print 7.3.3.6461](https://github.com/Hands3DLab/sparkx-i8-side-purge/releases/download/v0.2-for-CrealityPrint-7.3.3.6461/Hands3DLab-Sparki8-0.4-v0.2-for-CrealityPrint-7.3.3.6461.zip)** · Download ZIP

Choose `with-tower` or `no-tower` to match your prime tower setting. The `0.4` in filenames is the nozzle diameter.

## 1. Why use a side flush?

Some of the previous color can remain in the SPARKX i8 hotend after a filament change, especially during dark-to-light transitions. This template flushes, cools, and wipes at the side before returning to the tower or model, helping keep mixed filament and attached waste off the print.

v0.2 targets **Creality Print 7.3.3.6461**. It follows the updated official four-stage feed of **37 mm (5 + 5 + 24 + 3)**, caps feed rates at the selected filament's maximum volumetric speed, and cools PLA for **5 seconds**. Pressure relief, three wipes, and the slower final departure remain. The updated slicer handles return travel, Z recovery, and restoring the retract length, avoiding duplicate recovery moves. The 37 mm setting is filament feed length.

> [!WARNING]
> **Time cost.** Each side flush includes 5 seconds of cooling, plus travel, extrusion, and any tower flushing. Frequent changes add up. If print time matters more to you, skip these settings. Check your own sliced estimate and print time.

<img src="docs/images/result-effect.jpg" alt="Earlier default and side-flush test prints with their waste below" width="768">

**Figure 1. Earlier test prints.** The default change on the left leaves pink residue in the yellow grid; the side-flush print on the right is more continuous. These are v0.1 test results. v0.2 has passed slicing checks; physical print validation is pending.

<img src="docs/images/flush.jpg" alt="A sample of waste removed at the side wiper" width="768">

**Figure 2. Side-flush waste example.** This photo illustrates waste removal, not the waste quantity produced by v0.2. Side feed length and tower flush volume are separate settings.

## 2. Install and verify

For **SPARKX i8, a 0.4 mm nozzle, PLA, and Creality Print 7.3.3.6461**. Check the official code before using other versions. [Older download for 7.3.2](https://github.com/Hands3DLab/sparkx-i8-side-purge/releases/tag/v0.1-for-CrealityPrint-7.3.2)

### Option A · Manual replacement (recommended)

**I strongly recommend copying the current official printer preset and replacing only Change filament G-code.** This preserves updated motion, temperature, start/end code, and retract compensation, and makes future official updates easier to follow.

1. In **Prepare**, select the official **SPARKX i8 0.4 nozzle** preset. Click the pencil, open **Machine G-code → Change filament G-code**, and back up the field.
2. Copy the matching file in full: [With tower](gcode/Hands3DLab-Sparki8-0.4-with-tower.txt) · [No tower](gcode/Hands3DLab-Sparki8-0.4-no-tower.txt). Replace the field and **Save as** a user preset.

<img src="docs/images/machine-gcode.png" alt="Change filament G-code field and Time flush interval setting" width="768">

**Figure 3. Where to paste.** Use the upper highlighted field. Set **Time flush interval to 0 seconds** to disable periodic machine-side flushing. The screenshot is from an earlier version and shows the settings location.

**Recommended settings.** Match the tower toggle to the template and use your calibrated filament temperatures and flow. The new Generic PLA defaults are **220°C and 12 mm³/s**; Hyper PLA uses **18 mm³/s**. With a tower, keep the new filament defaults initially: **18 mm³ pre-flush, 25 mm³ minimum tower flush, 20-minute idle threshold, and 72 mm³ maximum idle flush**. Replace the old 0/12 settings. Idle-based filament flushing is evaluated during changes and is separate from the machine's periodic side-flush switch.

### Option B · One-click import

Open the matching `*-test.3mf`, or use **File → Import → Import Configs** to import `*-printer.json`, `*-process.json`, and `*-filament.json` from the same folder. Select the presets marked **v0.2**, then check the slots and prime tower setting.

<img src="docs/images/import-configs-menu.png" alt="File → Import → Import Configs menu" width="768">

**Figure 4. Import presets.** Filenames retain `Hands3DLab-Sparki8-0.4`; their suffix identifies the printer, process, filament, or test project.

**Reslice after either installation.** Each supplied test should produce **5 standalone** `; I8_SIDE_PURGE_BEGIN` blocks. Each feeds `G1 E5`, `G1 E5`, `G1 E24`, and `G1 E3`, with `G4 P5000` for PLA cooling. Start small and check waste pickup and extrusion on the first line after returning. [Illustrated steps and adjustments](docs/guide.en.md)

## 3. Risks and precautions

- **Unify assignments before slicing when regions use the same physical filament.** The template checks logical filament IDs. Mapping several IDs to one physical slot only when sending does not remove side-flush moves already generated.
- **Clear the wiper and waste area.** Moves reach `X266` and `X277`. Supervise the first test and stop for collisions, unusual noise, or failed changes. Recheck after firmware, filament, or slicer changes.
- This adaptation has passed slicing checks; v0.2 physical print validation is pending. To restore factory behavior, select the official printer, process, and filament presets and reslice. [Full precautions](docs/safety.en.md)

## MIT License

Copyright © 2026 Hands3DLab. Original contributions use the [MIT License](https://opensource.org/license/mit). Bundled upstream code retains its original license. [Creality Print 7.3.3 source](https://github.com/CrealityOfficial/CrealityPrint/tree/v7.3.3) · [Official release notes](https://github.com/CrealityOfficial/CrealityPrint/releases/tag/v7.3.3)
