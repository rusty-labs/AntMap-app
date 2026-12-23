# AntMap

A simple offline navigation map for the Garmin Instinct 3. See where you are, save Home, drop flags and find your way back. The map is minimal on purpose: continent outlines and, for the USA, the interstate highways. No map downloads and no phone connection needed.

![AntMap](img/cover.png) ![Globe view](img/globe.png)

## Features

- US interstates with route numbers when zoomed in
- World continent outlines, with a globe view when fully zoomed out
- Capital cities, scale bar (km/m or mi/yd, following the watch setting)
- GPS position with a heading tick (the heading comes from GPS, so it updates only while moving)
- Save Home, Go to Home, dotted line to Home with distance and direction
- Up to 20 flags, with a jump to the next one
- Starts at your last known position, or at Home

## Controls

- **GPS (Enter) button:** switch between zoom, vertical pan and horizontal pan
- **Up / Down:** zoom or move the map, depending on the mode
- **Up long press:** menu
- **Back:** jump to your current GPS position
- **Back long press:** exit

## Menu

Hold **Up** to open it. The crosshair in the middle of the screen is the point the menu items use.

- **Save Home:** stores the crosshair position as Home.
- **Go to Home:** moves the map to Home.
- **Line to Home:** toggle; draws a dotted line from your GPS position to Home and shows the distance and direction (azimuth) to Home at the bottom of the screen.
- **Add/Remove Flag:** drops a flag at the crosshair, or removes the flag under it (up to 20).
- **Go to Next Flag:** moves the map to the next flag, in the order they were added, keeping the zoom.

Menu items appear only when they can be used: Go to Home needs a saved Home, Line to Home also needs a GPS position, and Go to Next Flag needs at least one flag.
- **Show Coordinates:** toggle; shows the latitude, longitude and military grid (MGRS) reference of the crosshair at the bottom of the screen.

## Supported devices

Garmin Instinct 3: Solar 45 mm / 50 mm, Solar Tactical 45 mm / 50 mm. AMOLED models are not supported yet; support is planned for future releases.

## Install

- **Connect IQ Store:** recommended, once the app is published.
- **Manually:** download the `.prg` file for your watch from [Releases](../../releases), connect the watch to a computer, and copy the file into `GARMIN\Apps`. A manual install is separate from the store version and keeps its own saved data.

## Feedback

Found a bug or have an idea? [Open an issue](../../issues).

The source code is not public.
