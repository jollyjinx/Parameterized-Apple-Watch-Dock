# Parameterized Apple Watch Dock

<p align="center">
  <img src="Publishing/Cover-3x4.png" width="420" alt="Parameterized Apple Watch Dock with the charging puck on top and the cable wrapped around an EU power adapter">
</p>

This one-piece dock clips onto an EU power adapter. The Apple Watch charging puck sits on top, and the spare cable wraps around the sleeve. Two rounded hooks hold the adapter in place.

## Choose a file

| File | Use it to |
| --- | --- |
| [Bambu Studio project (.3mf)](Publishing/Watch%20Mount%20Adjustable%20-%20Snap%20Hooks.3mf) | Slice the supplied size with the saved print profile. |
| [SolidCraft source (.sc)](Watch%20Mount%20Adjustable%20-%20Snap%20Hooks.sc) | Resize the sleeve, adjust the snap hooks or change the puck seat. |
| [STEP model](Publishing/Watch%20Mount%20Adjustable%20-%20Snap%20Hooks.step) | Open the default solid in another CAD application. |
| [CAD bundle (.zip)](Publishing/Watch-Dock-CAD-only.zip) | Download the SolidCraft and STEP files together. |

## Check the fit

Measure the unplugged adapter before printing. The default sleeve fits around a **42 × 27 mm** body that measures **42.5 mm** from the USB face to the base of the pins. The connector opening is 32.5 × 17.5 mm.

To adapt the mount, open the SolidCraft file and change the parameters below. The puck recess stays the same size when you resize the sleeve.

| Parameter | Default | What to measure or adjust |
| --- | ---: | --- |
| `PlugWidth` | 42 mm | Long side of the USB face |
| `PlugHeight` | 27 mm | Short side of the USB face |
| `PlugLength` | 42.5 mm | Adapter body length, excluding the pins |
| `CornerRadius` | 6 mm | Radius of the adapter corners |
| `FitGap` | 0.25 mm | Clearance on each side |
| `HookWidth` / `HookRadius` | 5 / 0.5 mm | Width and lip radius of each snap hook |
| `PuckDiameter` / `PuckDepth` | 27.8 / 6.5 mm | Diameter and depth of the charging puck recess |

After making changes, export a new 3MF and check the fit with your hardware.

## Print and assemble

The saved Bambu Lab H3C profile uses Generic PLA, a 0.4 mm nozzle, 0.20 mm layers, two walls, 15% infill and no supports. Select your printer and filament before slicing. Put the **flat connector end on the bed** with the hooks facing up. Check that both retaining lips appear in the layer preview.

1. With the adapter unplugged, slide the USB end into the sleeve. Both hooks should catch the edge without force, leaving the pins clear.
2. Guide the puck cable into the slot and press the puck into the recess with its charging face exposed.
3. Wrap the cable around the sleeve under the shelf and lower keeper. Leave enough slack to reach the USB port.
4. Plug the cable into the adapter through the window. Check that the cable is free of pinches and the adapter stays seated.

To remove the puck, unplug the adapter and push the puck out through the 20 mm opening underneath.

## Printed dock

| Watch on the dock | Cable routing and snap hooks |
| --- | --- |
| ![Apple Watch charging on the printed dock at a wall outlet](Publishing/Photos/charging.jpg) | ![Printed dock with the puck seated and the cable wound around the adapter](Publishing/Photos/adapter.jpg) |

| [USB connection](Publishing/Photos/connector.jpg) | [Dock at the outlet](Publishing/Photos/wall.jpg) |
| --- | --- |
| ![Cable entering the USB port through the connector window](Publishing/Photos/connector.jpg) | ![Wall-mounted dock with the charging face exposed](Publishing/Photos/wall.jpg) |

## Model previews

See the [snap hooks](Publishing/Hooks-4x3.png), [connector opening](Publishing/Connector-4x3.png) and [six-second turntable](Publishing/Turntable.mp4) in the CAD renders. The photos above show the printed dock. The [landscape](Publishing/Cover-4x3.png) and [portrait](Publishing/Cover-3x4.png) listing covers are AI edits of the adapter photo.

## License

This project is available under the [MIT License](LICENSE).
