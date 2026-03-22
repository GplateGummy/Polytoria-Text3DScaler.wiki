# Text3DScaler
**Version:** V1 | **Author:** GplateGam

Automatically scales `Text3D` objects to fit within a given width and height, using per-character width tables for accurate sizing across multiple fonts.

---

## Quick Start
1. Get the module from GitHub
   - **GitHub:** https://github.com/GplateGummy/Polytoria-Text3DScaler/blob/main/Source.lua
   - **Raw GitHub:** https://raw.githubusercontent.com/GplateGummy/Polytoria-Text3DScaler/refs/heads/main/Source.lua
2. Require it at the top of your script. Replace `PATH` with the actual location of the module in your game tree:

```lua
local Text3DScaler = require(PATH)
```

---

## `Text3DScaler.ScaleText()`

Scales an existing `Text3D` to fit its current text within the given bounds.

```lua
Text3DScaler.ScaleText(Text3D, MaxWidth, MaxHeight)
```

| Parameter | Type | Description |
|---|---|---|
| `Text3D` | `Text3D` | The Text3D instance to scale |
| `MaxWidth` | `number` | Max width in studs |
| `MaxHeight` | `number` | Max height in studs |

> Recommended to use 5 - 10 text size.
> (Bigger text size = glitcher small sized text, Smaller text size = glitcher big sized text)

---

## `Text3DScaler.SetTextAndScale()`

Sets the text content and scales it to fit in one call.

```lua
Text3DScaler.SetTextAndScale(Text3D, Text, MaxWidth, MaxHeight)
```

| Parameter | Type | Description |
|---|---|---|
| `Text3D` | `Text3D` | The Text3D instance to update |
| `Text` | `string` | New text string |
| `MaxWidth` | `number` | Max width in studs |
| `MaxHeight` | `number` | Max height in studs |

> Recommended to use 5 - 10 text size.
> (Bigger text size = glitcher small sized text, Smaller text size = glitcher big sized text)

---

## Supported Fonts

| Font | Type |
|---|---|
| `SourceSans` *(default fallback)* | Proportional |
| `Montserrat`, `Rubik`, `Poppins`, `Domine`, `Fredoka`, `ComicNeue`, `Orbitron`, `Papyrus`, `ComicSansMS` | Proportional |
| `PressStart2P`, `RobotoMono` | Monospace |

> Unrecognized fonts fall back to **SourceSans**. Unknown characters default to a width of `48`.