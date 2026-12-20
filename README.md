# Part Maker

I built Part Maker to go from a few shaft measurements and a tooth count to a STEP file I can drop into a CAD assembly. It runs in the browser and supports spur, helical, herringbone and straight bevel gears, matched gear pairs and timing belt pulleys.

**[Open Part Maker](https://homeserver.tail6d744e.ts.net:10000/)** · [Try a gear pair](https://homeserver.tail6d744e.ts.net:10000/?kind=2&pair=1&z=20&b_z=36&width=21&b_width=21&beta=30&backlash=0.1&hub=1&hubD=22&hubL=5&b_hub=1&b_hubD=32&b_hubL=6&b_bore=15) · [Try a pulley](https://homeserver.tail6d744e.ts.net:10000/?belt=2&z=20&width=7&flange=1&hub=1&hubD=10&hubL=5)

![Part Maker in dark mode with a 20-tooth herringbone driver outlined in orange and a blue 36-tooth driven gear](images/herringbone-pair.png)

## Design a gear pair

The pair above gives a **1.8:1 reduction** with the shafts **64.663 mm apart**. Click either gear to edit its tooth count, face width, bore or hub. The orange outline follows the selection. The two gears share pitch, pressure angle and backlash.

Press **Play** to see the gears turn together. Download either part on its own or export both solids in their starting positions. The pair STEP leaves the assembly constraints up to you.

## Straight bevel gears

![A 20-tooth straight bevel pinion in orange driving a blue 32-tooth gear on a perpendicular shaft](images/bevel-pair.png)

[Open this 20/32 bevel pair](undefined/?kind=3&pair=1&z=20&b_z=32&width=11&hub=2&b_hub=2&backlash=0.1). It gives a **1.6:1 reduction** between shafts that meet at **90°**. The two pitch cones share an apex, with angles of 32° and 58°. The editor calculates both angles from the tooth counts. For a [single bevel gear](undefined/?kind=3), enter the mating tooth count to define its cone.

You can add back hubs and download separate or combined STEP files. The models have flat end faces and sharp root transitions. I’m using them for assembly layout and prototyping.

## Fit the part to a shaft

![Helical gear with an integral front hub, a D-shaped bore and two small relief holes at the ends of the flat](images/shaft-fit.png)

[Open this helical gear](https://homeserver.tail6d744e.ts.net:10000/?kind=1&beta=28&hub=1&hubD=15&hubL=5&z=24&m=1.25&width=10&bore=8&flat=1&relief=1.2&boreChamfer=0.2). The shaft is 8 mm across and measures 7 mm from the flat to the opposite side, giving a **1 mm flat depth**. The two relief holes run through the gear and hub. A bore allowance adjusts both shaft dimensions equally while keeping the flat depth fixed.

For other shafts, start with a round bore or pick a motor preset and adjust it to your measurements. Hubs can extend from the front, back or both faces.

## Build a timing pulley

![Light mode showing a 20-tooth 1.5GT timing pulley with a front hub and guide flanges on both sides](images/timing-pulley.png)

[Open this 20-tooth 1.5GT pulley](undefined/?belt=1.5&z=20&width=7&flange=1&hub=1&hubD=10&hubL=6). It has a 7 mm toothed width, two 1 mm flanges and a 6 mm front hub extension. The overall length is 15 mm.

Choose the profile that matches the pitch of your belt. You can also start with [2GT (2 mm)](undefined/?belt=2&z=20&width=7&flange=1&hub=1&hubD=10&hubL=5) or [3GT (3 mm)](undefined/?belt=3&z=20&width=10&flange=1&hub=1). Leave a little side clearance when setting the toothed width.

The GT grooves approximate nominal belt geometry. Check the supplier’s drawing and test the fit with your belt before making a batch.

## How it runs

I host the site on a Raspberry Pi 5 with 8 GB of RAM. Tailscale Funnel provides public access. The visitor’s browser handles the CAD work.

- **React and TypeScript** manage the parameters, unit conversions and shareable configurations.
- **Three.js** displays an immediate preview while the solid builds.
- **Replicad and Open CASCADE** generate the solid and STEP file in a WebAssembly worker.

Switch between metric and imperial inputs without changing the part. STEP files use millimeters. **Share** copies a link containing the current dimensions.

I check sample exports by reopening them in native Open CASCADE and measuring the resulting solids. The motion preview illustrates the gear ratio. Strength, tolerances and physical fit still need to be checked for each application.

This repository contains the project overview and screenshots. I keep the source code private.
