# Spot vs Contract – reasoning

Numbers come from `case_study.ipynb`.

## Task 1

### What I did

I calculated a total cost per unit for every order:

**price + transport / quantity + storage cost per day × days in storage + write-off if expired**

Prices are very different between materials, so I divided by the reference price (average of the 3 benchmark prices). Then I compared Spot with Contract inside each category.

Cleaning: I kept 111 of 165 lines.
- I fixed 2 material codes with the wrong format (`MAT-01004`, `MAT-01015`).
- I removed services and UNKNOWN materials. They have no shelf life or storage cost.
- I removed 3 Spot orders that were bigger than the whole warehouse of their center. I think they are data errors.
- I removed a few rows with a missing value, a wrong center, or a date out of scope.

Assumptions for what was not given:
- **Write-off:** if a batch stays longer than its shelf life, I count its value as lost. I also checked the result with no write-off at all.
- **Capacity:** shared by everything stored in the center at the same time.

### Claim 1 – Spot works for packaging and spare parts, not for raw materials

| Category | Price vs reference (Spot) | Total cost vs reference (Spot / Contract) | Spot orders cheaper than Contract | Total vs Contract |
|---|---|---|---|---|
| Raw Materials | 0.85 | 2.04 / 1.10 | 3 of 17 | −$287k |
| Packaging | 0.84 | 0.97 / 1.04 | 11 of 13 | +$41k |
| MRO / Spare Parts | 0.83 | 0.93 / 1.04 | 10 of 10 | +$39k |

Spot gets about 15% off the price in all categories. Raw materials bought Spot stay ~116 days in storage, but they only last ~65 days, so 14 of 17 orders expired. Packaging and spare parts last years and are cheap to store, so the discount is kept.

Example, PO10078-S (Soybean Meal):
- Costs per unit: $15.79 price + $0.96 transport + $7.80 storage (0.051 × 153 days) + $16.75 write-off.
- The write-off applies because it stayed 153 days and the shelf life is 85.
- Total: **$41.30 per unit**, against ~$21.68 for a Contract order. On 3,067 units that is about −$60k.

Even with no write-off cost, Spot raw materials are not cheaper than Contract (1.11 vs 1.10). The storage cost alone eats the discount.

**Limits:**
- There are few orders per category.
- The benchmark only covers January to June.
- I don't know why the Spot stock stayed so long.

### Claim 2 – Spot stock takes most of the storage

Spot is 37% of the units bought but 73% of the storage used over time (quantity × days), because Spot stock stays 4–5 times longer. So Spot buying takes capacity that regular orders may need. The 3 orders I removed were each bigger than the whole warehouse, so they could not have fit if they were real.

**Limit:** this sample is not the full inventory, so I can't say when a warehouse is actually full.

### Questions for the buyers

- Are the 3 very big orders real?
- Is DaysInStorage for the whole batch or an average?
- What happens with expired material?
- Is capacity one shared space or separate zones?

## Task 2 – Data model

I would keep it simple: one main table of purchases, plus reference tables around it.

| Table | One row per | Main fields |
|---|---|---|
| purchases | PO line | material, center, supplier, date, buying mode, quantity, price |
| purchase_costs | cost of a PO line | PO line, cost type (transport, storage, write-off…), amount |
| materials | material | category, shelf life, storage cost per day, valid from / to |
| centers | center | name, business unit, capacity, valid from / to |
| reference_prices | price per material, center and date | price type (previous, planned…), price, date |

Why:
- **New cost components:** costs are stored as rows, not columns, so a new cost type doesn't change the tables.
- **New centers, categories or business units:** these are just new rows in the reference tables.
- **History:** the valid from / to dates keep it when shelf life, storage cost or capacity change.
- **Combining with other data:** everything joins on the same keys (material and center).

Questions that would change the model:
- Is BatchNumber unique? I found some repeated.
- Does DaysInStorage come from stock movements in SAP? If so, I would store the movements.
- Is capacity per center or per type of storage?

**Tools:** SQL in the lakehouse to build the tables, a Python notebook for the analysis, and Excel or Power BI to share results with the buyers.
