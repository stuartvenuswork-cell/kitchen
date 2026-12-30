# Kitchen

One-page app for kitchen stock, meal planning, shopping and recipes. Everything is in `index.html`, with no build step.

- **Stock:** cooked meals, part-made items and raw ingredients, in the fridge, freezer, cupboard or spice rack.
- **Recipes:** core ingredients decide whether a dish can be cooked. Optional extras still go on the shopping list.
- **Links between dishes:** recipes sort by cuisine, and each shows what it goes well with, scored by shared main ingredients (rarer ones count for more). The optional map loads D3 7.9.0 from cdnjs, so it needs a connection.
- **Prep for full meals:** `PB` lists prep jobs, what each covers and which meals it suits. Only jobs that save cooking or waiting are suggested; `off` marks chop-and-freeze jobs, used only to rescue tired veg. Jobs marked `two` are cooked plain and used in two different meals (`alt` = meals where it can replace the usual meat). `S.pq` is the prep list; a queued job replaces the raw ingredients on the shopping list.
- **Need to use:** raw items can be flagged with a use-by date or as looking tired (`stock[k].nu`). Home suggests recipes that use the most urgent ones with the least shopping. Freezing or finishing an item clears the flag.
- **Portions:** cooking a meal suggests one portion for the fridge and one for the freezer, if the dish freezes well (`frz`). A recipe that makes 6 or more suggests eating one and freezing the rest. Recipes are never scaled. Fridge portions get a use-by of 2 days, or 1 for rice, and are not counted after it.
- **Plates and cook-ups:** a plate is a cooked protein, veg, starch and sauce. The Prep tab builds plates from cooked portions (saved on the plan as `b:id,id`) and from recipes still to cook (`r~recipeId`, swapped for the real portions once cooked). Ideas are ranked by shared ingredients, cuisine, what the dish is served with and extra shopping. It also keeps a batch-cooking list (`S.batch`) whose ingredients go on the shopping list.
- **Quick add:** the Shop tab takes typed items like `2 tins of tomatoes` or `400g beef mince`, as bought or to buy.
- **Meal prep:** cooked portions and prepped ingredients count towards recipes that use them.
- **Look-alikes and new recipes:** two recipes are shown side by side; each line of the final recipe is picked from one side, and the Final recipe tab marks what is added, changed or removed before saving.
- **To review:** 13 of Sorted Food's free recipes (`SUGR` in `index.html`), with reworded methods and a link to each original. They join the recipe list only when chosen.
- **Swaps:** `SUBS` lists what can stand in for what and how the cooking changes. Each is Always, Ask me or Never (`S.swg`), with per-dish answers in `S.sw` and your own swaps in `S.subs`.
- **Counting:** meat and fish in portions of about 175g, tins by number, everything else full, low or out.
- **Data:** saved in the browser (`localStorage`, key `kitchen1`) after every change. **Save to GitHub** writes `kitchen-data.json` to the `data` branch, which is public. It needs a fine-grained key with Contents read and write on this repo only, kept in the browser and never in the saved data.

Not built yet: receipt photos, YouTube and web links, automatic sync between devices.
