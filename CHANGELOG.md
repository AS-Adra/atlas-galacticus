# Changelog

distribution changelog

This file records user-visible changes to Atlas Galacticus, newest first. The project is in development and is not a finished product.

The format follows [Keep a Changelog](https://keepachangelog.com/).

Current version: v0.8.3b, December 25, 2026 (America/Chicago).

Live app: https://as-adra.github.io/atlas-galacticus/

## [0.8.3b] — December 25, 2026 (America/Chicago)

Procedural landmarks and editors, a quick-settings carousel, a collapsible Context Panel, and a cleaner start screen and menu.

### Added

- Generated civilization landmarks in six styles: obelisk, ringed cathedral, ziggurat, crescent, cage, and rib spire. The same seed always gives the same landmark. Far away, a landmark shows as its faction's emblem; up close, it shows as the full model.
- A generator sheet for landmarks, factions, stations, and celestial objects. Each generated part, such as a name, style, or colour, can be rerolled, edited, or locked on its own, and locked choices are kept when the rest is generated again. Generated names and traits stay marked as placeholders until you accept them. A megastructure can be turned into a generated landmark with "Make landmark".
- A quick-settings carousel: a small button below the compass opens a swipeable bar with Layers, Labels, Compass, and Graphics sections. The Layers section offers the layer presets, the main layer switches, and a "More layers" row with 7 switches: Labels, Territories, Routes, Grid, Aether map, Flow lines, and Stalks. Changing a layer by hand switches the preset to "Custom".
- The Stalks switch, which turns the height lines from objects down to the galactic plane on or off, is back in "More layers".
- A compass on/off switch in Settings and in the quick-settings carousel hides the top bearing band in galaxy view.
- A collapsible Context Panel in the bottom-left corner shows the legend for the current view, such as the Aether current chart or faction territories.
- Satellite galaxies open into their own interior view, with count badges that show how many objects are inside a satellite.
- An About dialog, opened from the start screen or the Menu, describes the atlas and its credits.
- New Atlas now asks before it replaces an atlas that is autosaved on this device.

### Changed

- The menu, start screen, browser title, and Player copy use the name of the atlas you have loaded.
- The bottom-left Map Overlays panel is retired; its layer switches now live in the quick-settings carousel.
- The start screen hides the map controls behind it, and small footer text was cleaned up.
- The compass mark is easier to read, with thicker ticks and a larger north marker.
- Existing saves still load, and settings such as volume, label density, and the compass choice are kept on this device.

## [0.8.3a.1] — December 16, 2026 (America/Chicago)

A usability update: a start screen and menu, one guided tour, a Settings panel with quieter sound, a way to hide the interface, calmer labels, and easier tapping when zoomed far out.

### Added

- A start screen greets you with Continue (when you have a saved atlas), New Atlas, and Import / Load file, plus Settings, How to Play, and Credits. Sound starts only after you press one of the start buttons. You can choose to skip this screen on start-up.
- A Menu button in the top bar, or Esc on a keyboard, opens a menu with Back to the atlas, Settings, How to Play, Replay tour, Hide interface, Save backup file, Credits, and Main menu.
- One 8-step tour replaces the earlier tour and tips. It points out the legend, moving around, Graphics, Map Overlays, Enter System, the Atlas panel, hiding the interface, and GM view. You can skip it at any time and replay it from the Menu, More, or Settings.
- A Settings panel gathers Graphics, Map labels, Audio, and Controls and start-up in one place. A Graphics chip in the top bar opens it directly.
- A volume slider in Settings. The default volume is now 60% of the previous level.
- On iPad and iPhone, a "Play sound with silent switch on" switch in Settings, off by default. Off follows your device silent switch. On iPad, Control Center Silent Mode may not mute app audio; use the Sound button or volume buttons instead.
- A Hide interface button (the eye at the right of the top bar), or the H key, gives a clean view of the map. On a computer, move the cursor near the top-right corner to bring the eye back. On iPad, tap near the top-right corner and the eye appears for a few seconds.
- A Label density choice in Settings: Few, Normal, or All. Normal is the default.
- Thin leader lines connect a label to its object when the label has to sit farther away in a crowded spot.
- On touch screens, when a tap could mean either of two objects close together, a "Which one?" list lets you pick the one you meant.
- A How to Play page explains mouse, keyboard, and touch controls and how to enter System View. A Credits page lists the three.js library and its licence.
- If the graphics stop working, a notice says so and offers a Reload button. Your atlas is saved first.

### Changed

- Muting and unmuting now fade the sound over a short moment instead of cutting it sharply.
- Crowded areas are less cluttered: on Normal, minor labels stay hidden until you zoom in, and labels keep a little more space between them. Few shows fewer labels still. All shows labels as before.
- Zoomed far out, objects are easier to tap or click, because the tap area around small objects is a little larger.
- On iPad, tapping an object opens the Atlas panel so its card, with Enter System, is visible.
- Buttons and controls are named more clearly, with short tooltips, such as Select, Tilted, Top-down, Galactic core, GM view, Player view, More, and Enter System. Less common choices sit under More.
- Touch targets are at least 44 px. On touch devices, the interface always starts shown after a reload.
- Existing saves still load, and settings such as volume and label density are kept on this device.

## [0.8.3a] — December 12, 2026 (America/Chicago)

The map is brought up to the latest Sea of Souls data, with 22 more objects, soft gradient voids, storm tracks, and a smoother map on older iPads.

### Added

- 22 more Sea of Souls objects: twelve beacon stars, Calder's Drain, and nine features that sit inside the three satellite galaxies. Open a satellite to see the features inside it. They do not clutter the galaxy map.
- Four projected storm tracks are drawn on the Currents layer as slow, glowing ribbons. A new Storm Tracks switch under Map Overlays turns them on or off. They are drawn for reference only: you cannot select them yet, and they do not change travel.
- A new Help topic for Storm Tracks, and matching entries in the glossary, the legend, and the map symbols.

### Changed

- Aether voids are now drawn as soft, dark gradients that fade out, with a faint glow at the edge, instead of rings and spheres. The tint shows what kind of void it is, such as a starburst core, an OB association, a star cluster, a compact object, or a single star. A void that would be too small to see keeps a small minimum size on screen, and its true size shows once you zoom in far enough.
- A single star's void is now sized from how bright the star is, so a hot, luminous star has a larger void than a dim one. Cluster voids that have no size set use a few light-years.
- Starburst cores and compact objects now carry voids too, so more places on the map have them. Five of the starburst regions are tagged as OB-association cores, with smaller voids than the three true starburst cores. The Inspector shows the kind of void next to its size.
- The Help text, glossary, and legend for voids now describe the gradient the map draws.
- The map draws its stars, nebulae, clusters, rifts, hazards, and satellites in far fewer separate pieces, so it runs smoother on older iPads. The Low quality setting is unchanged.
- Atlases you saved earlier get the 22 new objects once, and a backup copy is kept in this browser. Anything you edited or deleted is left alone.
- Existing saves still load and upgrade automatically.

## [0.8.2] — December 11, 2026 (America/Chicago)

Faction goals and standing, attitudes, emblems on the map, era filtering, handout cards, and a more honest way of showing aether voids.

### Added

- Faction emblems appear on the map at the places a faction owns. They fade out as you zoom in.
- Factions can have goals with clocks, a tier from 0 to 5, and a standing from Hostile through Wary, Neutral, and Friendly to Allied. A faction's public standing can differ from the one the GM sees. Status marks show at a glance whether a faction is wanted, holds a grudge, has a truce, is in talks, or is a patron. Each mark can be kept secret on its own, and the Player view shows only what players know.
- An Attitude relationship records how one faction or character regards another, from −2 to +2.
- Eras can now be set on factions, organizations, characters, relationships, places, and routes. The era filter hides or dims anything outside the era you pick. Deleting an era clears it from everything that used it.
- A Handout card button in the Dossier makes a printable card, dark or light, that you can save as an image or print. It shows only what players know.
- A faction can be marked as your crew. Crew travel with your ship, and "Move here" moves the ship and its crew together. Records show who is aboard.
- GM-only two-hop hints suggest connections that are one step removed. They never appear in the Player view.
- Saves now keep room for in-world dates, ready for a later calendar. There are no date controls yet.

### Changed

- The Low quality setting now looks like what Medium used to. The older, lighter look can still be chosen by adding `?gfx=legacylow` to the address.
- Aether voids now use the latest Sea of Souls sizes, which are a few light-years across rather than thousands. Atlases you saved earlier are updated once: only void sizes you have not edited are changed, and a backup copy is kept in this browser. Void sizes can now include decimals.
- The Help text, glossary, and legend for stellar voids now describe voids as fading gradients that need something to sustain them. The map still draws each void as a ring or sphere that marks its approximate extent.
- A Player copy now leaves out any extra fields the app does not recognize, so nothing hidden can slip into a shared file.
- Existing saves still load and upgrade automatically.

## [0.8.1] — December 2, 2026 (America/Chicago)

Secrets, a Player view, and faction territory on the map.

### Added

- You can mark factions, organizations, characters, and relationships as Hidden, Rumor, or Known. A rumor can have a public alias and a short rumor text. A GM / Player toggle in People shows exactly what players would see.
- Every record has an eye control and Hidden / Rumor / Known buttons. Changing a record to Hidden or Rumor offers a short Undo. Characters have a collapsed GM only section for wants, fears, leverage, secrets, voice, what they know, and notes. None of it shows in Player view.
- Tags (up to 8 per record) and a Filter sheet help you narrow the People lists by faction, org, place, tag, role, or visibility. Relationship chips are now grouped by type.
- Present Here, on a place's Lore tab, lists the characters and orgs there. Focus on Map jumps to a character's location, an org's base, or a faction's capital — or to the nearest place the faction owns.
- A Dossier overlay shows what players know about a record and prints cleanly. Tools has "Player copy (.json)" so you can share a file with no secrets in it.
- Capital places show a "Capital of…" or "Seat of…" line under their name on the map.

### Changed

- The Politics layer now draws faction territory as one combined halo and outline. Hidden factions do not appear in Player view; rumored ones appear faded.
- In Player view, a place's GM Only box (secret flag and GM notes) is removed from the page rather than only hidden.
- Existing saves still load and upgrade automatically, and a backup of the old save is kept in this browser.

## [0.8.0] — December 2, 2026 (America/Chicago)

A People tab for factions, organizations, and characters. Map territory visuals — faction halos, emblems, and titles — are coming next.

### Added

- A new People tab with Factions, Orgs, and Characters. Each has a description, and you can record relationships between them — allies, rivals, war, members, leaders, kin, and so on.
- Generated portraits for characters, with an optional small picture upload if you want to use your own.
- When you add a faction, you can start from a preset or a blank one. The Sea of Souls is still factionless until you add one.

### Changed

- Existing saves and exported files still load. They upgrade automatically, and a backup of the old save is kept in this browser.

## [0.7.1] — December 2, 2026 (America/Chicago)

Smarter name labels on smaller screens.

### Changed

- On screens smaller than full HD, such as an iPad, the map now shows name labels for the objects nearest the camera first, instead of every label at once. The smaller the screen, the fewer labels show at a time. Zoom in or move around and the labels for what is close fade in.
- The Well of Souls, the satellite galaxies, the supernova remnants, and the object you have selected always keep their labels, whatever the screen size.
- Labels fade in and out smoothly, so they no longer pop on and off as you orbit or zoom.
- Full-HD desktop windows are unchanged: every label still shows. Resize the window and the label count adjusts.

## [0.7] — November 27, 2026 (America/Chicago)

Seeded spiral-galaxy generation, Diffuse ISM / Galactic Cirrus haze, aether streams, and level soundscapes.

### Added

- Seeded spiral-galaxy generation: the same seed always gives the same galaxy. On first visit, and anytime from Tools → New / Switch Galaxy…, you can open the Sea of Souls, generate a new spiral galaxy, or load an existing one from JSON. Generated galaxies vary in arm count, bar, rotation, and warp.
- Fill Random Detail, under Tools, adds placeholder objects that stay clearly marked until you edit them into canon. Landmarks created by generation are marked the same way.
- A Diffuse ISM / Galactic Cirrus haze between the arms — dim baryonic dust and scattered starlight. Aether itself is invisible, so this is not an aether overlay. You can toggle the haze under Advanced; it hides in System view.
- Animated 3D aether streams that hug the disk and flow around stellar voids, with sparkle on Medium and High quality only.
- Level soundscapes: galaxy, system, and surface themes that crossfade as you navigate. Sound still starts muted, with music off.

### Changed

- The default Currents preset now uses streamlines as the main direction cue. Current arrows are off by default, but you can still turn them on under Advanced.

## [0.6.7] — November 27, 2026 (America/Chicago)

The last 0.6.x update. Camera controls, tappable aether rings, and a retune of the default plumes and eddies.

### Added

- Homeworld-style focus: the camera eases to a selected object and stays on it while you orbit or zoom. Middle-click or double-tap an object to focus it, or use the Focus button in the selection panel. Panning or choosing a camera preset (3D, TOP, or CORE) releases the lock. CORE still flies to the Well of Souls.
- A Focus button that lights up amber while the lock is on, with a nearby tip that explains the camera. Action buttons in the selection panel are larger and easier to tap.
- You can orbit below the galactic plane. The camera stops a few degrees short of straight up or straight down, so the view never flips.
- Selected aether rings get a thin amber outline. When you are zoomed out, the smallest rings stay larger and brighter so they are easier to see and tap.

### Changed

- The mouse wheel and a pinch zoom toward the pointer (or the point between your fingers), not the centre of the screen.
- Default heat plumes and eddy sizes were retuned to match the Sea of Souls catalogue. An existing save keeps its current nodes; Reset Atlas loads the new defaults.
- Travel times on the default aether field shifted. Many Trade Wind routes are faster — for example, the Well of Souls to the Pale Shroud is about 29% shorter, and the Well to the Western Alpha Compression Plume is about 30% shorter. A few routes are slightly slower; the Well to the Ashen Cauldron is about 9% longer.

### Fixed

- A pinch or drag that starts on a name label now moves the map. A single tap on a label still selects the object; a double-tap focuses it.

## [0.6.6] — November 26, 2026 (America/Chicago)

The published Sea of Souls natural baseline, and the starting point for later 0.7 work.

### Added

- Six new object kinds: supermassive black hole, cluster, rift, hazard, satellite, and remnant.
- Two new remnants, the Ashen Cauldron and the Pale Shroud, with no stellar voids. Only the Pyre of Vael has a void. The default atlas now has 48 natural landmarks.
- Three more default heat plumes. The Rim Stream is now a full 360° belt around the galaxy — a little faster in the south than in the north — instead of a single point on the rim. There are 16 default flow nodes (six eddies, eight plumes, and two streams).

### Changed

- Saved coordinates use +Y as north (it was south). Existing saves are upgraded once when you open them. A save from this version opened in an older build would appear mirrored north–south.
- Help covers the new object kinds, the Rim Stream belt, and the remnants.
- Low quality mode is faster on older iPads.

### Removed

- The old single-point Rim Stream node. Its effect is now the baked 360° belt.

## [0.6.5] — November 26, 2026 (America/Chicago)

### Changed

- The placeholder galaxy is replaced by the Sea of Souls natural baseline: a 125,000 light-year disk, a 44,000 light-year central bar, eight spiral arms with a vertical warp, and 46 factionless natural landmarks. Those include clusters, nebulae, star-forming nurseries, the Pyre of Vael, dark rifts, exotic hazards, and three satellite galaxies (Morvados, Salyrion, and Nirelis). There are no default routes or factions yet.
- The aether field follows Sea of Souls circulation: the cold rim is the fast, stable highway, and the hot core is slow and turbulent.
- The camera and edit range reach the satellite galaxies and high halo clusters.
- If your browser already has a saved atlas, that save is kept until you choose Reset Atlas.

## [0.6.4] — November 26, 2026 (America/Chicago)

### Added

- A sound-check mode at `?audiodebug=1`, with on-screen controls to confirm whether sound is running.

### Changed

- The mute control is a clear **Sound off** / **Sound on** button. Tapping **Music** also turns sound on, so music actually plays.
- A one-time “Tap for sound” reminder appears if sound is still off after the first tap.
- Sound unlock on iPad Safari is more reliable, including when the silent switch is on.

### Fixed

- Sound that did not play in Safari on a 2017 iPad.

While sound is on, iPadOS may show the page in Now Playing or pause other music apps.

## [0.6.3] — November 25, 2026 (America/Chicago)

### Added

- In-app procedural sound, with **Muted** and **Music** controls in the header. Sound starts muted, with music off, and unlocks on the first tap or click. Sound preferences stay on this device and are not included in an atlas export.

## [0.6.2] — November 25, 2026 (America/Chicago)

### Added

- In-app Help: a Help button in the header opens a searchable drawer of topics, layer explainers, touch gestures, and a glossary. Contextual ? buttons open short tips. A five-step first-run tour starts once; add `?notour=1` to the URL to skip it. Help preferences stay on this device.

### Changed

- On narrower or touch layouts, opening Help closes the other drawers so only one panel is open at a time.

## [0.6.1] — November 25, 2026 (America/Chicago)

### Added

- Four layer presets: Currents (the default aether weather chart), Astrolabe, Politics, and Handout.
- A Tools overflow menu, clearer type, and an Orbits toggle in System view.

### Changed

- Fresh loads, and the first load after an older “all overlays on” save, use the Currents preset so the aether chart is readable. If you have already changed overlays on this device, those choices are kept.
- The layout sits below the header, compass, and breadcrumbs, so panels no longer cover the header on iPad. On narrower or touch layouts, the Atlas drawer and Map Overlays open one at a time.
- The UI uses system fonts. Low quality and touch modes drop the heavier backdrop blur.

### Fixed

- Galaxy layers, including the measure tool, no longer show through while a system is open.

## [0.6] — November 25, 2026 (America/Chicago)

### Added

- Lit placeholder 3D models in System view: a textured glowing star, globes with atmosphere (and sometimes clouds or rings), a cratered moon, a small fighter, and a flying-fortress stand-in for stations and megastructures. A planet’s look comes from its subtype, and the same object always looks the same.

### Changed

- Lighting is used in System view only. The galaxy map is still unlit, as in v0.5.

### Fixed

- Placeholder models are freed correctly when you leave a system, so memory does not keep growing as you open and close systems.

## [0.5] — November 25, 2026 (America/Chicago)

The recorded date is when copies of this build were archived; an earlier first-build date, if any, was not kept separately.

### Added

- A nested object tree: objects can contain children (sectors and clusters, planets, moons, stations, cities and sites, ships and fleets, alongside stars, rogue planets, megastructures, and nebulae). Double-click or choose Open system to enter an object’s System / Detail view, and climb back up with a breadcrumb trail.
- An optional 2D surface or site map can be attached to an object.

System view in this version still used simple unlit shapes. Lit placeholder models arrived in v0.6. Older saves still load and upgrade.

## [0.4] — date not recorded

### Added

- The aether current chart as the main map layer, read like a weather wind chart: arrows for heading and speed, colour for turbulence, and animated streaklines. The colour field can show speed, aether heat, or turbulence.
- Stellar voids around visible stars. Trade Wind travel crosses a void on sublight thrusters.
- Aether node types: jet stream, eddy, heat plume, and cold sink.
- Volumetric spiral arms (layered glowing gas, dust lanes, and star-forming knots) and a nebula place type.
- Quality settings: Low, Medium, and High (saved per device, not exported). Low is picked automatically on iPad and on weaker GPUs.
- Touch controls: one finger orbits, a two-finger pinch zooms, a two-finger drag pans, and a tap selects. The header and drawers are compacted for tablet screens.

### Changed

- Aether physics: the colder the aether, the faster it flows. The cold Rim Stream is the fast, stable highway (currents average about 10,000c); the hot Boiling Core is slow and violent. Circulation is counter-clockwise in the TOP view.
- Trade Wind travel time follows the current along the drawn route, with placeholder times that can be tuned (void crossing, and with / across / against the current). Turbulence slows the trip further.
- Faction territory and the aether chart are drawn as stacked translucent layers.

### Removed

- The old 12 K / 300 K / 2,000 K “regions of space” model and its 300 K wall penalty. That temperature curve is now only a ship-design reference for how warm matter is, not a map of space.

## [v2] — date not recorded

The writer and GM tools. Later notes sometimes called this stage 0.3; there was no separate 0.3 release.

### Added

- Autosave in the browser, undo / redo, and named snapshots.
- Lore fields on objects (notes, tags, and “appears in”), with search across names, lore, tags, and chapters.
- Labels with collision avoidance, plus a bearing and grid scale.
- PNG export and a chart-plate handout style.
- Factions, a GM view versus a player view (secrets and GM-only notes), and an eras / timeline slider.
- JSON export and import.

Older prototype saves still load in later versions.

## [Initial prototype] — date not recorded

### Added

- The first working 3D star map of the SWOLEQuest galaxy: a single-file Three.js scene with objects, routes, aether nodes, and overlays, with saves kept in the browser.

Writer and GM tools (autosave, undo, GM / player view, eras, and chart plates) arrived in v2. The early aether layer still used the “regions of space” model later replaced in v0.4.
