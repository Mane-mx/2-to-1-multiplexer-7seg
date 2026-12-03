<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the larger dimension should be no larger than 1024 pixels. Since this file is also shown on
the README of your project, we recommend placing any images in the `docs/` folder and referencing them using
relative paths.

-->

## How it works

This project is a 2-to-1 multiplexer with an enable switch that shows the selected input (0 or 1) on the 7-segment display. It uses four inputs: EN (ui[3]) to turn the display on or off, SEL (ui[2]) to pick the channel, D0 (ui[1]) as the first data input, and D1 (ui[0]) as the second data input. When EN is 0, all segments stay off. When EN is 1, the circuit reads D0 (if SEL = 0) or D1 (if SEL = 1) and turns on the segments (uo[0] to uo[6]) to show 0 or 1.

## How to test

1. Put EN (ui[3]) to 0 and move SEL, D0, and D1. The display should stay off.
2. Put EN (ui[3]) to 1 and keep SEL (ui[2]) at 0. Move D0 (ui[1]) between 0 and 1 and check that the display shows 0 and 1 while D1 does nothing.
3. Put SEL (ui[2]) to 1. Move D1 (ui[0]) between 0 and 1 and check that the display follows D1 while D0 does nothing.

## External hardware

Only the standard Tiny Tapeout demo board switches and 7-segment display are needed.
