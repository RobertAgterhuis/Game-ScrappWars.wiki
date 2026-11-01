# Graphics and performance

ScrappWars runs on Windows 10 and 11 (64-bit) with a **Vulkan 1.3** graphics card. The targets: **High at 1080p, 60 fps** on an RTX 3060 / RX 6600 XT class card; **Medium at 1080p, 60 fps** as the minimum, on a GTX 1660 / RTX 3050 class card with 6 GB. Ultra at 1440p wants an RTX 4070 / RX 7800 XT class card. Full table on the [Home](Home) page.

## The four tiers

*Settings > Graphics*: Low, Medium, High, Ultra. Every tier has the full world, art and story; the tiers differ in light, atmosphere and effects.

| Tier | What it adds |
| --- | --- |
| **Low** | The full world, art and story, with lighter shadows and atmosphere. For integrated graphics. Flat cloud layer. |
| **Medium** | Low dust over the ground, and light shafts where the sun falls through the wrecks. |
| **High** | Volumetric clouds, global illumination (bounce light), heat shimmer and mirages over the far horizon, and SD-7's double shadow under the binary sunset. |
| **Ultra** | Everything at its best: the big wrecks and rocks throw a soft second shadow too, reflections on Hollowmere's swamp, refracting crystal shells, extra particles and sand sheets tearing past the camera in a storm, and sharper shadows, reflections and fog. |

On Medium and up, the dust and light shafts scale with the tier; particle counts do too (Ultra adds about a third over High).

## How the game picks a tier

- **First start:** with no saved choice, the game looks at your graphics card (integrated graphics start on Low, known card classes by name, anything else High).
- **On the title screen** it then measures your card once while the backdrop renders and picks the highest tier that should run well in the heaviest place.
- **A tier you choose yourself is never changed.** Once you pick one in the settings, automatic picking stops for good.

## Display settings

*Settings > Display...*

| Setting | Options |
| --- | --- |
| Fullscreen | on/off |
| UI scale | 0.8 to 1.5, on top of the automatic scaling for your window |
| Render scale | Native (100 %), FSR Ultra quality (77 %), FSR Quality (67 %), FSR Balanced (59 %), FSR Performance (50 %). The 3D image is rendered smaller and upscaled with AMD FSR 1; the interface stays sharp. |
| Vertical sync | on/off |
| Frame rate limit | None, 30, 60, 90, 120, 144, 240 |
| Volumetric clouds | on/off (only acts on High and Ultra) |
| Global illumination | on/off (only acts on High and Ultra). Off makes interiors flatter. |

On the main settings page:

| Setting | Options |
| --- | --- |
| Reveal shots | On: the big wrecks get a short reveal camera the first time SD-7 sees them |
| Film look | On: anamorphic streaks, grain, split tone and vignette |

## If it runs slowly

1. Lower **Render scale** first: FSR Quality costs little sharpness and saves a lot.
2. Turn **Volumetric clouds** off (High and Ultra), then **Global illumination**.
3. Drop one tier.
4. Set a **frame rate limit** to keep a laptop cool and steady.

The heaviest places are Hollowmere's jungle, Dunewell at night and Home at dusk. Tell us how it runs on your card in the [Discussions](https://github.com/RobertAgterhuis/Game-ScrappWars/discussions); include your graphics card, resolution and tier.

## Loading

The world is built while the loading screen is up, with progress and tips.
