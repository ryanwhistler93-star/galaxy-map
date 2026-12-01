# Galaxy Map 3D (Foundry VTT v14)

Module id: `rw-galaxy-map`. Not to be confused with the HoloSuite "Galaxy Map" module (`galaxy-map`).

An Elite: Dangerous-style galaxy map scene. Close up it is fully 3D; as you zoom out the camera tilts until the map becomes a flat top-down chart.

## Install
**Recommended:** in Foundry go to *Add-on Modules → Install Module* and paste this manifest URL:

```
https://github.com/ryanwhistler93-star/galaxy-map/releases/latest/download/module.json
```

Foundry will then offer updates whenever a new release is published.

**Manual:** download `module.zip` from the [latest release](https://github.com/ryanwhistler93-star/galaxy-map/releases/latest) and unzip it so you have `Data/modules/rw-galaxy-map/module.json`.

### Upgrading from 0.5.x (module id `galaxy-map`)
Versions before 0.6.0 used the id `galaxy-map`, which belongs to a different package, so Foundry tried to "update" it to that one. To switch:
1. In *Add-on Modules*, uninstall **Galaxy Map** (your existing maps are stored in the scenes, not the module, so they are kept).
2. Install again with the manifest URL above, which now installs **Galaxy Map 3D**.
3. Enable **Galaxy Map 3D** in your world. When the GM loads the world, existing galaxy map scenes are carried over automatically.
Per-player options (label radius, background toggle, editor open) reset once.

Then:
1. Enable **Galaxy Map** in your world's Manage Modules.
2. Create (or pick) a Scene, then in the Scenes sidebar **right-click → Toggle Galaxy Map**. A sample sector is generated the first time.
3. Activate / view the scene as normal. Players see it when they view that scene.

### three.js
The module loads three.js from `lib/three.module.js` if present, otherwise from the jsDelivr CDN.
For offline games, download `three.module.js` (v0.170.0) from
https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js and save it as `rw-galaxy-map/lib/three.module.js`.

## Controls
- **W / A / S / D**: move forwards / left / backwards / right relative to the way the camera faces (hold **Shift** to move faster). Speed scales with zoom.
- Left-drag: pan · Right-drag: rotate / tilt. Keep dragging down to go below the galactic plane and look up at systems.
- Scroll: zoom (toward cursor). Zooming out flattens to a top-down chart (or bottom-up if you're below the plane). **Whole galaxy** resets the tilt.
- **Faction names** are written across their territory when you zoom out to the galaxy view, sized as large as possible while staying inside that faction's borders (wrapping onto 2–3 lines if that fits better). They update automatically when you paint, erase, rename or recolour a faction.
- **Background**: in the whole-galaxy view the scene's background image (or its thumbnail if it has none) fades in under the map. Each player can switch it on/off with the **Background** button (remembered per browser). GMs can line it up with **Edit map → Adjust background** (image path override, size %, east/west and north/south shift, opacity); these settings are saved with the map and included in exports.
- **Names** only appear near your cursor, so crowded areas stay readable; overlapping names are thinned out (nearest to the cursor wins). The hovered/selected point and the party's location are always labelled. Hold **Alt** to show every name. Change the radius in Configure Settings → Galaxy Map: label radius (per player).
- Click a star system or fast-travel point for its info panel.

## Star system maps
Every star system on the galaxy map has its own system map. Open it with **View system** in the system's info panel, or by **double-clicking** the system (a system with a linked scene still takes you to that scene; Alt+double-click just flies the camera there).

- **What you see:** the star (and any companion star), planets on animated orbits with procedurally painted surfaces, moons, rings, asteroid belts and the habitable zone. Orbits are drawn on a compressed scale so close-in and distant planets both fit on screen. Close up the view is 3D; zoomed out it becomes a top-down chart.
- **Details:** click a star, planet, belt or moon for its stats (orbit, year, day, diameter, gravity, atmosphere, temperature, water, moons, rings, notable feature, faction). Double-click, or **Follow**, to have the camera track a body.
- **Controls:** same as the galaxy (drag, right-drag, scroll, WASD). Toolbar: **Galaxy** (back), **Pause/Play**, **Speed**, **Habitable zone**, **Whole system**, and for the GM **Show players** (opens the same system for every player on the map).
- **Generation:** each system is generated from its id, so it looks the same for everyone without being saved. The star matches the colour and size of the system's dot on the galaxy map (red dots are red dwarfs, big warm dots can be red giants, and so on). Planet types follow the star's habitable zone and frost line: lava and toxic worlds close in, terrestrial, ocean and garden worlds in the habitable zone, gas and ice giants further out.
- **Points of interest:** space stations, shipyards, outposts, derelicts/wrecks, maws/jump points, beacons, fleets, anomalies, hidden caches or anything else. Each orbits the star (in AU) or a planet (in planet radii), or holds still, and can link to a journal or scene. Generated systems sometimes come with a station, a wreck or a maw already in place.
- **Maws on the galaxy network:** a point of interest of kind **Maw / jump point** can be connected to the galaxy map. In its Edit dialog choose **Create a new one at this system** (or pick an existing fast-travel point) and tick its **Jump routes** (nearest first). The maw then appears on the galaxy map as a fast-travel point with those routes, and can be linked further with Link routes like any other. Its panel lists its routes with **Jump** (your view) and, for the GM, **Jump party**; arriving at a maw that belongs to another system opens that system with the maw selected. On the galaxy map, a fast-travel point that belongs to a system has a **View system** button. Hiding a maw hides its fast-travel point; deleting a maw (or changing its kind) detaches it but leaves the fast-travel point and its routes on the galaxy map.
- **Moon orbits:** each moon's orbit distance, orbital period, inclination (tilt), start position and direction (retrograde) can be edited. A moon's or station's orbit line appears when you select it or its planet.
- **GM editing (Edit system):** **Add planet**, **Add belt**, **Add point of interest** (select a planet first to put it in orbit there), **Edit star** (name, class, companion), **Regenerate** (new seed, choose the star and planet count) and **Reset to default**. Each planet's panel has **Edit** (name, type, orbit, size, gravity, atmosphere, day, water, temperature, moons, rings, notable feature, linked scene, journal, notes), **Hide/Reveal** and **Delete**. Drag a journal or scene onto a planet to link it; linked planets get **Enter** and **Take party there**. Edited systems are saved with the map and included in exports.

## GM tools (toolbar at top)
The editing tools are tucked away behind **Edit map** (pen-and-ruler button). Click it to show them and **Close editor** to hide them again; the toolbar remembers which you last used. Faction/brush controls only appear while Paint or Erase is selected, and the level controls only while adding systems or fast-travel points.

- **Paint / Erase**: pick a faction and brush size, then drag to claim territory. Borders glow, and are strongest in the top-down view.
- **Faction + / pen**: create, rename, recolour or delete factions.
- **Add system / Add fast-travel**: click empty space to place one (name, colour, size, height, notes, journal, hidden).
- **Levels**: in Add system / Add fast-travel mode a glowing level grid and a ghost preview follow your cursor. Press **↑ / ↓** (or the chevrons in the toolbar) to move the placement level up or down. While placing, the view is locked to the top-down whole-galaxy chart (no zoom, pan, rotate or WASD); switching back to another tool returns you to where you were. Each level is 20 units (2 ly), from -12 to +12.
- **Generate galaxy** (dice): random map from a seed. Choose shape (spiral, elliptical, irregular clusters, ring), arm count, number of systems, fast-travel points and factions, and vertical spread in levels. Same seed + settings = same galaxy. Replaces the current map.
- **Scatter systems** (wand): drag a box over part of the map, then enter how many systems to add and the lowest/highest level. They get random names and star colours, are spread out so they don't overlap existing systems or fast-travel points, and can be hidden from players. **Undo last scatter** removes the most recent batch.
- **Link routes**: click one fast-travel point then another to toggle a jump route between them.
- **Shift-drag** a point to move it. **Drag a Journal** from the sidebar onto a point to link it.
- **Info panel**: Edit, Hide/Reveal, Delete, *Party here*, and for fast-travel points a list of linked destinations:
  - eye: jump your own view there
  - rocket: move the party marker and jump everyone's view (warp effect)
- **Export / Import**: save the whole map (systems, fast-travel routes, factions, territory, galaxy shape, party location) as a `.json` file, or load one, replacing the current map. Also available by right-clicking a scene in the Scenes sidebar; importing into a normal scene turns it into a galaxy map. Journal and scene links only work in the world they were made in; scene links that don't exist in the new world are removed on import.
- **Show players my view**: pushes your camera to every player on the map.

## Linked scenes (system & station maps)
- Give any star system or fast-travel point a **Linked scene** in its Edit dialog, or drag a Scene from the sidebar onto the point. Linked points show an orange ▾ after their name.
- Info panel: **Enter** views the scene yourself; **Take party there** (GM) activates it for everyone and moves the party marker.
- **Double-click** a linked point: the GM takes the party there, players view it (if they have permission). **Alt+double-click** just flies the camera.
- Everyone sees a zoom-in and flash before the scene changes.
- **Shift+G** returns to the galaxy map from any linked scene (GM: for everyone). Rebind it in Configure Controls.

Distances: each map can set its own scale with `galaxy.lyPerUnit` in the JSON (light years per world unit). Without it, 10 units = 1 ly.

Hidden points and routes to hidden points are invisible to players.

## Macro API
```js
const gm = game.modules.get("rw-galaxy-map").api;
gm.toggle();                         // toggle current scene
const json = gm.exportData();        // map data as an object
await gm.importData(json);           // load map data (object)
gm.exportFile();                     // download .json
gm.importFile();                     // pick a .json to load
await gm.resetSampleData();          // regenerate the demo sector
await gm.generate({ seed: "grudge", shape: "spiral", arms: 3, systems: 120, gates: 12, factions: 5, spread: 3 });
gm.returnToGalaxy();                 // back to the galaxy map (handy as a hotbar macro)
```

## Releasing a new version (maintainers)
1. Update `version` in `module.json` and commit.
2. On GitHub open **Actions → Release → Run workflow** (leave the version blank to use module.json's), *or* push a tag: `git tag v0.5.4 && git push origin v0.5.4`.
3. The **Release** GitHub Action builds `module.zip`, stamps the version and download link into `module.json`, and publishes both on a GitHub release. Foundry picks up the update from the manifest URL.
