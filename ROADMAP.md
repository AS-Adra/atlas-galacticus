# Roadmap

Atlas Galacticus is in development. This is the public plan through 1.0. It does not promise dates; the order and details of unreleased work can change as the work proceeds.

Current version: [v0.8.3b](CHANGELOG.md) (December 25, 2026, America/Chicago). Seeded spiral-galaxy generation, the Diffuse ISM / Galactic Cirrus haze, level soundscapes, smarter labels on smaller screens, a People tab for factions, orgs, and characters, secrets and a Player view, faction territory, faction emblems, goals and standing, attitudes, era filtering, handout cards, crew that move with your ship, and now soft gradient voids, storm tracks, and the 22 remaining Sea of Souls objects are in place, built on the Sea of Souls natural galaxy. Low quality is the old Medium look.

Live app: https://as-adra.github.io/atlas-galacticus/

## 0.7 — Generation (shipped November 27, 2026)

Seeded spiral-galaxy generation is in: the same seed always gives the same galaxy. On first visit, and anytime from Tools → New / Switch Galaxy…, you can open the Sea of Souls, generate a new spiral galaxy, or load an existing one from JSON. Generated galaxies vary in arm count, bar, rotation, and warp. Fill Random Detail, under Tools, adds placeholder objects that stay clearly marked until you edit them into canon.

This version also added a **Diffuse ISM / Galactic Cirrus** haze between the arms — dim baryonic dust and scattered starlight. Aether itself is invisible, so this layer is not an aether overlay. You can toggle the haze under Advanced; it hides in System view. Animated 3D aether streams hug the disk and flow around stellar voids, with sparkle on Medium and High quality only. The default Currents preset uses streamlines as the main direction cue; current arrows are off by default, but you can still turn them on under Advanced.

Level soundscapes — galaxy, system, and surface themes — crossfade as you navigate. Sound still starts muted, with music off.

Spiral galaxies only for now.

## 0.7.1 — Smarter labels (shipped December 2, 2026)

On screens smaller than full HD, the map shows name labels for what is nearest the camera first. The Well of Souls, the satellite galaxies, the supernova remnants, and your selected object always keep their labels, and labels fade in and out smoothly so they do not flicker. Full-HD desktop windows still show every label.

## 0.8.0 — Factions, groups, and characters (shipped December 2, 2026)

A People tab holds factions, organizations and groups, and characters, each with descriptions and relationships — allies, rivals, war, members, leaders, kin, and so on. Characters have generated portraits, with an optional small picture upload. New factions are picked from presets or started blank; the Sea of Souls stays factionless until you add one. Existing saves upgrade automatically, and a backup of the old save is kept in this browser.

## 0.8.1 — Secrets, Player view, and territory (shipped December 2, 2026)

Factions, orgs, characters, and relationships can each be Hidden, Rumor, or Known, with a public alias and rumor text for rumors. A GM / Player toggle in People shows exactly what players see, and Tools has a "Player copy (.json)" with no secrets in it. People also gains tags and a Filter sheet, relationship chips grouped by type, and a collapsed GM only section on characters. A place's Lore tab shows who is Present Here, Focus on Map jumps to a faction's capital (or its nearest owned place), and a printable dossier shows what players know. On the map, the Politics layer draws faction territory as one combined halo and outline, hidden factions stay out of Player view, rumored ones appear faded, and capital places carry a "Capital of…" or "Seat of…" title.

## 0.8.2 — Emblems, goals, standing, and handouts (shipped December 11, 2026)

Faction emblems appear at owned places on the map. Factions gain goals with clocks, a tier, and a standing from Hostile to Allied, with status marks (wanted, grudge, truce, talks, patron) that can each be kept secret. An Attitude relationship records how one faction or character regards another. Eras can be set on every kind of record and filter the map and People lists. A Dossier button makes a printable handout card of what players know. Crew move with their ship, and GM-only two-hop hints point to connections one step away. Low quality now looks like the old Medium. Aether voids use the latest Sea of Souls sizes, and the Help text now says plainly what the map draws.

## 0.8.3a — Voids, more Sea of Souls objects, and a smoother map (shipped December 12, 2026)

The map is brought up to the latest Sea of Souls data. Aether voids are drawn as soft gradients rather than rings, single-star voids are sized from the star, and a clearer rule says which objects can carry a void. Storm tracks appear on the Currents layer. The 22 remaining Sea of Souls objects have arrived, and existing objects are grouped together when drawn so the map stays smooth on older iPads. Next, the Low quality limit is measured again and reviewed before later visual work builds on it.

The 0–5 faction power scale is called **Clout**. It stays separate from standing (Hostile to Allied) and from the size scales used for characters and property.

## 0.8.3a.1 — Start screen, Settings, and calmer labels (shipped December 16, 2026)

A start screen with Continue, New Atlas, and Import, a Menu, and one 8-step guided tour. A Settings panel puts Graphics first and adds a volume slider, with the default volume lowered to 60% of the old level, plus a silent-switch option on iPad and iPhone (on iPad, Control Center Silent Mode may not mute app audio). Muting now fades instead of cutting sharply. A Hide interface button gives a clean view of the map and comes back when you move near the top-right corner. Labels are calmer in crowded areas, with a Few / Normal / All density choice and thin leader lines for labels that sit farther from their objects. Objects are easier to tap when zoomed far out, and on touch a "Which one?" list appears when a tap could mean either of two close objects. Controls have clearer names and tooltips, and touch targets stay at least 44 px.

## 0.8.3b — Procedural landmarks and editors

