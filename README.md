# Voxel CubeKit

**Pixel-style voxel models for games, built in Blender by script, in mixed cube sizes.** Big cubes on the
flat parts, small ones on the curves, every number named, no lights, pick any single cube, stop-motion
animation, straight into the game. (The repository keeps its old name, `blender-cubekit`.)

![the example mug](examples/mug/renders/three_quarter.png)

## What it is

Voxel CubeKit makes **voxel** models (3D pixels), but not in one size: the Forge (`forge.py`) mixes a main cube,
half cubes and quarter cubes on one grid, and the games built with it fill flat stretches with even bigger cubes.
Mixed sizes are what make a cube model sit inside an old game's world instead of looking like a separate toy.

A way of making game models out of little cubes, like pixel art with depth, that came out of making
VR weapons, hands and props for an old-school shooter. Close up every edge is a step; from arm's
length it reads as pixels. Everything is built by a script from a settings file, so a model is a
set of named numbers and a shape recipe, not a pile of hand-moved vertices.

This repo is the **framework only**: the scripts, a Blender add-on with the buttons and keys, and
the write-ups on how it is done. The game models made with it live in their own project folders and
are not in here.

## What is inside

| File or folder | What it is |
| --- | --- |
| `cube_size.py` | **The** cube size for a project. Every model imports it; nothing else sets it. |
| `parts.py` | Shape tools: a cube belongs to a named part; fill a box, lay a tube, cut a hole. |
| `cubes.py` | Small shape helpers with no Blender in them (ragged edges and the like). |
| `atlas.py` | Merges neighbouring faces of one colour and writes every colour into one texture. |
| `bl.py` | The Blender side: objects, the unlit scene, stop-motion keys, rendering, and **pick mode** (every cube on its own). |
| `edit.py` | Cube editing on an editing copy: add, remove, recolour; works out which cubes are solid inside. |
| `carve_wear.py` | Carved wear: scratches, chipped edges and pits dug out of the surface with the smallest cubes (0.85 mm), not painted. Seeded, so a rerun gives the same carving. |
| `pick_mode.py` | Makes a `<model>_pick.blend` copy of any cube model where single cubes can be picked. |
| `forge_rebuild.py` | Builds a forge model's own objects again inside an existing `.blend` (hands, gloves and anything else in the file stay as they are), with a check picture of its pieces. |
| `gz_world.py` | Exporter for GZDoom: several cube models into one `.pk3`, the atlas as the skin. |
| `addon/` | The Blender add-on: the CubeKit sidebar tab and the **L** key. `make_addon_zip.py` builds it. |
| `dist/` | The add-on zip, ready to install. |
| `examples/mug/` | The smallest complete model, used by the tutorial. |
| `docs/` | [How it works](docs/HOW-IT-WORKS.md), [Tutorial](docs/TUTORIAL.md), [Buttons and keys](docs/HOTKEYS.md), [Roadmap](docs/ROADMAP.md). |
| `archive/` | Earlier versions of files, kept for the record. |

## Install the add-on

1. Download `blender_cubekit-<version>.zip` from [Releases](https://github.com/TefMeister/blender-cubekit/releases) (or from `dist/`; do not unzip it).
2. In Blender: **Edit > Preferences > Add-ons**, open the small arrow menu at the top right, choose
   **Install from Disk...**, pick the zip.
3. In the 3D view press **N**: there is now a **CubeKit** tab.

Blender 4.2 or newer. The zip carries its own copy of the scripts it needs, so it works on its own;
the full repo is only needed to build models.

## The keys

- **Tab** goes in and out of editing, with nothing picked.
- **In edit mode:** the **left mouse** is a picking brush, **Ctrl + wheel** sizes it, the **right
  mouse** held un-picks, **F** switches between whole cubes and single sides, **E** adds a cube,
  **Q** digs one out, **C** splits a side into 4 and then 16 squares for cracks, wear and fine lines,
  **Shift + C** joins it back, **R** puts the whole model in view, **B** switches the build brush
  on and off (left mouse swept over the model adds one layer of cubes on top, right mouse carves one out). The **CubeKit Build** tab adds or
  removes a typed number of cubes, in the side's colour or a chosen one.
  **Alt + arrows** move picked cubes; **Make a moving part** turns picked cubes (a finger) into a part
  that bends at its knuckle and is posed frame by frame.
- **Painting:** in the **CubeKit** tab's **colours** box, click a colour square to paint what is
  picked, or hover a cube and press **1** to **0**. Colours can be added, changed and removed.
- **Cube size:** the buttons at the top of the tab act on the **picked cubes**: a picked cube becomes
  8 or 64 smaller ones (for screws, emblems, fine detail inside a surface of bigger cubes), and the
  file's-size button joins them back. A second row changes the whole file.
- **Moving around is always on**, like a game: **W A S D** move, **Z** down, **X** up, **Shift**
  faster, **middle mouse** held turns your head.

Every button and key, with what Blender's own keys moved to: [docs/HOTKEYS.md](docs/HOTKEYS.md).

## The rules

1. **One cube size per project.** Set once; made finer for a whole file (1 cube into 8), or, since
   0.18.0, for picked cubes only where a detail needs it. A hand with bigger cubes than the
   gun it holds looks like it came from a different game.
2. **Every number has a name.** Sizes, colours, timings, all in the settings file with a comment.
3. **No lights.** Materials are pure emission; the preview is the game's picture.
4. **The scripts are the model.** A `.blend` is an output. Hand edits are for trying things, then the
   change goes into the scripts and the model is rebuilt.
5. **Pick copies are never exported.** They are for pointing at cubes, and would be thirty times
   heavier in the game.
6. **Game models stay out of this repo.** Framework in here, projects in their own folders.

## Where it stands

- 2026-10-03: repo made from the shared kit folder. Pick mode and the add-on are new and have been
  used on one animated weapon with hands. Add-on 0.8.0 can make a whole project's cubes finer, 1 cube into 8. 0.7.0 split sides 4 or 16 ways. 0.6.0 brought a Paint-style palette with number keys. 0.5.0 added splitting a side into four for fine detail. 0.4.0 added game-style movement, always on. 0.3.0 added cube editing: the picking brush,
  adding and removing cubes, and a colour palette. Edits live in the editing copy; turning an
  edited copy back into a game model is not built yet. The exporter covers GZDoom only.

## Credits

- Directed by **Tefa**, whose descriptions of what a model should look like and how a hand holds a
  thing are the actual design work here; the "model a hand holding a ball, then take the ball away"
  method is theirs.
- Code and write-ups by Claude (Anthropic), working with Tefa.
- Blender, and the Blender extensions system the add-on is built on.
- Greedy meshing is an old idea from the voxel world; the version here was written from scratch.

If something in here should credit someone and does not, open an issue on this repo and it will be
fixed as soon as it is seen.

## Licence

MIT. See [LICENSE](LICENSE).
