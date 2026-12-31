# Flip phone: notes for AI agents

One adjustable flip phone for Blender, like those of about 2005, that opens and shuts. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Flip phone.blend` | One adjustable object |
| `asset.json` | The version. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Flip phone.blend", link=False) as (src, dst):
    dst.objects = ["Flip phone"]
phone = dst.objects[0]
bpy.context.scene.collection.objects.link(phone)

modifier = phone.modifiers["Flip phone"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Open"]).value = 2.7
phone.update_tag()
```

## What to rely on

- **Origin:** under the middle. The hinge is towards +Y, and the lid is on top.
- **Open** is an angle in radians: 0 is shut and 2.7 is a normal working angle.
- **Material slots:** `Case`, `Inside`, `Keys`, `Screen`, `Outer screen`, `Trim`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- Units are metres.

## Known traps

- **The screens' maps** are laid flat, in metres.
- **The keys have no numbers.** Add them as a picture in the **Keys** or **Inside** material.

## Change it

The script is `flip-phone/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Render it shut, open and half open, and close up on the keys, at all three detail levels.
