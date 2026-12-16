# Mach3 Screw Mapping

Tools for measuring lead screw error and mapping it out in Mach3.

## Setup used

- Mach3 on Windows 7, set to metric (G21)
- Warp9 SmoothStepper
- 1 micron glass scale feeding a Mach3 jog wheel input, read as OEMDRO29
- Macros in VBScript (.m1s)

## Order of work

1. **Scan 1, screw mapping OFF.** Home, zero the X DRO and the OEM DRO, then measure while moving in the positive direction.
2. **Convert.** Turn the scan 1 readings into the Mach3 screw map (.dat) file.
3. **Load** the .dat file in Mach3 and turn mapping on.
4. **Scan 2, screw mapping ON.** Repeat the measurement and compare it with scan 1.

## Table columns

| Column | Meaning |
|---|---|
| DRO | Commanded position |
| Measured | Position from the scale (OEM DRO) |
| DRO - OEM DRO | Error, for reference only |
| Curve | 2 x DRO - OEM DRO, the value that goes in the .dat file |
