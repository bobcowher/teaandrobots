---
title: "Better Supports on the Sovol SV08: Slice It with PrusaSlicer"
date: 2026-12-12
tags: ["3d-printing", "sovol", "sv08", "prusaslicer", "orcaslicer", "klipper"]
draft: false
---

{{< ai-disclosure >}}

If parts with supports come off your SV08 looking chewed up while the same parts print fine on a Prusa, the printer may not be the problem. Mine wasn't. My Orca profile was tuned for speed, and Orca's tree supports left sloped faces and short bridges with little or no interface under them. Slicing in PrusaSlicer, with an SV08 printer preset built on top of the MK4S profile, fixed most of it. The supported faces now look like the Prusa's. There's still a little delamination on the walls, which I'm working on.

Here's the same part, in the same orientation and the same filament, sliced in Orca and then in PrusaSlicer:

<figure style="width: 80%; margin: 0 auto;"><img src="04-orca-flat-pose-vs-mk4s.jpg" alt="Orange SV08 print with ridged walls next to a clean black MK4S print"><figcaption>Before: SV08 sliced in Orca (orange), next to the same part from my Prusa MK4S (black).</figcaption></figure>

<figure style="width: 60%; margin: 0 auto;"><img src="07-prusaslicer-sv08.jpg" alt="Clean orange SV08 print sliced with PrusaSlicer"><figcaption>After: SV08 sliced in PrusaSlicer.</figcaption></figure>

I'm an enthusiast, not a professional, and I tested this on one printer, with one filament, on one part. With that out of the way –

## Why Orca Struggled

I spent a long time matching my Orca settings to my MK4S profile. The walls got much better, but the supported faces never did. Comparing the G-code from both slicers on the same part showed why:

- **Orca's organic supports barely put interface on sloped faces.** Bare branch tips touch the part and tear up the surface.
- **Orca skips short bridges.** The default **Max bridge length** of 10 mm leaves any shorter span unsupported. PrusaSlicer put 84% of the face with the holes on interface. The lowest layer of Orca's version had 1%.
- **Orca used 2.3× as much support** (39.6 m vs 17.3 m), much of it growing off the part.

My Orca profile was also built for speed: outer wall first, 20,000 mm/s² acceleration, and 21 mm³/s max flow, against the MK4S's inner-walls-first, 2,500 mm/s², and 7.5 mm³/s. That hurt the walls, but the supports were the bigger problem.

## Set Up PrusaSlicer for the SV08

You need PrusaSlicer (I used 2.9.8) with the **Original Prusa MK4S** installed from the Configuration Wizard. The SV08 preset inherits from it, so you get Prusa's print settings and supports, and only the machine-specific parts change. My SV08 runs the stock Sovol Klipper firmware with a Micro-Swiss FlowTech hotend.

### Option 1: Use my presets

Put these in the matching subfolder of PrusaSlicer's config folder (**Help → Show Configuration Folder**) and restart PrusaSlicer:

- [sv08-printer.ini](sv08-printer.ini) → `printer/`
- [sv08-elegoo-pla-plus.ini](sv08-elegoo-pla-plus.ini) → `filament/`
- [mk4s-structural-organic.ini](mk4s-structural-organic.ini) → `print/` (optional)

The filament preset is calibrated for my Elegoo PLA+ (235 °C first layer, 220 °C after, 65 °C bed, flow 0.98, pressure advance 0.024). Run your own flow and pressure advance calibrations and swap in your numbers.

The print preset is Prusa's **0.20mm STRUCTURAL @MK4S** with organic supports, 5 perimeters, 6 bottom layers, and 30% gyroid. The stock STRUCTURAL preset with organic supports works too, but set **Support material → First layer expansion** to 0 (Expert mode). Otherwise the support's first layer can spread under the edge of the part, and that part of the part starts a layer up, on top of the support.

### Option 2: Build it yourself

Create a printer preset from **Original Prusa MK4S 0.4 nozzle** and change:

