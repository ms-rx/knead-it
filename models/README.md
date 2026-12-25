# The body models of Knead It

These are the anatomical body models inside the Knead It app, without any copy protection.

**Licence:** [Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/)
(CC BY-SA 4.0). You may use, change, share and sell them, if you credit the people below, say what you changed, and share
your version under the same licence. They come without any warranty.

## Credits

- Z-Anatomy — The libre 3D atlas of anatomy — CC-BY-SA 4.0. https://github.com/Z-Anatomy/Models-of-human-anatomy
- BodyParts3D — The Database Center for Life Science — CC-BY-SA 2.1 Japan, which Z-Anatomy is built on.
  https://dbarchive.biosciencedbc.jp/en/bodyparts3d/
- MakeHuman and MPFB: the outer skin, its shape and its fine colour detail. CC0. https://static.makehumancommunity.org/
- Blender Studio, Human Base Meshes: the sculpted heads that both faces are shaped to. CC0.
  https://www.blender.org/download/demo-files/

If you pass the models on, please add: "Adapted for the Knead It app".

## What we changed

- A part of the atlas was chosen: the skeleton, skeletal muscles, tendons and bursae, some arteries, veins and nerves, the
  eyes, the heart and the regions of the skin.
- The meshes were simplified and curves turned into tubes.
- A skeleton for movement was added, with skin weights.
- Structures were joined by body system. Each point keeps the number of its structure.
- An outer skin, clothes and hair were added.
- The female body was made by reshaping the first one with MakeHuman shape data.
- Both people are fictional. Their faces, hair, build and clothes follow pictures made for this app with an image generator, and
  the colours of the faces were painted after them.

## Files (in `files/`)

| Name | What it is |
|---|---|
| `*_open.glb` | The full models with nothing packed. These load in Blender and most other 3D programs. |
| `body_*.glb` | The models as the app uses them, packed with `EXT_meshopt_compression` (three.js reads it with its `MeshoptDecoder`). `phone` marks the lighter ones. |
| `*_skin.ktx2`, `*_hair.ktx2` | Their colour maps, in the KTX 2 format |
| `structures_*.json` | The name of every structure, by number (each point carries its number in the `_STRUCT` attribute) |
| `rig_*.json` | The skeleton for movement |
| `paths_*.json` | Places and paths on the surface that the app's sessions use |
| `SHA256SUMS.txt` | To check a download |

The models are simplified to run on a phone. Please don't rely on them for study or for care.
