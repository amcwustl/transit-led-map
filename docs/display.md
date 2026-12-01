# Display design

What the board shows and how each element is drawn. The canvas is 128 x 128 pixels,
made of four 64x64 panels, so there is a join at x = 64 and at y = 64.

| Route 45 | E Line | Link light rail |
|---|---|---|
| ![Route 45 screen](screenshots/route-45.png) | ![E Line screen](screenshots/e-line.png) | ![Link light rail screen](screenshots/light-rail.png) |

## Screens

One line per screen, switched from the control page:

| Screen | Lines | Map scale |
|---|---|---|
| Route 45 | King County Metro Route 45 | 16.7 LEDs per km |
| E Line | RapidRide E Line | 6.1 LEDs per km |
| Link | 1 Line and 2 Line, cropped at SODO so the north end stays large | 4.4 LEDs per km |

## Map

- **True geography.** Route shapes come from the transit API and are fitted to a
  rectangle chosen per screen. Nothing is straightened.
- **One line per direction.** Each direction of travel is a thin, dim line in the route
  colour, offset 2 pixels to the right of the street centre. Opposing vehicles never
  overlap, and a vehicle's side of the street shows which way it is going.
- **Stops** are brighter dots on the line. A faint highlight drifts along each line in
  the direction of travel.
- **Shorelines** are drawn as faint blue-green outlines for orientation, kept 2 pixels
  clear of the route so they are not mistaken for it.
- **Link shared track**, where the 1 Line and 2 Line run together, is dashed green and
  blue. The 1 Line fades out at the bottom edge where the map is cropped.
- **Place labels** mark a few stops per screen in dim grey. They are placed with
  collision checks against the route, the text block and each other, and labels that
  do not fit are dropped.

## Vehicles

- A 3x3 block with a two-pixel fading tail.
- Positions update about every 30 seconds. Between updates each vehicle glides toward
  its newly reported position instead of jumping.
- Only vehicles in service with a live position are shown.

| Screen | Colour | Meaning |
|---|---|---|
| Buses | White | On time |
| Buses | Amber | 3 or more minutes late |
| Link | Green | 1 Line |
| Link | Blue | 2 Line |

## Your stop

- A **magenta ring** on the map.
- The **next vehicle due** at your stop pulses, in step with a small marker beside the
  arrival time.
- The ring **ripples** when the next vehicle is 2 minutes away or less.

## Text block

Placed in the empty part of each map, one item per row:

1. The line badge: outlined, in the route colour.
2. Your stop's name, in a dimmer magenta so the ring stays the brightest magenta thing.
3. Direction of travel.
4. Minutes to the next arrival. This is the only large number on the board. When the
   vehicle is due it reads "now" in small letters.
5. "then" and the following two arrival times.

A dim clock sits in the top right corner.

## Legend

Always on the board, kept small: a single row along the bottom on Route 45, and a
three-line stack in a corner on the E Line and Link, whose routes run to the bottom
edge.

## Colours

| Use | RGB |
|---|---|
| Route 45 | (0, 150, 255) |
| E Line | (255, 40, 30) |
| Link 1 Line | (0, 220, 70) |
| Link 2 Line | (0, 140, 255) |
| Your stop | (255, 0, 200) |
| Late bus | (255, 180, 0) |
| On-time bus | (255, 255, 255) |
| Shoreline | (18, 40, 40) |

Route lines are drawn at about a third of the route colour's brightness and stops at
about 60%. Text uses only two greys, because close grey levels cannot be told apart on
an LED panel.

## Fonts

Both from the X11 misc-fixed bitmap set:

- `7x13B` for the line badge and the next-arrival number.
- `5x7` for everything else. At 2.5 mm pitch that text is 17.5 mm tall.

## Layout rules

- Lettering is positioned so that no character straddles a join between panels where
  that can be avoided.
- Colour is reserved for transit. Everything else is grey or near-neutral.
- Text stays small. The map is the subject; the arrival time is a caption.

## Known limits

- At this scale a vehicle moves only 1 to 4 LEDs between position reports, so motion
  reads as a slow creep, most of all on Link.
- Downtown is crowded on the Link screen.
- A vehicle that has just left can read "now" for up to a minute.
- Arrivals that are schedule-only look the same as live predictions.