1. **Bed shape:** 350 × 350, max print height 345.
2. **G-code flavor:** Klipper. Turn **off** binary G-code too, since Klipper can't read `.bgcode`.
3. **Machine limits:** *Use for time estimate* only, so PrusaSlicer doesn't send Marlin-only `M201`/`M203`/`M205`.
4. **Start G-code:** the SV08's start G-code from Orca, with the variable names changed for PrusaSlicer:

```gcode
G28
G90
G1 X0 F9000
G1 Y20
G1 Z0.600 F600
G1 Y0 F9000
START_PRINT
G90
G1 X0 F9000
G1 Y20
G1 Z0.600 F600
G1 Y0 F9000
M400
G91
M83
M140 S[first_layer_bed_temperature] ;set bed temp
M104 S[first_layer_temperature] ;set extruder temp
M190 S[first_layer_bed_temperature] ;wait for bed temp
M109 S[first_layer_temperature] ;wait for extruder temp
G1 E25 F300
G4 P1000
G1 E-0.200 Z5 F600
G1 X88.000 F9000
G1 Z-5.000 F600
G1 X87.000 E20.88 F1800
G1 X87.000 E13.92 F1800
G1 Y1 E0.16 F1800
G1 X-87.000 E13.92 F1800
G1 X-87.000 E20.88 F1800
G1 Y1 E0.24 F1800
G1 X87.000 E20.88 F1800
G1 X87.000 E13.92 F1800
G1 E-0.200 Z1 F600
M400
M106 P3 S216 ; exhaust fan 85%
SET_VELOCITY_LIMIT ACCEL_TO_DECEL=1250
G90
M83
G92 E0
```

5. **End G-code:** `END_PRINT`, then `M106 P3 S0` to turn off the exhaust fan.
6. **Before/after layer change G-code:** replace the MK4S versions, which use Prusa-only commands like `M74`. I use `TIMELAPSE_TAKE_FRAME` and `G92 E0.0` before each layer, and nothing after.
7. **Retraction:** 0.5 mm at 30 mm/s, 0.4 mm Z lift, wipe on (the SV08's values from Orca).
8. **Printer model:** `SV08`, so output files don't end up named `..._MK4S_1h26m.gcode`. Leave the MK4S keywords in **Printer notes**. The MK4S print and filament presets check them for compatibility.

For the filament, start from a Prusa PLA preset and set its **Start G-code** to `SET_PRESSURE_ADVANCE ADVANCE=0.024` (with your value). Prusa's presets set pressure advance with `M572`/`M900`, which Klipper doesn't understand.

### SV08 gotchas

- **`M106 P3` drives the exhaust fan.** My [intake fan mod](/posts/active-cooling-mod-sovol-sv08/) is wired to the same channel, so it runs both. I forgot this on my first try.
- **Plain `M106` drives both part-cooling blowers.** The stock Sovol `M106` macro handles that.
- **Arc moves need `[gcode_arcs]` in your Klipper config.** Mine had it enabled out of the box. If yours doesn't, turn off arc fitting in the print preset.
- **PrusaSlicer sets acceleration with `M204`, which doesn't change Klipper's decel limit.** Without the `SET_VELOCITY_LIMIT` line, you get whatever value the last print left.

## Send Prints from PrusaSlicer

Moonraker on the SV08 ships with OctoPrint compatibility turned on, so:

1. Click the cog next to the Printer dropdown → **Add physical printer**.
2. Set the host type to **OctoPrint** and the host to `SPI-XI.local` (the stock SV08 hostname) or the printer's IP. Leave the API key blank.
3. Select the *physical printer* in the dropdown. Until you do, the button says **Send to Connect** (Prusa's cloud) instead of **Send to printer**.

## Notes

- My PrusaSlicer part still has a little delamination on the walls. I think the part fan is too strong: 70% on the SV08's two big blowers is a lot more air than 70% on the MK4S's fan. I'm testing a 50% minimum now, and I'll update this post with the result.
- It's also quieter than my old Orca profile, thanks to the lower accelerations and PrusaSlicer's arc moves.
- If you'd rather stay in Orca, these helped: inner walls first, much lower accelerations, a 40° support threshold, and Max bridge length at 0. That fixed my walls, but not the supported faces.
- These presets inherit from Prusa's MK4S system profile, so a Prusa profile update can change them.
