# Fujifilm X100VI recipe loadout

Seven recipe JSON files for a Fujifilm X100VI, with the current settings versioned in Git. Every file includes **FINE + RAW**, **L 3:2**, and **Clarity 0**.

## Recipes and sample photos

The links below lead to example photographs from the recipe creator or publisher. Where this loadout changes a published recipe, the example is a visual reference rather than an exact match for the settings in this repository.

| Slot | Recipe | What it looks like | Recipe file | Example photos |
|---|---|---|---|---|
| C1 | **Provia Rich** | Custom Provia take on Reggie's Portra: rich, natural color, softened contrast, and a little grain. | [provia-rich.json](provia-rich.json) | [Reggie's Portra sample gallery](https://reggiebphotography.com/blog/the-most-versatile-fujifilm-x-trans-iv-film-simulation-recipe-reggies-portra) — source look, before our Provia change |
| C2 | **Fujicolor 100 Industrial** | Reala Ace with warm tungsten-balanced color and restrained contrast; suited to travel, streets, and everyday scenes. The camera stores a shortened label. | [fujicolor-100-industrial.json](fujicolor-100-industrial.json) | [FUJI X WEEKLY: recipe and X100VI photos](https://fujixweekly.com/2024/04/05/fujicolor-100-industrial-fujifilm-x100vi-x-trans-v-film-simulation-recipe/) |
| C3 | **Reggie's Portra** | Warm, versatile Classic Chrome color with gentle contrast and a documentary feel; portraits, street, and daily life. | [reggies-portra.json](reggies-portra.json) | [Reggie Ballesteros's recipe and sample gallery](https://reggiebphotography.com/blog/the-most-versatile-fujifilm-x-trans-iv-film-simulation-recipe-reggies-portra) |
| C4 | **Eddy's Point & Shoot** | Bold Classic Negative snapshot character for flash, parties, and nightlife. | [eddys-point-and-shoot.json](eddys-point-and-shoot.json) | [Eddy Maynard's X100V examples and recipe](https://www.youtube.com/watch?v=yvpPy6mt01c) |
| C5 | **Summer Chrome** | Warm, vivid, nostalgic color for summer scenes and golden hour. This loadout uses Eterna and Clarity 0, so it differs from the linked creator recipe. | [summer-chrome.json](summer-chrome.json) | [Osan Bilgi's Summer Chrome examples](https://filmsimrecipes.com/project/summer-chrome/) |
| C6 | **Eterna Ethereal** | Custom Eterna look with soft contrast, open shadows, and restrained color; for cars and atmospheric scenery. | [eterna-ethereal.json](eterna-ethereal.json) | [Eterna recipe gallery and sample photos](https://filmsimrecipes.com/simulations/eterna/) — Eterna references, not this custom recipe |
| C7 | **Natural Ambience** | Gentle Astia color with natural skin and earthy tones; portraits, subjects, and bright everyday scenes. | [natural-ambience.json](natural-ambience.json) | [Film Recipes: Natural Ambience sample gallery](https://film.recipes/2023/04/07/natural-ambience-a-pure-tones-film-recipe/) |

Published recipe settings and sample images belong to their credited creators. See each linked page for the original settings and image credits.

## Changes in this loadout

- Created **Provia Rich** by adapting Reggie's Portra: changed the film simulation from Classic Chrome to Provia while retaining its recipe character.
- Renamed our custom **Provia Portra** to **Provia Rich** and **Natural Cinema** to **Eterna Ethereal**. Established recipe names and creator attribution remain intact.
- Set **Clarity to 0** in all seven slots for responsiveness and use with a Black Mist filter.
- Set **Image Quality to FINE + RAW** and **Image Size to L 3:2** in all seven slots.
- Used Eterna for **Summer Chrome** in this loadout; its linked example page shows Osan Bilgi's published Classic Chrome version.
- Kept the C2 camera label abbreviated as `FUJICOLOR 100 IND`.
- The tracked **Reggie's Portra** file records WB shift R0/B0, Highlight/Shadow 0/0, and Color Chrome FX Blue Off. Reggie Ballesteros's published recipe uses R+2/B−4, Highlight/Shadow −1/−1, and FX Blue Weak; the sample gallery is a reference for the original look, not those altered values.

These files track recipe settings, not every camera menu. The `x100vi` skill does not expose RAW recording compression over USB; choose **Lossless Compressed** separately in the camera's RAW recording menu if desired.

## Install the skill and recipes

1. Install Node.js 22.20 or later, then install the skill for Codex and Claude Code:

   ```bash
   npx skills add volodymyrsmirnov/x100vi-skill -g -a codex -a claude-code -y
   ```

   The command installs the [x100vi skill](https://github.com/volodymyrsmirnov/x100vi-skill), which uses the camera's USB connection to read, write, and verify recipes. Start a new agent session after installation.

2. Download this public recipe repository:

   ```bash
   git clone https://github.com/anmho/x100vi-recipes.git
   cd x100vi-recipes
   ```

3. On the camera, set **MENU/OK → NETWORK/USB SETTING → CONNECTION MODE → USB RAW CONV./BACKUP RESTORE**. Connect the camera with a USB-C data cable and turn it on. If it was already connected when you changed the mode, unplug and reconnect it.

4. In a new Codex or Claude Code session opened in the cloned repository, paste the prompt below. The agent should check the camera and slots, write the recipes, then read them back to verify. If a target slot already contains another recipe, it should show you what is there and wait for your decision before replacing it.

### Copyable install prompt

```text
Use the $x100vi skill to install this repository's seven recipe JSON files onto my Fujifilm X100VI, using the C1–C7 mapping in README.md.

First check that the camera is ready and read the current C1–C7 slots. Use these tracked JSON files as the recipe source of truth; do not restore a full-camera settings file. Before replacing any occupied slot, show me its current recipe and ask for approval for that slot. Install approved recipes into their mapped slots, preserving the recipe names where the camera allows. Read every written slot back and compare its settings with the JSON file. Report any differences or settings that the tool cannot set. Do not change other camera menus. Clarity should remain 0, Image Quality FINE + RAW, and Image Size L 3:2 as specified in the files. RAW recording compression is not represented here; if I want Lossless Compressed, tell me where to set it manually on the camera.
```

If installing just one recipe, replace “the seven recipe JSON files” with the desired filename and name the C1–C7 destination slot explicitly.
