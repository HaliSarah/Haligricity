# Food Guide App Updates: Dec 5, 2026

**Apps changed (8):** USA North (New England), South, West (Pacific Coast), Rockies, PNW, and AU Subtropical East Coast, Temperate South, Tropical North.
Each file was changed in place: `FoodGuide/<region>/App/index.html`.
**PDFs:** not changed.

---

## 1. Month tabs now show the right month
- **Problem:** Each guide starts its year in a different month, but every app put the guide's first month under the **Jan** tab. That's why the South's December tab showed February.
- **Where each guide starts:**
  - All 5 USA guides start in **March**
  - Subtropical East Coast and Temperate South start in **September**
  - Tropical North starts in **May**
- **Fix:** Every tab now shows its own month. I checked each one against the PDF's contents page.
- **Text fix:** New England's June section said "July brings long northern daylight." It now says **June**. The PDF still has this typo.

## 2. Schedule day numbers
- **Problem:** In the USA apps, only the first month started at 1/8/15/22. After that the numbers kept climbing by about 4 a month, all the way to 51/58/65/72. The AU apps were already correct.
- **Fix:** Every month in every app now runs **1/8/15/22 through 7/14/21/28**.

## 3. Calendar Decoder
The decoder used to say only "day of the week." It now explains all four numbers:

| Number | Meaning |
|---|---|
| 1st | Your day in **Week 1** (Days 1–7) |
| 2nd | The same day in **Week 2** (Days 8–14) |
| 3rd | The same day in **Week 3** (Days 15–21) |
| 4th | The same day in **Week 4** (Days 22–28) |

It also adds that the numbers are always 7 days apart, so each row lands on the same weekday. For example, if you start the month on a Monday, 1/8/15/22 is every Monday.

## 4. Every meal opens a recipe
- Every square in the 28-Day Schedule is now a button: breakfast, lunch, dinner and the Seal.
- Under each table it says *"Click on a meal to see the recipe."* Tap a meal and its recipe appears there, and the square you tapped is highlighted.
- Each recipe serves 1 and has:
  - a meal label
  - an ingredient list with measurements (the AU apps also show grams)
  - numbered steps
- **The PDFs only had 2–3 recipes per month**, about 200 in total. The tables list about **1,930 different meals**, so I wrote the rest. Each one is built from how its grain, vegetable, protein and Seal are cooked:
  - grain water ratios and cook times
  - bean soak and simmer times
  - roast, steam, sauté or braise for the vegetables
  - brews, stewed fruit and date truffles for the Seals
- When a meal matches one of your original guide recipes, that recipe's text also shows at the bottom as **"From the guide."**
- Your original "Regional Tetralty Recipes" cards are still on each month, unchanged.

## 5. Shopping list for X people
- The title now reads **"Shopping list for [ X ] people."** X is a number box with arrows; you can also type a number from 1 to 50.
- **Every amount was recalculated from the month's actual menu.** The total counts:
  - each row of the schedule 4 times, once per week
  - breakfast, lunch and dinner
  - **two Seals a day**, one after lunch and one after dinner, as the guide says
- Amounts multiply as you change X. The app remembers the number between visits and uses it for every month.
- **Units:**
  - USA apps use lb/oz and cups.
  - AU apps use kg/g and mL.
  - Fruit and vegetables bought whole show a count plus a rough weight, for example "Bell peppers: 3 (≈1 lb)."
  - Herbs are in bunches, garlic in cloves or heads, spices in tsp or tbsp.
- **Groups:** Grains, Proteins, Produce, Fruit, Nuts & Seeds, Herbs & Spices, Pantry.
- **Why the old lists looked so big:** they never said how many people they were for. Now the default is 1 person.
- **Heads-up:** the old lists had regional notes, like "Grapefruit (Texas Star)," that aren't in the new lists. The new lists only include what the menu actually uses.

## Still open
- The PDFs still have the wrong numbers after month 1, the short Calendar Decoder, the New England June typo, and only 2–3 recipes per month.
- I wrote the new recipes from standard cooking methods. They're worth a skim to make sure they sound like your voice.
