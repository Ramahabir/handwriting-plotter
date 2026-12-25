# Handwriting Plotter

Turn your own handwriting into single-line pen paths for a CNC machine, pen plotter, engraver or laser. Every repeated letter comes out a little different, the way real handwriting does.

**Open the app:** https://ramahabir.github.io/handwriting-plotter/

It runs entirely in the browser. Your letters are kept in that browser only, and nothing is uploaded.

## How to use it

1. **My letters:** write each character three times with a stylus, finger or mouse. Or print the PDF sheet, fill it in with a dark pen and load a photo of it. Use **Save my hand** to keep a copy or move it to another device.
2. **Text to plot:** type your text, choose the paper and letter size, and set how much variation you want. Then download G-code, SVG, DXF or HPGL.
3. **Font files:** download an installable font, a single-line font, or a font for Inkscape's Hershey Text.

Letters you haven't written yet use a demo handwriting.

## Before your first plot

The pen heights, servo values and speeds in the presets are starting guesses. Set them for your machine, and do a dry run with the pen or tool raised.

## Using an Ender 3

Choose **Ender 3 with a pen on Z (Marlin)** as the machine type. The pen clamps beside the nozzle and the Z axis lifts it, so no wiring or firmware change is needed. Download the pen setup file, the dry run and the G-code, then follow **Ender 3 steps** in the app. Never use Auto home while the pen is fitted.

## Limits

- Letters are written separately, so joined-up cursive isn't supported.
- A font file can hold only a few fixed shapes per letter, and some CNC programs ignore the extras. **Text to plot** gives the most natural result.

## Run it offline

Download `index.html` and open it in Chrome or Edge. There is nothing to install or build.
