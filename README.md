# 📦 Supply Chain Analysis

Python analysis of 100 SKUs across Skincare, Haircare and Cosmetics — covering product mix, stock levels, transport costs, revenue and ML profit/loss prediction.

---

## Sections

| # | Notebook Section | What it covers |
|---|-----------------|----------------|
| 1 | Imports & Setup | Libraries + colour palette |
| 2 | Load & Preview Data | Read CSV, shape, describe |
| 3 | Feature Engineering | Compute `Total Cost`, `Profit`, `Profit Margin` |
| 4 | Product Type Charts | Pie (SKU count) + Donut (revenue share) |
| 5 | Stock Level Analysis | Bar (avg stock) + Box plot (distribution) |
| 6 | Transportation Cost | Bar by mode, bar by carrier, donut by route |
| 7 | Revenue Analysis | Grouped bar, horizontal bar, line, scatter |
| 8 | Profit/Loss Prediction | Random Forest ML — predict, evaluate, feature importance |
| 9 | Key Insights Summary | Printed summary of all findings |

---

## Visualisations

- 🥧 **Pie** — product type mix by SKU count
- 🍩 **Donut** — revenue share, route cost share, P&L split
- 📊 **Bar** — stock levels, transport costs, revenue vs cost
- 📈 **Line** — revenue across SKUs, predicted profit per SKU
- 🔵 **Scatter** — revenue vs manufacturing cost, actual vs predicted profit

---

## Quick Start

```bash
# 1. Clone
git clone https://github.com/your-username/supply-chain-analysis.git
cd supply-chain-analysis

# 2. Install dependencies
pip install pandas numpy matplotlib scikit-learn notebook

# 3. Place dataset
cp your_path/supply_chain_data.csv .

# 4. Open notebook
jupyter notebook supply_chain_analysis.ipynb
```

Then run all cells: **Kernel → Restart & Run All**

---

## Dataset Columns Used

| Column | Description |
|--------|-------------|
| `Product type` | skincare / haircare / cosmetics |
| `Revenue generated` | Total revenue per SKU ($) |
| `Stock levels` | Units currently in stock |
| `Manufacturing costs` | Cost to produce ($) |
| `Shipping costs` | Cost per shipment ($) |
| `Costs` | Transportation cost ($) |
| `Transportation modes` | Road / Rail / Air / Sea |
| `Shipping carriers` | Carrier A / B / C |
| `Routes` | Route A / B / C |
| `Location` | Mumbai / Kolkata / Delhi / Bangalore / Chennai |

**Engineered features**

| Feature | Formula |
|---------|---------|
| `Total Cost` | Manufacturing + Shipping + Transport |
| `Profit` | Revenue − Total Cost |
| `Profit Margin` | Profit / Revenue × 100 |

---

## Results

| Product | Revenue | Profit | Avg Stock |
|---------|---------|--------|-----------|
| Skincare | $241,628 | $217,243 | 40.2 units |
| Haircare | $174,455 | $155,278 | 48.4 units |
| Cosmetics | $161,521 | $146,878 | 58.6 units |

| Transport Mode | Cost |
|----------------|------|
| Road | $16,048 |
| Rail | $15,169 |
| Air | $14,605 |
| Sea | $7,103 |

**Net profit across all 100 SKUs: $519,399**

---

## Tech Stack

`pandas` · `numpy` · `matplotlib` · `scikit-learn`

---

## License

MIT
