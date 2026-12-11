# Roadmap

Atlas Galacticus is in development. This is the public plan through 1.0. It does not promise dates; the order and details of unreleased work can change as the work proceeds.

Current version: [v0.8.2](CHANGELOG.md) (December 11, 2026, America/Chicago). Seeded spiral-galaxy generation, the Diffuse ISM / Galactic Cirrus haze, level soundscapes, smarter labels on smaller screens, a People tab for factions, orgs, and characters, secrets and a Player view, faction territory, and now faction emblems, goals and standing, attitudes, era filtering, handout cards, and crew that move with your ship are in place, built on the Sea of Souls natural galaxy. Low quality is now the old Medium look.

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

## Next — Void rework and more Sea of Souls objects

Aether voids drawn as soft gradients rather than rings, with single-star voids sized from the star, a clearer rule for which objects can carry a void, and storm tracks on the Currents layer. The 22 remaining Sea of Souls objects arrive with a faster way to draw many objects, so the map stays smooth on older iPads.

## After that — High-quality visuals

A richer look for the High quality setting.

## Then — Calendar

An in-world calendar, using the date room that saves already keep.

Later, not a dated promise: a clue bank, saved views, and a local relationship graph.

## 0.9 — Equipment, vehicles, and inventory

Equipment, vehicles, and inventory, with a character paper doll, building on the ship and fleet objects already in the atlas.

## 1.0 — Polish

Polish, performance, and stability. The aim is a solid, readable atlas for writers, game masters, and players — not a larger change in scope.

For 1.0, Atlas Galacticus is not a game engine, not a manuscript tool, not a virtual tabletop, not astrophysically exact, and not a cloud service (sharing means exporting files). Political, social, and economic simulation waits until after 1.0.

## Someday (after 1.0)

A short list of ideas for later, not a schedule:

- Political, social, and economic simulation, including resources, trade, and an economic heat-map
- Full 3D surfaces, cities, and ships
- Other galaxy shapes, such as elliptical and irregular
- A live shared player view
- A mods system to swap out the SWOLEQuest setting
