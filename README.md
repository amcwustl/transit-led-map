# Transit LED Map

A wall-mounted LED board that shows live Seattle transit on a real map. Every bus and
train on a line appears as a moving dot at its reported position, with the next
arrivals at your own stop beside it.

Three screens, one line each: King County Metro **Route 45**, the **RapidRide E Line**,
and **Link light rail** (1 Line and 2 Line).

| Route 45 | E Line | Link light rail |
|---|---|---|
| ![Route 45 screen](docs/screenshots/route-45.png) | ![E Line screen](docs/screenshots/e-line.png) | ![Link light rail screen](docs/screenshots/light-rail.png) |

*Screenshots from the browser simulator running on live data. Each dot is one LED.*

## Status

**Designed and simulated; hardware on order.** The display design is complete and runs
against live data in a browser simulator. The parts have been ordered and the next step
is bench bring-up. No code for the Raspberry Pi exists yet, and nothing in the hardware
docs has been tested on real panels; they say so where it matters.

| Stage | State |
|---|---|
| Display design at 128x128 | Done |
| Browser simulator on live data | Done (not published yet) |
| Parts list and wiring plan | Done: [docs/hardware.md](docs/hardware.md) |
| Bench bring-up of the panels | Next: [docs/bring-up.md](docs/bring-up.md) |
| Renderer running on the Pi | Not started |
| Phone control page | Not started |
| Frame and diffuser | Not started |

## The board

- **128 x 128 pixels**, 320 mm (12.6") square: four 64x64 RGB LED matrix panels at
  2.5 mm pitch, arranged 2 x 2.
- **Raspberry Pi 4** with an Adafruit Triple LED Matrix Bonnet, driving two chains of
  two panels through the [`rpi-rgb-led-matrix`](https://github.com/hzeller/rpi-rgb-led-matrix)
  library.
- **Live data** from the OneBusAway Puget Sound API, which covers both Metro buses and
  Link trains.
- **Control** from a phone: the Pi serves a small page on the home network to switch
  screens. Nothing runs in the cloud.

About $300 in parts before a frame. The full list, with part numbers, is in
[docs/hardware.md](docs/hardware.md).

## Reading the display

- The map is true to geography. Each direction of travel is its own thin line, drawn on
  the right-hand side of the street, so you can tell which way a vehicle is heading
  from where it sits.
- Vehicles are 3x3 blocks with a short fading tail. On the bus screens white is on
  time and amber is three or more minutes late. On Link, green is the 1 Line and blue
  is the 2 Line.
- Your stop is a magenta ring. The next vehicle due there pulses, and the ring ripples
  when it is two minutes away or less.
- The text block gives the line, your stop and direction, the minutes until the next
  arrival, and the two after that.

More in [docs/display.md](docs/display.md).

## Documentation

| Document | What it covers |
|---|---|
| [docs/hardware.md](docs/hardware.md) | Parts list, power, wiring, expected library settings |
| [docs/bring-up.md](docs/bring-up.md) | Step-by-step checklist from unopened boxes to four lit panels |
| [docs/display.md](docs/display.md) | The display design: map, vehicles, text, colours, fonts |
| [docs/data-sources.md](docs/data-sources.md) | OneBusAway calls, route and stop ids, API keys, pitfalls |

## Configuration

Your stops and API key live in `config.toml`, which is gitignored. Copy the template
and edit it:

```
cp config.example.toml config.toml
```

The template holds example stops on each line. See
[docs/data-sources.md](docs/data-sources.md) for how to find the id of your own stop.

## Repository layout

| Path | Contents |
|---|---|
| `config.example.toml` | Template for stops and the API key |
| `docs/` | Hardware, bring-up, display design and data documentation |
| `docs/screenshots/` | The three screens, from the simulator |

The simulator and the Pi renderer will be added here as they are ready to publish.

## Adapting it to other lines or cities

The map is drawn entirely in software from the route shapes the API returns, so nothing
about the board is tied to these three lines. Any agency with a OneBusAway server
exposes the same calls. Each screen's layout (where the map, text block and legend sit)
is hand-tuned to the shape of its route, so a new line needs a new layout.

## Credits

- Transit scheduling, geographic and real-time data provided by permission of King
  County. Live data comes through the OneBusAway Puget Sound API operated by Sound
  Transit.
- Shorelines © OpenStreetMap contributors, [ODbL](https://opendatacommons.org/licenses/odbl/).
- Bitmap fonts `5x7` and `7x13B` from the public-domain X11 misc-fixed set.
- Panel driving by Henner Zeller's
  [`rpi-rgb-led-matrix`](https://github.com/hzeller/rpi-rgb-led-matrix).
- Inspired by the circuit-board maps of the New York City subway that show live train
  positions.

## License

[MIT](LICENSE)
