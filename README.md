# Fujifilm X100VI recipes

Seven active recipes for the X100VI. Slot assignments are in [`loadout.json`](loadout.json); recipe settings are stored as JSON.

| Slot | Recipe | Base simulation | Look | Recipe and source/examples |
|---|---|---|---|---|
| C1 | Provia Rich | Provia | Rich, natural everyday color | [Settings](provia-rich.json) · [Reggie's Portra inspiration](https://reggiebphotography.com/blog/the-most-versatile-fujifilm-x-trans-iv-film-simulation-recipe-reggies-portra) |
| C2 | Fujicolor 100 Industrial | Reala Ace | Understated Japanese analog character | [Settings](fujicolor-100-industrial.json) · [FUJI X WEEKLY recipe and X100VI examples](https://fujixweekly.com/2024/04/05/fujicolor-100-industrial-fujifilm-x100vi-x-trans-v-film-simulation-recipe/) |
| C3 | Reggie's Portra | Classic Chrome | Vintage editorial and documentary color | [Settings](reggies-portra.json) · [Creator recipe and sample gallery](https://reggiebphotography.com/blog/the-most-versatile-fujifilm-x-trans-iv-film-simulation-recipe-reggies-portra) |
| C4 | Eddy's Point & Shoot | Classic Negative | Gritty snapshots, parties, and direct flash | [Settings](eddys-point-and-shoot.json) · [Eddy Maynard's examples](https://www.youtube.com/watch?v=yvpPy6mt01c) |
| C5 | Summer Chrome | Classic Chrome | Warm, grainy summer nostalgia | [Settings](summer-chrome.json) · [Original recipe and photos](https://www.osan-bilgi.com/summer-chrome) (visual reference; settings differ) |
| C6 | Eterna Ethereal | Eterna | Soft, muted cinematic atmosphere | [Settings](eterna-ethereal.json) · [Eterna recipe gallery](https://filmsimrecipes.com/simulations/eterna/) (general simulation examples) |
| C7 | Natural Ambience | Astia | Gentle color for portraits and lifestyle | [Settings](natural-ambience.json) · [Recipe and examples](https://film.recipes/2023/04/07/natural-ambience-a-pure-tones-film-recipe/) |

## Recorded choices

- All seven active recipes specify FINE + RAW, L 3:2, Clarity 0, and sRGB.
- Provia Rich and Eterna Ethereal are custom names. Reggie's Portra remains under its published name; its JSON records Andrew's camera variant.
- Summer Chrome is set to Classic Chrome, retaining the personal recipe's other settings. Clarity 0 differs from the published −4; the Eterna adaptation is preserved as [an inactive file](summer-chrome-eterna-adaptation.json).
- CineStill 800T is preserved as an [inactive option](cinestill-800t.json).

Camera readback on 2026-12-13 confirmed the C1–C7 mapping and FINE + RAW, L 3:2, Clarity 0, and sRGB in every slot and in the live configuration. The live Film Simulation remains Eterna Bleach Bypass. The x100vi skill cannot read or set RAW compression; choose **Lossless Compressed** on the camera under `MENU/OK → H (IMAGE QUALITY SETTING) → RAW RECORDING → RECORDING TYPE`. See [Fujifilm's manual](https://app.fujifilm-dsc.com/en-int/manual/x100vi/menu_shooting/image_quality_setting/).

## Install with Codex or Claude Code

1. Install the [x100vi skill](https://github.com/volodymyrsmirnov/x100vi-skill):

   ```bash
   npx skills add volodymyrsmirnov/x100vi-skill -g -a codex -a claude-code -y
   ```

2. Clone this repository, connect the powered-on camera by USB-C, and set `MENU/OK → NETWORK/USB SETTING → CONNECTION MODE → USB RAW CONV./BACKUP RESTORE`.

3. In a Codex or Claude Code session opened in this repository, use:

   ```text
   Use the $x100vi skill to install the active recipes from loadout.json. Read the current camera slots first. Before replacing any occupied slot, show me its current name and ask me to approve that replacement. Then install the approved recipes and read every changed slot back to verify it against its JSON. Do not change unrelated camera settings. Report settings the tool cannot write; RAW compression must be selected manually as Lossless Compressed in the camera's Image Quality Setting menu.
   ```

The recipe files do not configure Auto ISO, exposure, flash, focus, drive, or RAW compression. Those body settings are independent of C1–C7; set them on the camera as needed.
