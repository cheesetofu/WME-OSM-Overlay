# WME OSM Overlay

A userscript that shows the OpenStreetMap standard map as a comparison layer in the Waze Map Editor (WME).

> [!WARNING]
> **For comparison only. Don't copy OpenStreetMap data into Waze.**
> OSM data is licensed under the [Open Database Licence (ODbL)](https://www.openstreetmap.org/copyright), and that licence isn't compatible with the Waze map. Tracing roads, copying names or adding places from this layer puts edits in your area at risk of being reverted.
> Use it to *notice* differences, such as a road that may be missing, a name that doesn't match, or an outdated junction. Then confirm the change with WME's own satellite imagery, Street View, a visit, or a source your community has approved.

This is not an official Waze or OpenStreetMap tool, and it comes as-is.

## Install

1. Install a userscript manager: [Tampermonkey](https://www.tampermonkey.net/) (Chrome, Edge, Firefox) or [Violentmonkey](https://violentmonkey.github.io/).
2. **Chrome only:** open `chrome://extensions`, click **Details** on Tampermonkey and turn on **Allow User Scripts**. If you don't see that toggle, turn on **Developer mode** at the top right instead. Without this, Chrome won't run the script and won't tell you why.
3. Open [`wme-osm-overlay.user.js`](../../raw/main/wme-osm-overlay.user.js) and click **Install** when your userscript manager asks.

## Usage

1. Open [waze.com/editor](https://www.waze.com/editor).
2. Turn the layer on in either place (they stay in sync):
   - the **Layers** menu on the map: tick **OpenStreetMap**
   - the **Scripts** tab in the left sidebar: open **OSM** and switch on **Show OpenStreetMap**
3. Lower the opacity until you can see Waze's roads and the OSM map together.

## Features

- **Worldwide.** Uses OSM's standard map, wherever you're editing.
- **Opacity slider.**
- **Sensible stacking.** The map sits above satellite imagery and below your roads and places. A switch moves it above them instead.
- **Shows at every zoom.** Zoom 0 to 19 uses OSM's own tiles. Past zoom 19 it stretches the zoom-19 tiles, so the layer doesn't vanish when you zoom right in.
- **Works alongside other overlays.** It only moves its own layer, and only when that layer is out of place. You can run it together with WME OneMap Overlay (or a similar overlay) without the two reshuffling the map every few seconds.
- **Remembers your settings** (show/hide, opacity, stacking) in your browser's `localStorage`.

There's no lines-only colour mode like in the OneMap overlay. That mode exists for tracing, and tracing is the thing you can't do with OSM data.

## Following OSM's tile rules

The map comes from tile servers that the OpenStreetMap Foundation runs on donations, so the script follows the [Tile Usage Policy](https://operations.osmfoundation.org/policies/tiles/):

- **Attribution:** "© OpenStreetMap contributors" is shown on the map whenever the layer is on, linking to the copyright page.
- **Referer:** every tile request sends one (your page's origin only, never the full address), as the policy requires.
- **Light use only:** tiles load only for what's on screen. There's no prefetching, bulk download or cache-busting.
- **Exact tile address:** it uses the address the policy specifies, `https://tile.openstreetmap.org/{z}/{x}/{y}.png`.

If tiles come back saying **"Referer is required"** or **"Access blocked"**, a privacy extension or antivirus is probably stripping the Referer header. Add an exception for `tile.openstreetmap.org`.

The policy forbids heavy use without permission. That's fine for a WME overlay used by editors, but don't build anything on top of this that downloads tiles in bulk.

## What it connects to

Map tiles from `tile.openstreetmap.org` are the only thing the script loads.

- It only uses the browser's normal image loading to fetch tiles. There are no `fetch` or XHR calls, no analytics and no remote code.
- It runs with `@grant none`. It has no `@connect`, `@require` or update URL, so the userscript manager gives it no extra powers and never fetches code for it.
- It doesn't read your edits, account or cookies, and it never changes the map. The only thing it stores is its own settings.

The OSMF tile servers see your IP address, which tiles your browser loads, and that the requests come from waze.com.

## Found a mistake on OSM?

Fix it on OpenStreetMap: [openstreetmap.org/fixthemap](https://www.openstreetmap.org/fixthemap). The licence rule works both ways, so don't copy from Waze into OSM either.

## Credits

This script is based on **[WME NLSC Overlay](https://github.com/lati0s/wme-nlsc-overlay)** by [lati0s](https://github.com/lati0s) and Waze Community Taiwan ([Greasy Fork](https://greasyfork.org/en/scripts/579472-wme-nlsc-overlay)). Their script overlays Taiwan's NLSC maps. The overall design follows theirs: the sidebar tab and controls, Layers menu sync, and how the overlay is placed between satellite imagery and the road layers. Several of those pieces were adapted from their code. Many thanks to them for working it out first and publishing it under MIT.

Portions adapted from WME NLSC Overlay, MIT License, Copyright (c) 2026 Waze Community Taiwan.

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the Open Database Licence.

## License

The script's code is [MIT](LICENSE). That covers only the code; the OSM map data stays under the ODbL.
