# Nylon Lab 2.8

A mobile-first fabric simulator built with JavaScript, Three.js and WebGL. Pull a skirt with one finger, catch a stitch in the tights, or turn on the fan and see how different fabrics move.

The simulator runs from a single HTML file. The interface is in **Bulgarian**, so this guide includes the labels you'll see on screen.

## Run it

1. [Download NylonLab-28.html](https://github.com/rayray7777r/Nylon-Lab-2.8/raw/refs/heads/main/NylonLab-28.html). If the browser displays the source, open [the file on GitHub](./NylonLab-28.html) and choose **Download raw file**.
2. Open the downloaded file in a WebGL-capable browser. Chrome on Android is a good starting point.
3. Start with the built-in model. You can try every gesture below without importing anything.

No installation, build step or server is required. The HTML includes the renderer and the default model. If your phone opens a preview or displays source code, use **Open with** and choose a browser.

## Try this first

1. **Move the skirt.** Drag the hem upward a little, then release it. Tap **Вятър** (Wind) on the left to switch on the fan. Tap again to stop it.
2. **Rotate the view.** With **Движение** (Move) checked, drag the empty space beside the model. A drag that starts on the skirt grabs the fabric instead.
3. **Catch a stitch.** Pinch out to zoom in on a leg. Tap **Кука** (Hook), drag slowly along a short line on the tights, then lift your finger. Watch the run spread from the last stitch.
4. **Compare two fabrics.** Undo the run with the curved arrow. Change the **DEN** slider from 30 to 80 and repeat the same stroke. Look at how far the run travels.

## Touch controls

| On screen | What to do |
| --- | --- |
| **Движение** · Move | Drag with one finger to rotate the model. Tap the button to switch to Stretch. |
| **Опъване** · Stretch | Pull the tights. A hard pull can tear them immediately. A smaller pull can tear them on release if it crosses the release threshold. |
| **Кука** · Hook | Trace a single row of stitches. Keep the stroke on one leg and on intact fabric. Tap Hook again to exit. |
| **Струя** · Water jet | Tap to start, drag to aim, then tap again to stop. |
| Two fingers | Pinch to zoom, drag together to pan, or twist to roll the model. |
| Color swatches | Change the tint of the tights. |
| **DEN** | Adjust the simulated fabric density from 10 to 100. Higher values look more opaque. |
| Rain cloud | Toggle rain. Adjust its intensity under **Материя**. |
| Curved arrow / circular arrow | Undo the last tear / repair the fabric and clear water effects. The circular arrow also clears tear history. |
| Eye icon | Hide the controls. Tap the upper-right corner of the scene to bring them back. |

## Fabric and clothing

### Tights

Open **Материя** (Material) to choose a pattern and tune the tear behavior.

| Setting | Effect |
| --- | --- |
| **Здравина** | Resistance to tearing |
| **При пускане** | Stretch needed for a tear when you lift your finger |
| **Отвор · ширина** and **Дължина** | Width and length of the opening |
| **Разплитане** | How far a dropped stitch spreads |
| **Налягане** | Water jet pressure |

### Skirt

Open **Пола** (Skirt). The four tabs control different parts of the simulation.

- **Кройка** (Cut) adjusts the length from 4 to 45 cm, flare, waistband and pleats.
- **Физика** (Physics) adjusts how the fabric stretches, slides and settles.
- **Материал** (Material) changes the fabric type, pattern and colors.
- **Късане** (Tearing) controls how much tension the skirt can take and how a tear grows near a free edge.

Skirt tearing is enabled by default. To practice draping without damaging the fabric, turn off **Късане при опъване**. To try an edge tear, grab near the hem, pull until the slack is gone, then keep pulling. Set the edge distance to **0 cm** to keep openings closed.

Use **Материя → Вентилатор** to change the fan direction, strength and gusts. The **Вятър** button switches it on and off.

### Wardrobe

Open **Гардероб** (Wardrobe) to toggle layers. For supported imported clothing, **Виж** controls visibility and **Движи** enables movement. The upper edge stays anchored. **Моите комбинации** saves up to three combinations per model.

Open **Къстъм бельо** (Custom underwear) to edit the cut, seams, pattern, colors and trim. Tap a numeric value to enter a measurement beyond the slider range where supported. Tap **Готово** (Done) to return to the scene.

## Import a model

Open **Импорт → 3D · RAY / ZIP**. Switching models restarts the scene.

| File | How to load it |
| --- | --- |
| `.ray` | Select the package and tap **Отвори с готовите настройки** to use its saved settings. |
| `.zip` with MMD assets | Include a `.pmx` or `.pmd` file and its textures. Preserve the relative paths used by the model. Select the model if the archive contains several. |

For a ZIP import, check **Талия** (Waist), **Ширина** (Width) and **Материали на модела** (Model materials). Assign the relevant mesh to **Тяло / крака** (Body / legs), then tap **Зареди с нашите дрехи**. If the fit looks wrong, check that shoes, capes and loose clothing haven't been tagged as legs.

A `.ray` package contains a model and a `ray.json` profile. Renaming an ordinary ZIP to `.ray` won't create that profile.

### Koikatsu cards

1. Open **Импорт → Koikatsu Card**.
2. Choose **От файлове** (Files) and select the original PNG card. A screenshot or a re-encoded image can lose the embedded data.
3. Select an outfit. **Приложи върху текущия модел** applies available skirt and tights colors to the current model.
4. To load the matching 3D outfit, tap **Свържи 3D експорт · ZIP / RAY**, choose its export, then tap **Зареди 3D комплекта**.

A PNG card alone cannot recreate the original 3D character. Version 2.8 does not run game mods. Outfit links last for the current session.

To bundle the card and multiple exports, use paths like these inside one ZIP.

```text
card.png
outfit1/model.pmx
outfit1/textures/fabric.png
outfit2/model.pmx
outfit2/textures/fabric.png
```

Open the combined ZIP from the **Koikatsu Card** tab. The numbered folders match the outfit slots.

## Troubleshooting

| Problem | Try this |
| --- | --- |
| The skirt moves when I try to rotate. | Start the gesture on the background. |
| Pulling does nothing. | Check that the tights are visible in **Гардероб**, turn off Hook and Water, and select **Опъване**. |
| The hook stops halfway. | Start a new stroke on intact tights. Crossing a hole or switching legs ends the current stroke. |
| The model is missing textures. | Repack the ZIP with the original texture names and folder structure. |
| A card fails to load. | Use the original PNG through **От файлове**. Some card variants are incompatible with 2.8. |
| Saved combinations disappeared. | Use the same browser and page location. Local storage may be unavailable or cleared. |

## Version notes

- Models load in a static pose. Selected clothing layers can still move.
- The model importer accepts archives under 220 MiB, up to 350,000 model vertices and up to 140,000 vertices in the mobile simulation mesh. Smaller models generally work better on phones.
- Files are processed locally. Only share models and textures you have permission to redistribute.
- This guide covers the **2.8 browser build**. The Nova pose editor, phone motion controls and Android APK came later.

## Feedback

For a bug report, include your phone model, browser version, the steps you took and what happened. Mention whether you used the built-in model or an import. A short screen recording is especially useful for fabric glitches.
