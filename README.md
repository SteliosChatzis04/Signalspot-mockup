# SignalSpot - clickable Phase 1 prototype

**[Open the live prototype](https://stelioschatzis04.github.io/Signalspot-mockup/)**

An interactive design prototype of **SignalSpot**, an Android app that measures WiFi and draws a floor-plan signal heatmap. It shows the planned screens and flows only. It is **not the real app**: there is no real WiFi, GPS, camera, share or notification here.

Single self-contained file: `index.html` (inline CSS and JS, no network, no external fonts or icons).
Open it by double-clicking, or from a terminal: `start "" index.html` (Windows). Any current Chrome, Edge or Firefox works.

The prototype follows the design specs of the main SignalSpot project (design tokens for light and dark, and the screens, states, microcopy and flows); those spec files are not part of this repository. Where the prototype had to invent something, it is listed under "Deviations".

## Controls (left strip, outside the phone)

| Control | Use |
|---|---|
| Jump to screen | The 12 screens. Home stays at the bottom of the back stack, like the drawer. |
| State | Grouped presets for screenshots: not connected, location permission missing, first run, empty data, speed test unavailable, heatmap with 0 / 2 / 5+reading / 8 points, Quick plan blank grid (0 and 6 points), room photo backdrop, new-plan sheet, drawing help sheet (first and last example, two-floor example), name dialog for Quick plan, Tidy sketch (on / processing / off / failed), heatmap on a tidied plan, empty Floor Plans list, map with pin card / filter / offline / no Spots with location on / no location with Spots / no location and no Spots (zoomed-out Greece view with the hint "Allow location to center the map on you"), swipe-delete with Undo, form error, spinner, date picker, time picker, notification shade, etc. |
| Simulate OS theme | Light / Dark. Stands in for the phone's own light/dark setting, so it only changes the look while Settings > Appearance > Theme is **System** (the default). On first load the prototype reads the browser's `prefers-color-scheme` and follows it live. Choosing Light or Dark in Settings overrides it. |
| System Back / Esc | Closes the top overlay, then goes back (discard dialog on a dirty form). |
| Reset demo data | Restores seed data and flags, returns to Home. |
| Simulate phone heading | Slider 0-359. Rotates the compass dial on a Quick plan. Real phones with an absolute `deviceorientation` event also move it. |
| View | Zoom (Fit, 100, 125, 150 percent), device frame on/off, "Hide controls" for clean screenshots (a "Show controls" pill appears top-left). |

For crisp screenshots: Zoom 100% (or browser zoom 200%), Device frame off, Hide controls, then capture the phone.
On viewports under 760 px wide the strip moves above the phone and the phone scales to fit.

## Screen index (12)

| # | Screen | What to try |
|---|---|---|
| 1 | Home | Hamburger or edge-swipe opens the drawer. Connection Info card (live reading refreshes every 2.5 s) taps to Measure. Shortcut tiles. Extended FAB "Measure". |
| 2 | Measure | "Run speed test": latency pings (indeterminate), download (determinate), result, Spot Score 82. "Save" (snackbar), "Save as spot" (goes to the form). Opened from Spot Detail "Re-measure" it shows only "Save to spot". |
| 3 | Measurement History | Trend chart, band chips (re-filter list and chart), date-grouped rows, tap a row for the details bottom sheet (Spot name links to Spot Detail). |
| 4 | Floor Plans List | 2-column grid, overflow menu (Rename / Delete + confirmation), FAB opens the new-plan sheet: Take photo, Choose image, **Quick plan** (blank grid, name only), the one-line "approximate" hint, and **How to draw a plan** (opens the drawing help bottom sheet: 5 picture steps, two-floor and router notes, swipeable example sketches). The empty state has the same help link. |
| 5 | Floor Plan Heatmap | Tap the plan to place a point (pulsing ring, "Reading... ~3 s", then a coloured point). Long-press a point to delete (Undo). Layers icon toggles the overlay, share icon opens the share sheet. Overlay is a real IDW gradient drawn on a canvas from the points. |
| 6 | Venue Map | With no location permission and no Spots it opens zoomed out on Greece (about zoom 6, centre 39.0N 22.0E) with the hint "Allow location to center the map on you"; "Center on me" asks for permission and then centres on you. Drag to pan, "Center on me", tap a pin for the info card (tap the card for Spot Detail), "Min score" slider filters pins live (grey pins always stay), long-press the map to add a spot. |
| 7 | Spots List | Tap a row, or drag it sideways (about 40 percent) to delete with the "Undo" snackbar. Delete key also works on a focused row. |
| 8 | Spot Detail | Re-measure, Edit, Share (share sheet), Show on map, reminder card ("Remind me to re-measure", permission rationale, date picker, "Cancel reminder"), measurement list. |
| 9 | Add / Edit Spot | ImageButton (photo source sheet, camera and photo-picker mocks), EditText with required validation, read-only address with lookup progress, RadioGroup, CheckBoxes, Spinner (popup), RatingBar, date and time pickers, notes. Back with unsaved edits shows the discard dialog. |
| 10 | Gallery | 3-column edge-to-edge grid with Spot / Plan tags; tiles open Spot Detail or the Heatmap. |
| 11 | Settings | Weak-Signal Alert switch (permission rationale on first use), threshold slider, reminder time, units and theme toggles, geocoding server, Demo tools. |
| 12 | About | Hero, version, privacy line, credits. |

## Flows wired end to end

- **UJ-2:** Home FAB > Measure > Run speed test > score 82 > Save as spot > form prefilled (address lookup fills Address and Name) > pick details > Save > Venue Map opens centred on a new green pin (drop animation) > tap pin > info card > Spot Detail.
- **UJ-1:** Floor Plans > FAB > Take photo (camera rationale, simulated camera) or Choose image (photo picker mock) > "Name this plan" > Heatmap > add points (hint "Add at least 3 points" at 1-2) > overlay and legend at 3+ > toggle overlay > Share.
- **UJ-3:** Settings > Demo tools. "Send weak-signal alert now" opens a mock Android notification shade; tapping the notification opens Measure (Home below it). "Test reminder in 1 minute" shows the snackbar, then (after about 2.5 s, demo speed-up) the shade; tapping opens that Spot Detail.
- **Compass (Quick plan):** open the preset group "Quick plan compass". The dial rotates with the heading slider; tap it, then Set, to make the current heading the top of the plan (arrow points up when you face it). States: first-use tip, compass unsure, no sensor (dial hidden).
- **Quick plan:** Floor Plans > FAB > Quick plan > name > Heatmap on a blank grid (generated in code, no image). Points, overlay, legend and Share work as with an image. Quick plans show "Quick plan" on their card and are left out of the Gallery.
- **Tidy sketch:** Floor Plans > FAB > Take photo (simulated camera shows a photo of a hand-drawn plan) or Choose image (first tile is the same kind of photo, third is a room photo) > the name dialog has a **Tidy sketch** switch (default on) with an Original / Tidied preview. Tidying runs for about 1 s with a spinner; switch it off and the original is used; the switch decides which image the new plan uses. The "Tidy sketch: failed" state keeps the original and shows a snackbar.
- **Drawing help from the name dialog:** the "How to draw a plan" link closes the dialog, opens the help sheet, and brings the dialog back (name and Tidy state kept) when the sheet closes.
- **Map long-press > form:** long-press an empty map spot, the form opens with those coordinates and returns to the map with the new pin.

## Data

Seeded in Patras: 7 spots (6 on the map, 1 without location, 1 not measured), 11 measurements (mixed 2.4/5 GHz, one signal-only), 2 floor plans (8 and 4 points) drawn as SVG sketches, 10 generated "photos" (SVG). All in memory; reload or "Reset demo data" restores it. Score model: signal piecewise-mapped so the 70 and 40 band cut-offs equal -62 and -74 dBm; with a speed test, 70 percent signal plus 30 percent download.

## Deviations and limits

- **Tidy sketch is a simulation of what the Android build will do** (Bitmap, grayscale, divide out the uneven paper light, soft threshold, dark ink on white paper, max 1600 px long side on a background thread). Here the same steps run for real in a `<canvas>` on a simulated photo (an SVG with paper grain, uneven shadow, wobbly pencil lines and a slight rotation). It darkens and whitens only; it does not straighten lines or recognise rooms. On a room photo it gives a harsh black-and-white result, which is why the hint says to turn it off.
- The example sketches and the simulated paper photo use a handwriting font fallback (Segoe Print / Bradley Hand / Comic Sans) and an SVG displacement filter for the wobble.
- Mouse drag works on the example pager; touch swipes natively; the dots are buttons.

- The Greece fallback view of the Venue Map is a schematic outline, not real tiles, and long-press to add a Spot is disabled there (the spec allows it with coarse coordinates).
- Prototype only: no real Wi-Fi, GPS, camera, share or notifications. Camera, photo picker, share sheet and notification shade are mocks. Map tiles are an invented OSM-style SVG, not real OSM data.
- Roboto is not bundled; it falls back to Segoe UI / system font where Roboto is not installed (sizes and weights follow the M3 scale).
- Speed test is shortened to about 5 s (spec: up to 10 s). Reminder demo waits about 2.5 s instead of 1 minute.
- Units toggle is "Mbps / MB/s" (EXPERIENCE.md leaves the unit choice open).
- Time picker is a simplified 24 h dial; the date picker is a basic M3 month grid (no year or input mode).
- Trend chart band guides drawn at 50 percent alpha instead of 30 so they print visibly.
- Cold-load progress state of the Home card and the "Image not found" plan state are not shown as presets (the latter appears if you jump to Heatmap with no plans).
- Dynamic type, TalkBack custom actions and real haptics cannot be shown; ARIA labels, 48 px hit areas and keyboard Delete on spot rows are in place.

## License

Released under the [MIT License](LICENSE).
