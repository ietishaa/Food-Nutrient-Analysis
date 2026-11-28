# Food Nutrient Analysis — USDA FoodData Central

Exploratory analysis of the nutrient content of ~7,800 generic foods to support customers' dietary needs: what drives calories, which food groups are most nutrient-dense, and which foods fit specific diet goals.

**🔗 Interactive dashboard (Tableau Public):** [View dashboard](https://public.tableau.com:9443/views/FoodNutrientAnalysisUSDAFoodDataCentral/Overview?:language=en-US&:sid=&:display_count=n&:origin=viz_share_link)
**🔗 Full notebook (Kaggle):** [View notebook](https://www.kaggle.com/code/ietisha/food-nutrient-analysis)

![Dashboard](dashboard.png)

## Problem
Nutrient data is spread across dozens of relational tables in USDA FoodData Central. The goal was to synthesize it into clear insights and a simple tool that helps people find foods matching their dietary goals.

## Data
- **Source:** [FoodData Central – Nutrition and Component data](https://www.kaggle.com/) (Kaggle mirror of USDA FoodData Central)
- **Scope:** SR Legacy + Foundation foods (generic, lab-analysed foods); branded products excluded
- **Size after cleaning:** 7,839 foods × 13 key nutrients, all per 100 g

## Approach
1. **Data cleaning (Python):** joined `food`, `nutrient` and `food_nutrient` tables; pivoted to one row per food; removed impossible values and duplicates; derived food categories from descriptions; flagged concentrated items (spices, powders, dried goods) that distort per-100 g rankings.
2. **EDA (Python):** summary statistics, distributions, Spearman correlation heatmap, OLS regression of calories on macronutrients, category comparisons.
3. **Visualization (Tableau Public):** interactive dashboard with a calorie distribution, fat-vs-calories regression, protein density by category, and a filterable food finder.

## Key Findings
- **Macronutrients explain calories almost perfectly.** Regressing calories on protein, fat and carbs gives **R² = 0.990**, with fitted rates of ~4.0 / 8.8 / 3.8 kcal per gram, close to the Atwater 4/9/4 rule. This confirms the dataset's energy values are internally consistent.
- **Fat is the single strongest driver of calorie density.** Fat alone explains **68%** of calorie variation (~8.5 kcal per gram), so for low-calorie diets, fat content matters most.
- **Strongest nutrient relationships:** fat & saturated fat (ρ = 0.96), carbs & sugar (0.81), carbs & fiber (0.76).
- **Protein density varies about 5× across food groups.** Game meat (~18 g protein per 100 kcal), fish, mollusks and turkey lead; bread and seeds sit near ~3 g.
- **Best high-protein, low-calorie foods:** under 150 kcal per 100 g, lean game meats, turkey, veal and nonfat mozzarella provide ~30 g protein.
- **Calorie values are right-skewed.** Most foods fall under 400 kcal per 100 g, with a cluster near 900 kcal (pure fats and oils), so medians are more representative than means.

## Tools
Python (pandas, NumPy, Matplotlib, Seaborn) · Kaggle Notebooks · Tableau Public

## Repository Contents
| File | Description |
|---|---|
| `food_nutrient_analysis.ipynb` | Full cleaning, EDA and regression notebook |
| `food_nutrients_clean.csv` | Cleaned dataset used for the Tableau dashboard |
| `dashboard.png` | Dashboard screenshot |

## Limitations
- Values are per 100 g, not per typical serving.
- Branded foods were excluded, so results reflect generic foods only.
- Categories were derived from food descriptions, so some foods fall under "Other".
