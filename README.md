# Baker's Percentage Calculator

Free tool: [The Yield Grid](https://theyieldgrid.com/baker-s-percentage-calculator/)

Scale a dough formula by baker's percentage — total dough mass, base flour, true hydration and prefermented flour — with the starter deconstructed the BBGA way instead of ignored.

## How the calculation works

Starter is split into its flour and water before anything else: `W_starter_flour_g = W_starter_g / (1.0 + starterHyd / 100.0)` and `W_starter_water_g = W_starter_g - W_starter_flour_g`. True total hydration is then `H_true_pct = ((W_water_added_g + W_starter_water_g) / (W_flour_base_g + W_starter_flour_g)) * 100.0`, and prefermented flour is `PFF_pct = (W_starter_flour_g / W_flour_total_formula_g) * 100.0`.

Weights normalize to grams via NIST multipliers: g 1.0, kg 1000.0, oz 28.349523125, lb 453.59237. In by-dough mode the solver reverse-scales from target yield: `W_net_g = loafCount * loafWeight`, grossed up for bench loss as `W_gross_g = W_net_g / (1.0 - benchLoss / 100.0)`, then base flour is `W_flour_base_g = W_gross_g / (P_sum / 100.0)` where P_sum is the total formula percentage.

## Worked examples

**True hydration with starter.** 450 g base flour, 300 g added water, 100 g starter at 100% hydration. The starter splits 50 g flour / 50 g water, so true hydration is (300 + 50) / (450 + 50) = **70.0%** — not the 66.7% the bowl alone suggests. Prefermented flour is 50 / 500 = **10.0%**.

**Reverse-scale two loaves.** Two 900 g loaves at 2% bench loss need 1,800 / 0.98 = **1,836.7 g** gross dough. For a formula summing to 171% (100 flour, 68 water, 2 salt, 1 yeast), base flour is 1,836.7 / 1.71 = **1,074.1 g**, water **730.4 g**, salt **21.5 g**.

## Thresholds and notes

- True hydration above 78.0% (without enough whole grain) triggers a dough handling warning; below 56.0% triggers a stiff-dough caution.
- Whole grain at or above 40.0% with hydration below 74.0% triggers whole-grain hydration guidance.
- Bench loss allowance spans 0% to 15%; 1 to 1,000 loaves at 50 g to 10,000 g each, or 10 g to 500,000 g base flour, with no intermediate rounding.
- Display rounding: grams and percentages to 1 decimal, kilograms to 3, ounces/pounds/yeast percentage to 2.
