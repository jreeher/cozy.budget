# Cozy Budget

A cozy isometric homestead: every budget category is a flower field that blooms as you spend and wilts when you go over, savings beds bloom gold, the checking account is a woodpile in a shed, and the emergency fund is a tree that leafs out as it fills.

`index.html` is the Fields version (live on the site). `classic.html` is the earlier house version, where each bill lived in an object inside a cutaway house; its notes follow.

## Classic version

- Six-room cutaway house: kitchen, living room, bedroom, bathroom, kids' room and laundry, plus a yard and garden.
- Every object is clickable. Objects with a bill show a gold coin; over-budget bills get a pulsing red ring under them. Lavender "+" coins mark idea spots (bike, doghouse, grill, shed, coffee maker, yoga mat, crib).
- Tap an empty object to add a new bill to it or move an existing bill there.
- **Budget** button: a 100% bar of take-home pay split into each bill, savings and what's left (10% ticks), an editor for pay, bills, spots and savings, and CSV/JSON upload with auto-placement. Edits save in the browser.
- **Play month**: a slow day-by-day playback with generated cozy music (Web Audio, toggle with ♪). A bearded lumberjack chops wood at the block whenever a paycheck lands, stacking the woodpile (checking account); every purchase tosses logs into the outdoor stove while that object pulses, and the pile burns down as money is spent. At month's end he leaves the fire to tend the garden rows and water tower that received money.
- Upload a bank transaction CSV (date, description, amount) in Budget → Upload to play your real month. Merchants are matched to objects (Safeway → fridge, Shell → gas can, Netflix → TV); unknown spending goes to "Everything else".
- Each garden row is a savings goal with 10 plants, one per 10% of the goal; its seed packet shows what you're saving for. Add up to 6 rows in Budget → Edit and link each to a bank account; uploaded transfers to that account (by name or last four digits) fill the row.
- The emergency fund is an old wooden water tower whose gauge fills as the balance grows.

## Running it

It's a single HTML file using Three.js r128 from cdnjs. Open it in a browser, or serve the folder:

```
npx serve .
```

## Status

Prototype with a sample budget. The sample data lives in the `SAMPLE` constant; edits are kept in localStorage under `budget-house-v3` near the top of the script.

Planned: Plaid (Trial plan) for real transactions, Vite + Three.js build, Blender `.glb` models, Node/Express backend on Railway.
