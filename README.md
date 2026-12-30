# Slabcarver — Retro FPS Level Builder

![Slabcarver cover](images/cover_630x500.png)

**Paint retro PS1-style FPS levels on a grid inside Godot 4.**

Slabcarver is a pure GDScript editor add-on for Godot 4. Paint rooms on a grid right inside the Godot editor and Slabcarver automatically builds floors, solid walls, ceilings, keyed doors, multi-storey stairs and ramps, PS1-style retro shaders, collision, navigation mesh, and a one-click first-person walk test.

## [Buy on itch.io](https://zlatko69.itch.io/slabcarver)

This repository is a product showcase. The full add-on (and a free evaluation demo) is available on itch.io.

## Demo

![Slabcarver grid painting demo](images/demo_painting.gif)

![Slabcarver first-person walk test demo](images/demo_walk_test.gif)

## Features

- **Grid painting:** Paint and erase floor cells per storey with automatic floor, solid wall, and ceiling generation.
- **Solid walls & keyed doors:** Configurable wall thickness, corner pillars, door frames, and doors locked by Key ID with matching key pickups and in-editor door previews.
- **Multi-storey layouts:** Add stairs and ramps in four directions across multiple storeys, with a toggle to hide storeys above while editing.
- **PS1-style retro look:** Toggleable vertex snap and jitter, affine texture warp, nearest filtering, distance fog, ordered dithering, and color levels.
- **3 procedural texture themes:** Bunker, Crypt, and Reactor — generated entirely in code with no external image files.
- **Collision, NavMesh & Check Level:** Configurable collision layers, navigation mesh baking, and a level checker that highlights missing player starts, holes, unmatched keys/doors, and unreachable areas.
- **One-click Walk Test & Bake Scene:** Walk through your level in first person right from the editor, then bake a standalone `.tscn` scene that runs without the add-on.
- **Pure GDScript:** No C#, no GDExtension, no external tools, with full Godot editor undo/redo.

## Screenshots

### Grid Room Painting

![Slabcarver room painting](images/01_paint_rooms.png)

### Multi-Storey & Stairs

![Slabcarver storeys and stairs](images/02_storeys_and_stairs.png)

### Retro PS1 Material Toggle

![Slabcarver retro toggle](images/03_retro_on_off.png)

### First-Person Walk Test

![Slabcarver walk test](images/04_walk_test.png)

## Compatibility

Godot 4.7 (developed and tested on Godot 4.7.2 stable). Works with Compatibility, Forward+, and Mobile renderers.

**[Buy on itch.io](https://zlatko69.itch.io/slabcarver)**

---

Created by Zlatko Chulev - Zekir.

© 2026 Zlatko Chulev - Zekir. All rights reserved.
