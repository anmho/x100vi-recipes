# Fujifilm X100VI recipe loadout

Seven complementary X100VI recipes, tracked as JSON in Git. Every active recipe specifies **FINE + RAW**, **L 3:2**, and **Clarity 0**. The active C1–C7 mapping is also recorded in [`loadout.json`](loadout.json).

## Active slots

| Slot | Recipe | Base simulation | Look and use | Recipe file | Creator examples |
|---|---|---|---|---|---|
| C1 | **Provia Rich** | Provia | Full color, softer contrast, and subtle grain for cars, food, and everyday photos. | [provia-rich.json](provia-rich.json) | [Reggie's Portra inspiration](https://reggiebphotography.com/blog/the-most-versatile-fujifilm-x-trans-iv-film-simulation-recipe-reggies-portra) |
| C2 | **Natural Ambience** | Astia | Gentle color and flattering skin for portraits, cafés, restaurants, and everyday moments. | [natural-ambience.json](natural-ambience.json) | [Natural Ambience recipe and examples](https://film.recipes/2023/04/07/natural-ambience-a-pure-tones-film-recipe/) |
| C3 | **Fujicolor 100 Industrial** | Reala Ace | Understated analog character for Japanese countryside, stations, storefronts, travel, and documentary scenes. | [fujicolor-100-industrial.json](fujicolor-100-industrial.json) | [FUJI X WEEKLY recipe and X100VI photos](https://fujixweekly.com/2024/04/05/fujicolor-100-industrial-fujifilm-x100vi-x-trans-v-film-simulation-recipe/) |
| C4 | **Eddy's Point & Shoot** | Classic Negative | Coarse-grained, spontaneous snapshot color for parties, flash, festivals, and candid friends. | [eddys-point-and-shoot.json](eddys-point-and-shoot.json) | [Eddy Maynard's examples and recipe](https://www.youtube.com/watch?v=yvpPy6mt01c) |
| C5 | **Summer Chrome** | Classic Chrome | Your warm, grainy adaptation for bright summer scenes and golden hour. | [summer-chrome.json](summer-chrome.json) | [Osan Bilgi's original recipe and photos](https://www.osan-bilgi.com/summer-chrome) — visual reference; settings differ |
| C6 | **Eterna Ethereal** | Eterna | Soft, muted, atmospheric rendering for fog, rain, mountains, quiet scenes, and dreamy landscapes. | [eterna-ethereal.json](eterna-ethereal.json) | [Eterna recipe gallery](https://filmsimrecipes.com/simulations/eterna/) — general Eterna examples, not this custom recipe |
| C7 | **CineStill 800T** | Eterna | Green-cyan artificial-light color, strong grain, and deep shadows for neon, garages, night driving, and ambient-light scenes after dark. | [cinestill-800t.json](cinestill-800t.json) | [FUJI X WEEKLY X100VI examples and original 2024 X-Trans V recipe](https://fujixweekly.com/2024/04/16/cinestill-800t-fujifilm-x-trans-v-film-simulation-recipe/) |

The photo links show the creators' published settings or examples of the base simulation.

## Changes and preserved recipes

- **C3 Fujicolor 100 Industrial** keeps its abbreviated camera label, `FUJICOLOR 100 IND`.
- **C5 Summer Chrome** switches the former Eterna adaptation's base simulation to Classic Chrome and retains its other settings, including warm R+5/B−6 white balance and DR100. Its Clarity is 0 for shooting responsiveness; Osan Bilgi's published Clarity -4 can be applied during RAW conversion. This remains a personal adaptation, not the exact published recipe. The former Eterna version is preserved in [summer-chrome-eterna-adaptation.json](summer-chrome-eterna-adaptation.json).
- **C7 CineStill 800T** uses the original 2024 X-Trans V recipe with Clarity 0 while shooting. Apply the published -5 during RAW conversion for extra softening. The [X100VI manual](https://fujifilm-dsc.com/en/manual/x100vi/menu_shooting/image_quality_setting/) specifies ISO 500 or higher for DR400. The recipe notes include the source's Auto ISO ceiling and exposure guidance.
- **Reggie's Portra** moves out of the active loadout. Its [original JSON](reggies-portra.json) is preserved.

### Clarity settings

| Recipe | Published or stated Clarity | Shooting Clarity |
|---|---:|---:|
| Provia Rich (from Reggie's Portra) | 0 | 0 |
| Natural Ambience | 0 | 0 |
| Fujicolor 100 Industrial (X100VI version) | 0 or -2 | 0 |
| Eddy's Point & Shoot (with diffusion filter) | 0 | 0 |
| Summer Chrome | -4 | 0 |
| Eterna Ethereal (custom) | No published baseline | 0 |
| CineStill 800T (original X-Trans V) | -5 | 0 |

Fujifilm X RAW STUDIO uses the camera's image-processing engine and the same conversion settings as in-camera RAW conversion, so you can shoot at Clarity 0 and apply negative Clarity to exported JPEGs later. ISO, auto-ISO limits, and exposure compensation are notes because the x100vi tool cannot set them over USB. DR400 requires ISO 500 or higher; Natural Ambience and Eterna Ethereal use DR200 and require ISO 250 or higher.

## Install on an X100VI with Codex or Claude Code

1. Install Node.js 22.20 or later. Install the [x100vi skill](https://github.com/volodymyrsmirnov/x100vi-skill) for Codex and Claude Code:

   ```bash
   npx skills add volodymyrsmirnov/x100vi-skill -g -a codex -a claude-code -y
   ```

   Start a new agent session after installing the skill.

2. Clone this repository and open it in your coding agent:

   ```bash
   git clone https://github.com/anmho/x100vi-recipes.git
   cd x100vi-recipes
   ```

3. On the camera, set **MENU/OK → NETWORK/USB SETTING → CONNECTION MODE → USB RAW CONV./BACKUP RESTORE**. Connect it using a USB-C data cable and turn it on. If it was connected before changing the mode, reconnect it.

4. Paste this prompt into Codex or Claude Code:

   ```text
   Use the $x100vi skill to install this repository's active recipes on my Fujifilm X100VI, using the C1–C7 mapping in loadout.json and README.md.

   First check that the camera is ready and read the current C1–C7 slots. Use the tracked JSON files as the source of truth. Do not install the inactive recipes. Do not restore a camera backup or change unrelated camera menus.

   Before writing any occupied slot, show me which recipe is there and wait for my approval to replace it. Install only after I approve each occupied slot. Then read each written slot back and compare its settings with its JSON. Report differences and settings the tool cannot write. Do not proceed with camera writes unless I explicitly authorize them in this conversation.

   Preserve FINE + RAW, L 3:2, and Clarity 0 as specified in the active recipe files. RAW compression is not represented by this tool; tell me where to select Lossless Compressed manually if I want it.
   ```

The skill uses the camera's own processor to preview RAFs without saving anything to the camera. A recipe write is a separate operation and changes a custom slot; get approval for occupied slots before replacing them.

## Settings boundaries

The JSON recipes describe supported shooting-look settings, not every camera menu. ISO, auto-ISO limits, exposure compensation, aperture, shutter, focus, drive, metering, flash, and RAW compression are outside the skill's recipe write interface. Check `notes` in the relevant JSON and set body-only values directly on the camera.
