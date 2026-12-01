# Bring-up checklist

From unopened boxes to four lit panels showing a test pattern. Work through it in
order; each step rules something out before the next one depends on it.

> **Not yet run.** This is the plan, written before the parts arrived. Record what
> actually happened in the "Result" lines, then fold the answers back into
> [hardware.md](hardware.md).

Background for every step is in [hardware.md](hardware.md).

## 1. Before anything is powered

- [ ] Request a personal OneBusAway API key (see [data-sources.md](data-sources.md)).
      It can take a while to arrive, so do it first.
- [ ] Check the contents of each panel box: ribbon cable, power lead, jack adapter,
      mounting screws.
- [ ] Note the arrows printed on the back of each panel. They show which way is up and
      which way data flows (IN to OUT).

## 2. Power leads

- [ ] Screw each panel power lead into a jack adapter: red to +, black to −.
- [ ] Plug in the 5V supply and the splitter with **no panels connected**.
- [ ] Measure each of the four leads at the panel plug with a multimeter. Each must
      read about **+5V**. A lead that reads −5V is wired backwards; do not use it.

Result:

## 3. Prepare the Pi

- [ ] Write Raspberry Pi OS Lite to the microSD card with Raspberry Pi Imager. In the
      Imager's settings, set the hostname (`transitmap`), the wifi network, and enable
      SSH.
- [ ] Boot the Pi on its own, without the bonnet, and confirm `ssh transitmap.local`
      works.
- [ ] Turn off on-board sound: add `dtparam=audio=off` to `/boot/firmware/config.txt`
      and reboot.
- [ ] Build the matrix library:

      ```
      sudo apt update && sudo apt install -y git build-essential
      git clone https://github.com/hzeller/rpi-rgb-led-matrix.git
      cd rpi-rgb-led-matrix && make
      ```

- [ ] Shut down, unplug, and fit the Triple Bonnet onto the header. Check whether the
      heatsink fits under it.

Result:

## 4. One panel

Connect a single panel to bonnet port 1 with a ribbon cable, and to power.

- [ ] Run the demo at low brightness:

      ```
      cd examples-api-use
      sudo ./demo -D0 --led-rows=64 --led-cols=64 --led-slowdown-gpio=4 --led-brightness=30
      ```

- [ ] A clean rotating square means the pin mapping and E-line switch are right.
- [ ] Scrambled, doubled or half-height picture: flip the bonnet's E-line switch.
- [ ] Nothing at all: recheck power and the ribbon direction (into the panel's IN
      connector), then try `--led-panel-type=FM6126A`.
- [ ] Flicker or sparkle: try other `--led-slowdown-gpio` values.

Result (switch position, flags that worked):

## 5. All four panels

Wire both chains: port 1 to the top pair, port 2 to the bottom pair.

- [ ] Run with the full geometry:

      ```
      sudo ./demo -D0 --led-rows=64 --led-cols=64 --led-chain=2 --led-parallel=2 \
          --led-slowdown-gpio=4 --led-brightness=30
      ```

- [ ] Use the `pixel-mover` example to walk a single pixel around and confirm the four
      panels form one continuous 128x128 surface with (0,0) at the top left. If a panel
      is out of place or rotated, fix it by re-seating panels or with
      `--led-pixel-mapper`.
- [ ] Add `--led-show-refresh` and note the refresh rate.
- [ ] Leave it running for an hour, then check `vcgencmd measure_temp` (under about
      70°C is fine).
- [ ] With the multimeter, check the supply still reads close to 5V at the panels
      while the demo runs.

Result (panel arrangement, pixel mapper, refresh rate, temperature):

## 6. Hand over to software

With the flags settled, the remaining work is software:

1. Port the simulator's frame builder to the Pi, sending frames to the panels through
   the library's Python binding.
2. Port the animation (gliding vehicles, pulse, ripple, drifting highlight) from the
   simulator's browser page to Python.
3. Add a visible "data is stale" state for when the API cannot be reached.
4. Write the phone control page.
5. Run it as a service that starts at boot.
6. Measure the lit board, then design the frame and diffuser.
