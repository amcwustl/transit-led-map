# Hardware

Everything needed to light the board, how it connects, and the settings expected to
drive it.

> **Not yet tested on hardware.** The parts list is what was ordered. The wiring and
> settings come from the manufacturers' documentation and the `rpi-rgb-led-matrix`
> README. Items still to be settled on the bench are marked **To confirm**, and
> [bring-up.md](bring-up.md) is the checklist for settling them. This page will be
> updated with what actually worked.

## Parts

Prices are what was paid in November 2026, in US dollars.

| Part | Qty | Source | Price |
|---|---|---|---|
| Waveshare RGB-Matrix-P2.5-64x64: 64x64 RGB LED panel, 2.5 mm pitch, 160 x 160 mm, HUB75 | 4 | [Amazon, ASIN B0BQYFRVTR](https://www.amazon.com/dp/B0BQYFRVTR), sold by Waveshare | $39.99 each |
| Raspberry Pi 4 Model B, 2GB | 1 | PiShop | $67.50 |
| [Adafruit Triple LED Matrix Bonnet (6358)](https://www.adafruit.com/product/6358) | 1 | DigiKey | $9.95 |
| [5V 4A switching power supply, UL listed (Adafruit 1466)](https://www.adafruit.com/product/1466), for the panels | 1 | Adafruit | $14.95 |
| DC splitter cable, 1 female to 4 male, 5.5 x 2.1 mm barrel, rated 5A | 1 | Amazon | about $8 |
| Raspberry Pi USB-C power supply, 5.1V 3A, UL listed (PiShop SKU 1203) | 1 | PiShop | |
| 32GB microSD card (PiShop SKU 1363-1) | 1 | PiShop | |
| Aluminium heatsink set for Pi 4 (PiShop SKU 1723) | 1 | PiShop | |

Tools: a multimeter (to check power lead polarity before connecting a panel) and a
microSD card reader.

Not chosen yet: the frame, backing and diffuser. They will be sized from the assembled
panels.

### What comes in each panel box

One HUB75 ribbon cable, a power lead (panel plug on one end, fork terminals on red and
black wires on the other), a barrel-jack-to-screw-terminal adapter, four magnetic
mounting screws, and a jumper-wire cable. The four ribbon cables and four jack adapters
cover everything below; nothing extra is needed for data or power wiring.

## How it goes together

```
                        5V 4A supply
                             |
                    1-to-4 splitter cable
              ________________|________________
             |          |           |          |
        jack adapter (x4, from the panel boxes), each
        screwed to a panel power lead: red to +, black to -
             |          |           |          |
         +--------+ +--------+
         | panel  |→| panel  |   top pair    ← bonnet port 1
         +--------+ +--------+
         +--------+ +--------+
         | panel  |→| panel  |   bottom pair ← bonnet port 2
         +--------+ +--------+

   Raspberry Pi 4 + Triple Bonnet (plugs onto the 40-pin header)
             |
      its own USB-C supply
```

### Power

Two wall plugs: one supply for the panels, one for the Pi.

- **Panels:** 5V 4A supply → splitter cable → the four jack adapters → each panel's
  power lead, fork terminals screwed in with red to + and black to −.
- **Pi:** its own USB-C supply. The Triple Bonnet carries data only and has no power
  jack.
- **Check polarity first.** Before connecting any panel, measure each power lead with
  a multimeter and confirm +5V, not −5V. Waveshare warns that some leads ship with the
  polarity reversed.

**Why a 4A supply.** Each panel is rated at 4A with every LED at full white, 16A for
four. This display is mostly dark: computed from the simulator's frames, it lights 9 to
11% of its LEDs, most of them dimly, and the LEDs draw under 1A in total on the busiest
screen. The panels' idle draw is not published; allow roughly 0.5 to 1A for four. These
are calculations, not measurements.

The consequence: anything that lights the whole board white (a test pattern, a bug)
would ask for far more than the supply can give, and the supply will sag or cut out.
Run first tests at low brightness (`--led-brightness=30`). If you want headroom for
full-brightness content, use a 5V supply of 15A or more instead.

The library's README suggests a large capacitor across the panel supply if the picture
glitches when many LEDs change at once. Not expected to be needed here.

### Data

Two chains of two panels:

- Bonnet port 1 → panel IN, that panel's OUT → next panel's IN, for the top pair.
- Bonnet port 2, the same, for the bottom pair.

Two short chains were chosen over one chain of four because the library's README
describes 16K pixels on a single chain as "already pushing limits". The bonnet plugs
straight onto the Pi's header; there is no soldering.

## Software settings

The panels are driven by [`rpi-rgb-led-matrix`](https://github.com/hzeller/rpi-rgb-led-matrix).
Its Python binding accepts whole images, which is what the renderer produces.

Expected flags:

```
--led-rows=64 --led-cols=64 --led-chain=2 --led-parallel=2 --led-slowdown-gpio=4
```

| Setting | Expected | Status |
|---|---|---|
| GPIO slowdown | `4`, as in Waveshare's own Pi 4 instructions for this panel | To confirm |
| Pin mapping | The library default (`regular`). Adafruit's guide for the Triple Bonnet says to use the "standard/active3 pinout" | To confirm |
| E address line | Needed for 64-row panels. Set by a slide switch on the bonnet; if the picture is scrambled, flip it | To confirm |
| Panel orientation | Whether any panel is mounted rotated, and whether a `--led-pixel-mapper` is needed for a 2x2 from two chains | To confirm with the `pixel-mover` demo |
| Panel type | None. If a panel stays dark, try `--led-panel-type=FM6126A` | To confirm |
| Refresh rate | Measure with `--led-show-refresh` | To measure |

Also required by the library: it must run as root, and the Pi's on-board sound must be
off (`dtparam=audio=off` in `/boot/firmware/config.txt`).

Keep the library's luminance correction on and set dim colours through the colour
values themselves. The design relies on very dim lines, which come out wrong otherwise.

## Heat

The panels run cool at this load. The Pi runs one core flat out for the library, so
leave the back of the frame open and check `vcgencmd measure_temp` after an hour; under
about 70°C is fine. The heatsink may be too tall to fit under the bonnet, which
overhangs the processor. If so, leave it off or add an extra-tall 2x20 stacking header.
Keep both wall adapters outside the frame.

## Control

The Pi is the always-on device. It joins the home wifi, fetches the transit data,
drives the panels and serves a small control page, so a phone on the same network can
switch screens at an address like `http://transitmap.local:8045`.

A physical push button can be added later. The bonnet covers the Pi's header, so that
needs a stacking header or a soldered connection.

## Going bigger

Six panels in a 3 x 2 arrangement (192 x 128) work with the same Pi and the same
bonnet, as three chains of two. It needs two more panels and a larger power supply.
The extra width mainly benefits wide routes such as the 45.
