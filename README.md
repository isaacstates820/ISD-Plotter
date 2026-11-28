# ISD Plotter

A DIY X/Y pen plotter built for elementary kids at ISD, plus **ISD Plotter Studio**, the app that drives it.

## The machine
- Frame: 2040 / 2020 aluminium extrusion
- Board: BTT SKR Mini E3 V2.0 running Marlin
- Pen lift: micro servo on the Z-probe header (PA1)
- Screen: original Ender-3 12864 screen with a custom **Plotter** menu
- Power: 19 V laptop charger
- Drawing area: 350 × 300 mm

## ISD Plotter Studio (the app)
Download the latest **Setup** (installs) or **Portable** (runs from a USB stick) exe from the **Releases** page.

- **Draw:** freehand, shapes, text in 12 single-line fonts (cursive too), multi-line text
- **Pen colors:** pick a color per line, paint-bucket **fill**; lightest colors draw first
- **Image:** pictures and PDFs turned into outlines, fills or shading; click to fill coloring pages
- **Pen changes:** the plotter parks, beeps and asks for the next pen (on the app and the screen)
- **Live Draw:** the plotter copies your mouse as you draw
- **Control:** connect over USB, jog, set pen up/down, run and monitor jobs, paper guide
- 7 color themes

## Folders
| Folder | What's in it |
|---|---|
| `app/` | App source (one HTML file) and the Electron wrapper that makes the Windows exe |
| `firmware/` | Marlin config for the plotter, boot screen, and a ready-to-flash `firmware.bin` |
| `stls/` | Every part to 3D print, sorted by where it goes |
| `gcode/` | Ready-to-run drawings: paper guide, maze + answer, art |
| `cad/` | Python (CadQuery) scripts that generate the parts and G-code |

## Build the app yourself
```
cd app
npm install
npx electron-builder --win dir --x64
makensis installer.nsi      # installer
makensis portable.nsi       # portable exe
```

## Flash the firmware
Copy `firmware/firmware.bin` to the board's SD card, delete `FIRMWARE.CUR`, power on, wait ~20 s, then send `M502` and `M500`.

## Credits
- Firmware is based on [Marlin](https://github.com/MarlinFirmware/Marlin) (GPL-3.0)
- PDF import uses [pdf.js](https://github.com/mozilla/pdf.js) (Apache-2.0)
- Single-line fonts: Hershey fonts and EMS fonts by Evil Mad Scientist (SIL Open Font License), via [hersheytext](https://github.com/techninja/hersheytext)
