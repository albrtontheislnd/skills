---
name: nutrition-facts-recipe
description: Estimate FDA-style Nutrition Facts for a recipe by resolving each ingredient with mcp-opennutrition, aggregating nutrient values, and falling back to authoritative web sources when the MCP data is unavailable, incomplete, or ambiguous.
version: 1.0.0
author: Albert
license: MIT
metadata:
  hermes:
    category: health
    tags: [nutrition, recipes, calories, nutrition-facts, FDA, food-data]
    related_skills: []
    requires_tools: [web_search, web_extract]
---

# Recipe Nutrition Facts

Estimate nutrition information for a user-provided recipe and present it as a Markdown table modeled on the U.S. Food and Drug Administration (FDA) Nutrition Facts label.

This is an estimate, not medical or dietary advice. Results depend on the ingredient interpretation, brand, preparation state, edible portion, and serving size.

## When to Use

Use this skill when the user asks for nutrition information, calories, macros, or a Nutrition Facts label for:

- A recipe or list of ingredients.
- A homemade dish or meal.
- A recipe's total nutrition or per-serving nutrition.
- A comparison of recipe nutrition after changing ingredients or quantities.

Use it even when the user does not explicitly say "Nutrition Facts" but provides a recipe and asks how nutritious it is.

Do not present a precise result when the ingredient quantities or serving definition are too ambiguous. Ask a focused clarification question first when a reasonable interpretation cannot be made.

## Required Data Source Order

### 1. Primary source: `mcp-opennutrition`

The `mcp-opennutrition` MCP server is the required first source for every food or nutrition lookup. Always use it before web research.

Available tools:

- `search-food-by-name` — search by common, brand, alternate, or partial food name.
- `get-food-by-id` — retrieve the selected food after search, using its `fd_...` ID.
- `get-food-by-ean13` — retrieve a packaged food when the user supplies a 13-digit EAN-13 barcode.

Request at least these fields when supported:

```text
calories, protein, carbohydrates, total_fat, saturated_fats, trans_fats,
cholesterol, sodium, dietary_fiber, total_sugars, added_sugars,
vitamin_d, calcium, iron, potassium
```

The server's nutrition values are reported in `nutrition_100g`. Treat them as values per 100 g unless the returned record explicitly documents a different basis. Inspect `serving`, `package_size`, `type`, `labels`, and `ingredients` when choosing a match, but do not confuse a food's serving metadata with its `nutrition_100g` basis.

### 2. Active MCP recovery

If the expected MCP result is missing, null, incomplete, or a poor match, actively try to resolve it before using the web:

1. Normalize the ingredient name: remove preparation words that do not identify the food, expand common abbreviations, and separate brand/product descriptors from the base food.
2. Search alternate forms and synonyms, such as singular/plural forms, raw versus cooked forms, and generic versus branded names.
3. Use `page` pagination with `search-food-by-name` when the first page does not contain a suitable match. Continue until the likely candidates are found or the available results are exhausted.
4. If a search result supplies an `fd_...` ID, call `get-food-by-id` to retrieve the complete record and requested nutrient fields.
5. For a barcode, use `get-food-by-ean13` rather than a name search.
6. Select the closest match based on food identity, raw/cooked state, fat level, brand, and preparation. Do not silently substitute a materially different food.

An MCP response is not adequate if it lacks one or more nutrients needed for the requested label, has no usable quantity basis, returns only an unrelated candidate, or conflicts materially with the ingredient description. Record the issue and continue to the fallback process below.

### 3. Web fallback when MCP cannot provide a reliable result

If MCP retries do not produce a reliable ingredient match or complete nutrition data, actively use the available web tools (`web_search` and `web_extract`) rather than stopping or guessing.

For each unresolved ingredient:

1. Search for the exact ingredient, quantity basis, and preparation state. For packaged foods, include the brand and product name; for a barcode, include the barcode.
2. Prefer sources in this order:
   - FDA or an official government nutrition/labeling source.
   - USDA FoodData Central or another official public food-composition database.
   - The manufacturer's official nutrition label or product page.
   - A reputable nutrition database with a clearly stated serving or 100 g basis.
3. Use `web_extract` to inspect the source page rather than relying only on a search-result snippet.
4. Verify the serving size or per-100-g basis, preparation state, and units before using the values.
5. Convert the values to the same per-gram basis used for the MCP data.

Never invent a value merely because a nutrient is commonly present. If a fallback source does not provide a requested nutrient, mark it as unavailable and explain how that affects the result. Keep a source note for every ingredient resolved through the web, including the source name and URL when available.

## Procedure

### Step 1 — Understand the recipe and serving definition

Parse the user's recipe into ingredients, amounts, units, and preparation states. Preserve details such as:

- Raw, cooked, drained, dry, frozen, canned, or roasted state.
- Skin-on versus peeled and bone-in versus boneless.
- Brand, product type, fat percentage, and flavoring.
- Whether a listed amount is edible weight or includes waste, liquid, shell, or bone.

If the recipe states the number of servings, use it. If it does not, calculate and report the whole-recipe total, then ask the user for the number of servings if a per-serving label is wanted. Do not assume that an arbitrary serving count is authoritative.

If a quantity is given in volume, convert it to grams using the best available food-specific conversion. Do not treat every milliliter as one gram. If no defensible conversion is possible, ask the user for a weight or clearly label the result as a volume-based estimate.

### Step 2 — Resolve every ingredient

Use the Required Data Source Order for each ingredient. Maintain an internal ingredient ledger containing:

