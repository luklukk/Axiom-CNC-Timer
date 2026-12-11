# Axiom AR6 / RichAuto B18 — G-Code Cycle Time Estimator

A standalone, browser-based G-code cycle time estimator and 2D XY toolpath previewer calibrated specifically for the **Axiom AR6** CNC router running a **RichAuto B18** controller.

## Why This Exists
Autodesk Fusion's built-in machining time estimates ignore axis acceleration, Z-axis rapid speed limits, and RichAuto B18 tight-arc deceleration lag. This tool parses posted `.nc` / `.mmg` / `.tap` files using a forward-backward trapezoidal motion planner calibrated to our shop machine's real-world kinematics.

## Validated Accuracy
Tested across four distinct Fusion toolpaths (1/8" and 1/4" end mills, roughing, smoothed contours, and long straight passes), predictions land within **< 1%** of stopwatch cut times:

| Job | Geometry Type | Fusion Est. | Estimator | Actual | Error |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `1003.nc` | 1/8" bit, dense tight arcs | 14:56 | 19:25 | 19:21 | +0.3% |
| `1006.nc` | 1/4" roughing + contour | 18:28 | 24:15 | 24:25 | -0.7% |
| `1007.nc` | 1/4" smoothed wide curves | 22:59 | 26:00 | 26:05 | -0.3% |
| `1009.nc` | 1/8" long straight passes | 28:51 | 29:53 | 29:53 | -0.01% |

## Default Machine Profile (Axiom AR6 / RichAuto B18)
* **XY Max Rapid:** `5000 mm/min` | **Z Max Rapid / Feed:** `800 mm/min`
* **XY Acceleration:** `800 mm/s²` | **Z Acceleration:** `400 mm/s²`
* **Start Speed (XYZ):** `100 mm/min`
* **Tight-Arc DSP Lag:** `102 ms` per arc with radius `< 2.0 mm`
* **Spindle Spin-Up Dwell:** `6 s`

## How to Use
1. Open the live web app (or double-click `index.html` locally—runs 100% offline).
2. Drag and drop any Fusion G-code file (`.nc`, `.mmg`, `.tap`, `.gcode`) into the dropzone.
3. Review the predicted cut time, time breakdown, and 2D preview (amber arcs highlight `< 2.0 mm` tight-arc bottlenecks).
4. *(Optional)* Enter a real stopwatch time (`MM:SS`) in the **Stopwatch Calibrator** to tune tight-arc lag, or export/import profiles as JSON.
