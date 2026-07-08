# Veritas Sales Intelligence Dashboard

An interactive sales analytics dashboard demonstrating how Veritas Data Solutions turns raw sales data into specific, actionable business recommendations.

## Overview

This dashboard showcases a complete BI engagement sample featuring:
- **$10M+ synthetic dataset** modeled on a Superstore-style retail operation
- **5 product categories × 4 regions × 3 customer segments × 24 months**
- **Auto-generated insights** that map data patterns to specific business actions
- **Interactive filtering** by time period, region, and product category

## Key Features

### 1. Sales Performance Overview
- KPI cards with period-over-period deltas (revenue, profit, margin, customers, AOV)
- Monthly sales trend with peak/trough annotations
- Revenue breakdown by U.S. region
- Top 10 products by revenue, bottom 10 by profit (loss-makers highlighted in red)

### 2. Profitability Analysis
- Margin by product category (benchmarked against portfolio average)
- Revenue vs. profit contribution by customer segment
- Visual distinction for products/categories below target margin

### 3. Customer Insights
- Customer tier segmentation (high-value, mid-tier, low-value)
- Repurchase rate metric
- Average order value by customer segment

### 4. Actionable Recommendations Section (The Differentiator)
**This is what sets Veritas apart from generic dashboards.** Each insight includes:
- **Color-coded severity**: 🟢 opportunity, 🟡 caution, 🔴 risk
- **Specific metric**: e.g., "Furniture margin 7.8% is 30%+ below portfolio average"
- **Concrete action**: e.g., "Cross-sell this category alongside higher-margin SKUs. Flag individual products below 10% for exit review."

Insight categories:
- Negative/low-margin products and categories
- Regional concentration risk
- Return rate outliers by region
- Segment growth/decline signals
- Customer tier concentration (dependency risk)
- Retention and repurchase gaps
- Loss-making product counts

## Live Demo

**URL**: [https://safirkassam.github.io/veritas-sales-dashboard/](https://safirkassam.github.io/veritas-sales-dashboard/)

## Technology Stack

- **Plotly.js 2.35.2** (loaded from CDN)
- **Vanilla JavaScript** (no frameworks, zero build step)
- **Responsive CSS Grid** (mobile-friendly)
- **Single-file deployment** (self-contained HTML)

## Data Source

Synthetic dataset designed to mirror real-world retail/e-commerce patterns:
- Seasonal trends (Q4 holiday boost)
- Realistic margin variation by category (technology: 18%, appliances: -2% to 8%)
- Customer behavior (70% repeat purchasers)
- Regional performance variation
- Product-level granularity within categories

**Attribution**: Based on the publicly available [Superstore dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) structure, but regenerated with synthetic data for demonstration purposes.

## Customization

### Replace with Your Own Data

1. **Open `index.html`** and locate the dataset generation code (starting around line 150):
   ```javascript
   const CATEGORIES = ["Technology","Office Supplies",...];
   const REGIONS = ["West","East","Central","South"];
   const SEGMENTS = ["Corporate","Consumer","Home Office"];
   ```

2. **Replace or modify the data structure**:
   - The dashboard expects records with: `date`, `month`, `region`, `category`, `segment`, `sales`, `profit`, `orders`, `customer`, `returnRate`
   - You can import CSV/JSON and transform it into this shape
   - Adjust `CAT_BASE`, `REG_W`, `SEG_W` arrays to match your volume

3. **Update insight thresholds** (in `generateInsights()` function):
   - Change margin benchmarks (currently 0.02 for "risk", 0.7× average for "caution")
   - Adjust repeat-rate targets (currently 0.55)
   - Modify segment growth thresholds (currently 0.20 for growth, -0.10 for decline)

### Change Branding

- **Colors**: Edit CSS variables in `:root` (line 8)
  - `--primary`: Main brand color (currently teal `#0b6b8a`)
  - `--accent`: Secondary accent (currently `#08c0b1`)
  - `--positive`, `--warning`, `--risk`: Semantic colors for insights

- **Logo/Title**: Update `<header>` markup (line 240)

- **Contact CTA**: Replace `veritasdatasolutions.ca` with your URL (lines 247, 420)

## Deployment

### GitHub Pages
```bash
git clone https://github.com/YOUR_USERNAME/veritas-sales-dashboard.git
cd veritas-sales-dashboard
# Enable Pages in repository settings (main branch, / root)
git push origin main
```

### Squarespace Embed
See `SQUARESPACE-EMBED.html` for iframe code:
```html
<iframe src="https://safirkassam.github.io/veritas-sales-dashboard/" 
        width="100%" height="1400px" 
        style="border:none;overflow:hidden;" 
        scrolling="no"></iframe>
```

## Performance

- **Load time**: < 2 seconds (single HTML file, ~37KB)
- **Rendering**: All charts client-side via Plotly.js
- **Interactivity**: Instant filter response (no server round-trip)
- **Mobile**: Responsive breakpoints at 900px

## Browser Support

- Chrome 90+, Firefox 88+, Safari 14+, Edge 90+
- Requires JavaScript enabled
- Plotly.js handles WebGL fallback for older browsers

## License

This dashboard code is provided as a demonstration sample. Feel free to fork, modify, and deploy for your own use. The synthetic dataset is included for reference only.

## Support

For questions about adapting this dashboard for your business:
- **Website**: [veritasdatasolutions.ca](https://veritasdatasolutions.ca)
- **Email**: hello@veritasdatasolutions.ca
- **Services**: Custom BI dashboards, data analysis, predictive models

---

**Built by Veritas Data Solutions** · Turning messy data into clear decisions.