| Ingredient | Interpreted amount (g) | Selected food/source | Data basis | Confidence |
|---|---:|---|---|---|

Do not omit an ingredient without saying so. If an ingredient is negligible or contributes no meaningful nutrition, state that it was considered and why.

### Step 3 — Scale and aggregate deterministically

For each ingredient and nutrient:

```text
ingredient nutrient = nutrition per 100 g × ingredient grams ÷ 100
```

Sum each nutrient across all ingredients to obtain the whole-recipe total. If the recipe has `N` servings:

```text
per-serving nutrient = whole-recipe nutrient ÷ N
```

Do not add nutrition from optional garnishes or substitutions unless the user includes them. If the user gives a range, calculate a range or ask which quantity to use.

Use the food record's nutrient names with these preferred mappings:

| Label nutrient | MCP field |
|---|---|
| Calories | `calories` |
| Total Fat | `total_fat` |
| Saturated Fat | `saturated_fats` |
| Trans Fat | `trans_fats` |
| Cholesterol | `cholesterol` |
| Sodium | `sodium` |
| Total Carbohydrate | `carbohydrates` |
| Dietary Fiber | `dietary_fiber` |
| Total Sugars | `total_sugars` |
| Includes Added Sugars | `added_sugars` |
| Protein | `protein` |
| Vitamin D | `vitamin_d` |
| Calcium | `calcium` |
| Iron | `iron` |
| Potassium | `potassium` |

Check units from the returned record or source before summing. Normalize mass units consistently; in particular, do not add milligrams to grams without conversion. If a source uses a different nutrient name, document the mapping used.

### Step 4 — Calculate FDA-style Daily Values

For each nutrient with a Daily Value, calculate:

```text
%DV = amount per serving ÷ Daily Value × 100
```

Use these FDA Daily Values for the standard 2,000-calorie label:

| Nutrient | Daily Value |
|---|---:|
| Total Fat | 78 g |
| Saturated Fat | 20 g |
| Cholesterol | 300 mg |
| Sodium | 2,300 mg |
| Total Carbohydrate | 275 g |
| Dietary Fiber | 28 g |
| Added Sugars | 50 g |
| Protein | 50 g |
| Vitamin D | 20 mcg |
| Calcium | 1,300 mg |
| Iron | 18 mg |
| Potassium | 4,700 mg |

Use `—` for `%DV` where no Daily Value is applicable or the data is unavailable. Do not calculate `%DV` for Calories, Total Sugars, or Trans Fat.

### Step 5 — Round for display

Keep full precision during aggregation and round only for display. Use practical label-style precision:

- Calories: nearest whole kcal.
- Grams: generally nearest whole gram; retain one decimal when the amount is below 1 g or when rounding would hide a meaningful result.
- Milligrams: nearest whole mg; retain one decimal only when necessary for a very small amount.
- Micrograms: nearest whole mcg, unless the source precision is lower.
- `%DV`: nearest whole percent.

Use `0 g` or `0 mg` only when the unrounded amount is genuinely zero or below a defensible display threshold. Do not turn unavailable data into zero.

## Output Format

If the user provided a serving count, show the label per serving. Otherwise show whole-recipe totals and explicitly say that serving-level values require a serving count.

Use this Markdown structure:

```markdown
## Nutrition Facts — [Recipe name]

**Servings:** [N, or "Whole recipe"]  
**Serving size:** [user-provided serving size, or "Not specified"]

| Nutrient | Amount per serving | % Daily Value* |
|---|---:|---:|
| **Calories** | **[number] kcal** |  |
| **Total Fat** | **[amount] g** | **[percent]%** |
| Saturated Fat | [amount] g | [percent]% |
| Trans Fat | [amount] g | — |
| **Cholesterol** | **[amount] mg** | **[percent]%** |
| **Sodium** | **[amount] mg** | **[percent]%** |
| **Total Carbohydrate** | **[amount] g** | **[percent]%** |
| Dietary Fiber | [amount] g | [percent]% |
| Total Sugars | [amount] g | — |
| Includes Added Sugars | [amount] g | [percent]% |
| **Protein** | **[amount] g** | **[percent]%** |
| Vitamin D | [amount] mcg | [percent]% |
| Calcium | [amount] mg | [percent]% |
| Iron | [amount] mg | [percent]% |
| Potassium | [amount] mg | [percent]% |

\* Percent Daily Values are based on a 2,000-calorie diet.
```

Include a short **Assumptions and sources** section after the table. It must state:

- How ingredient quantities and serving count were interpreted.
- Any raw/cooked or brand substitutions.
- Which ingredients came from MCP and which required web fallback.
- Missing nutrients, uncertainty, and limitations.
- Web source names and URLs for fallback values when available.

When no reliable result can be produced for an ingredient, provide the partial estimate only if it remains useful, label it clearly as incomplete, and identify the unresolved ingredient. Never claim the table is an official FDA label or laboratory analysis.

## Verification Checklist

Before responding, confirm:

- Every ingredient was resolved through MCP or explicitly documented as a web fallback/unresolved item.
- MCP was tried first, including alternate searches and pagination where appropriate.
- All ingredient quantities were converted to a common mass basis or clearly qualified.
- Values were scaled from the source basis before summation.
- Serving division was performed only when the serving count is known.
- Units are consistent and `%DV` uses the Daily Values above.
- Missing data is not silently represented as zero.
- The output is a Markdown table and includes assumptions, sources, and uncertainty notes.
