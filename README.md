# Kitchen

One-page app for kitchen stock, meal planning, shopping and recipes. Everything is in `index.html`, with no build step.

- **Stock:** cooked meals, part-made items and raw ingredients, in the fridge, freezer, cupboard or spice rack.
- **Recipes:** core ingredients decide whether a dish can be cooked. Optional extras still go on the shopping list.
- **Links between dishes:** recipes sort by cuisine, and each shows what it goes well with, scored by shared main ingredients (rarer ones count for more). The optional map loads D3 7.9.0 from cdnjs, so it needs a connection.
- **Plates and cook-ups:** a plate is a cooked protein, veg, starch and sauce. The Prep tab builds plates from cooked portions (saved on the plan as `b:id,id`) and keeps a batch-cooking list (`S.batch`) whose ingredients go on the shopping list.
- **Quick add:** the Shop tab takes typed items like `2 tins of tomatoes` or `400g beef mince`, as bought or to buy.
- **Meal prep:** cooked portions and prepped ingredients count towards recipes that use them.
- **Look-alikes:** a new recipe is compared with existing ones and can be merged into one.
- **Counting:** meat and fish in portions of about 175g, tins by number, everything else full, low or out.
- **Data:** saved in the browser (`localStorage`, key `kitchen1`) after every change. **Save to GitHub** writes `kitchen-data.json` to the `data` branch, which is public. It needs a fine-grained key with Contents read and write on this repo only, kept in the browser and never in the saved data.

Not built yet: receipt photos, YouTube and web links, automatic sync between devices.