Generated civilization landmarks in six styles: obelisk, ringed cathedral, ziggurat, crescent, cage, and rib spire. Each is built from simple shapes and a shared set of surface details, with a touch of faction colour. The same seed always gives the same landmark. Far away, a landmark shows as its faction's emblem; up close, it shows as the full model.

Every generated part — such as an emblem, a style, or a colour — can be rerolled, edited, or locked on its own, and your choices are kept when the rest is generated again. Faction, station, and celestial-object editors use this. Generated names, traits, motifs, and voices stay marked as placeholders until they are accepted.

This version also sets the file format for Compendiums, so later versions can share single entries and packs.

A quick-settings carousel sits as a collapsed button below the compass and expands into a swipeable bar with preset sections and individual toggles. Making a manual change switches it to "Custom", and your settings are remembered. A compass on/off switch in Settings and the quick-settings carousel lets you hide the top bearing band in galaxy view.

## 0.8.4 — High-quality visuals, reactive audio, and Compendiums

A richer look for the High quality setting. Sound reacts to the view, such as zoom and the mood of the scene, with faction voices in a shared musical key. An in-app music generator lets you create, hear, and change faction motifs, voices, modes, and soundscape recipes, rerolling, editing, or locking each part. Music is saved as small recipes, not audio files. The Faction editor gains motif, voice, and mode controls.

Compendium v1 lets you export and import single factions, celestial objects, stations, vehicles, and audio recipes, and gather them into named Compendium packs. Compendium exports are private by default, and a Player-safe copy leaves out secrets. A vehicle editor for ships is planned here or, if its design is not ready, with the ship objects in 0.9.

Procedural visuals expand in this release: **generated stations** (orbital rings, truss shipyards, citadel hubs, and relays) first, then **generated celestial bodies** (rocky, gas giant, ice, volcanic, and ringed worlds), carrying their look consistently into Player-safe copies without exposing hidden seeds. **Procedural nebula filaments** are also planned here and will automatically slip to 0.9 if Compendium v1 or reactive audio needs the room.

## 0.8.5 — Calendar

An in-world calendar, using the date space that saves already keep. It uses the Galactic Standard Calendar: days of 24 hours and years of 365.25 days, counted from year 0, with earlier years shown as BP. Slipspace time-debt is shown as a trip detail. A Deep-Time index and a way to scrub through eras and dates help with long timelines, and dates can say how precise they are, so deep or secret dates are never shown as more exact than they are. A Hidden record's date is never shown to players. Local calendars come later.

## 0.9 — People and a light RPG / VTT layer

Atlas also works as a light virtual tabletop while writing: light combat, turns, dice, characters, possessions, vendors, and property, building on the ship and fleet objects already in the atlas.

- Equipment and an 8-slot character paper doll
- A character tracker with level, class, role, size, attributes, and vitals
- A light combat tracker with initiative, turns, dice rolls, and conditions
- Possessions, and vendors placed on places and factions, whose prices follow standing
- Property such as ships, bases, and holdings
- A local relationship graph and a light session log
- Character editors that can reroll, edit, or lock a name, portrait, traits, voice, stats, and starting gear
- Compendium v2, adding characters, items, vendors, and property, with the same private-by-default and Player-safe rules

Full character-build trees, feat systems, and tactical grids stay out of Atlas.

0.9 also adds a **Photo / Space Art mode** from the Main Menu, hiding the interface with optional labels and capture-time bloom, colour grading, vignette, and depth of field. A 0.9.x follow-up adds super-resolution screenshot export (up to about 4K on iPad), and a free camera in photo mode is tentatively planned after 0.9.

Travel and cinematic visuals planned for 0.9:

- Cinematic travel package (shipping together; may slip to 0.9.x as a set): a route-follow fly-by camera for cinematic flythroughs, short lore-matched FTL transitions for Slip Space, Ghost Gates, and Wyrmways (respecting reduced motion, with a simple fade on Low), and a director playback mode that chains fly-bys, transitions, and title cards
- Glowing route pulses along trade, gate, and wyrmway lines
- Arrival title cards when entering a system
- Smooth fades between galaxy, sector, and system views
- Black-hole gravitational lensing on High graphics

Procedural visuals in 0.9 add **generated ships** (scouts, freighters, cruisers, carriers, and flagships) alongside property and fleet objects, plus **visual star-system layouts** (log-compressed orbits, asteroid belts, moons, and habitable-zone bands; deeper astrophysical orbital tuning slips to 1.0.x if 0.9 runs tight).

## 1.0 — Polish and an offline build

Polish, performance, and stability, plus a clue bank and saved views. Performance is checked on a physical iPad so the quality settings rest on measured numbers. A self-contained offline copy of the atlas starts without a network connection. The aim is a solid, readable atlas for writers, game masters, and players.

For 1.0, Atlas Galacticus is not a full game engine, not a manuscript tool, not a full virtual tabletop (it has a light tabletop layer for characters, combat tracking, dice, possessions, vendors, and property), not astrophysically exact, and not a cloud service (sharing means exporting files). Political, social, and economic simulation waits until after 1.0.

## Post-1.0 — Daggerfall-scale expansion (someday)

A short list of ideas for later, not a schedule:

- Star system interiors generated on demand
- Many small background objects spread across regions
- Music that adapts to the mood of a scene and always plays the same way for the same place
- Political, social, and economic simulation, including resources, trade, and an economic heat-map
- Full 3D surfaces, cities, and ships
- Other galaxy shapes, such as elliptical and irregular
- A live shared player view
- Local calendars
- A mods system to swap out the SWOLEQuest setting
