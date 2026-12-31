# Flip phone

One adjustable flip phone for Blender, like those of about 2005, that opens and shuts.

![A shut silver phone, and two open ones in blue and black](images/preview.jpg)

- **It folds,** from shut to leaning right back
- **Complete:** twelve number keys, call buttons, a four-way pad, two screens, a camera, side buttons and a charging port
- **No brand and no letters:** the keys and screens are blank
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Flip phone.blend`, or append the **Flip phone** object to your scene. Select it and change the settings in its **Flip phone** modifier.
2. **For a common size,** use the settings under [Common sizes](#common-sizes).
3. Replace the placeholder materials: **Case**, **Inside**, **Keys** and **Trim** go with [Plastic](https://github.com/StoryUniverseStudio/plastic), and both screens with [Screen](https://github.com/StoryUniverseStudio/screen).

It lies on its back, and the origin is under its middle. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Open | 0 is shut |
| Width | Side to side |
| Length | When it is shut |
| Thickness | When it is shut |
| Corner radius | Seen from above |
| Seed | Slightly different for each number |
| Edge wear | Marks rubbed edges, for materials that show wear |
| Case, Inside, Keys, Screen, Outer screen, Trim | The materials |
| Detail | Hero, Standard or Background |

## Common sizes

These are settings, not finished files. Each one is under `presets` in [asset.json](asset.json), so you can set the same numbers yourself, or have a finished shape made. For that you need [Asset format](https://github.com/StoryUniverseStudio/asset-format) in a folder beside this one:

```
blender -b --factory-startup --python-exit-code 1 -P ../asset-format/compile.py -- asset.json --library .. --make "phone:Hero"
```

| Object | Size | What it is |
|---|---|---|
| Phone | 49 mm × 92 mm × 23 mm | Shut |
| Phone open | 49 mm × 166 mm × 48 mm | As you would hold it |
| Phone half open | 49 mm × 106 mm × 97 mm | Standing up |

Sizes are X × Y × Z.

Names, sizes and origins match at every level, so you can swap one level for another.

## Where the design comes from

The size is in the range of real phones of the time, such as the [Samsung E720](https://www.gsmarena.com/samsung_e720-1021.php) and the [Motorola RAZR V3](https://www.phonescoop.com/phones/phone.php?p=547). It isn't a copy of any maker's. It's made to go with [Dorm room](https://github.com/StoryUniverseStudio/dorm-room).

## Changing the design

You don't need any scripts to use this. The one that makes the Blender file is in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), with those for our other assets.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The picture uses [Plastic](https://github.com/StoryUniverseStudio/plastic) and [Screen](https://github.com/StoryUniverseStudio/screen).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.1.1:** at Background, flat faces now look flat, instead of catching the light as if they were curved. Hero and Standard are the same as before
- **1.1.0:** finished files are no longer stored here. Their settings are under `presets` in `asset.json`, and [Asset format](https://github.com/StoryUniverseStudio/asset-format) makes them. The script has moved to [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). The adjustable file is the same
- **1.0.0:** first version
