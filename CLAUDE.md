# CLAUDE.md

## Project Overview

**Dog Trainer Ads ROI Calculator** — A standalone, single-page HTML5 web application that helps dog trainers calculate the potential return on investment from advertising spend. Built by "The Digital Canine."

## Repository Structure

```
roi/
└── Dog Trainer ROI Calculator.html   # The entire application (HTML + CSS + JS)
```

This is a single-file project with no dependencies, no build system, and no external assets.

## Technology Stack

- **HTML5** with embedded CSS and JavaScript
- No frameworks, libraries, or package managers
- Self-contained — all styles, scripts, and assets (base64-encoded logo) are inline

## How to Run

Open `Dog Trainer ROI Calculator.html` directly in any modern web browser. No server or build step required.

## Architecture

The application is organized into three sections within the single HTML file:

1. **CSS** (lines 7–199): Embedded styles using CSS Grid, Flexbox, responsive design (`max-width: 900px`), and a purple gradient theme (`#667eea` to `#764ba2`)
2. **HTML** (lines 200–284): Semantic markup with a header, six input fields, a calculate button, and a results display area
3. **JavaScript** (lines 286–330): A single `calculateROI()` function plus Enter-key event listeners on all inputs

### Calculator Formulas

| Metric | Formula |
|---|---|
| Monthly Leads | `adSpend / leadCost` (floored) |
| New Clients/Month | `monthlyLeads * conversionRate` (floored) |
| Monthly Revenue | `newClients * avgPackagePrice` |
| Monthly Profit | `monthlyRevenue * profitMargin` |
| Net Monthly Profit | `monthlyProfit - adSpend` |
| Lifetime Revenue | `newClients * clientLifetimeValue` |
| Lifetime Profit | `lifetimeRevenue * profitMargin` |
| ROI % | `(lifetimeProfit - adSpend) / adSpend * 100` |
| ROI Multiplier | `lifetimeProfit / adSpend` |

### Default Input Values

- Monthly Ad Spend: $500
- Cost Per Lead: $25
- Conversion Rate: 30%
- Average Training Package: $800
- Client Lifetime Value: $1,200
- Profit Margin: 60%

## Code Conventions

- **CSS classes**: kebab-case (`.input-group`, `.metric-label`, `.calculate-btn`)
- **HTML IDs**: camelCase (`#monthlyAdSpend`, `#leadCost`, `#newClients`)
- **Colors**: Hex values; green (`#10b981`) for positive results, red (`#ef4444`) for negative
- **No external dependencies**: Keep the application fully self-contained in a single file
- **DOM manipulation**: Direct `document.getElementById()` / `document.querySelectorAll()` — no frameworks

## Testing

There is no automated test suite. To verify changes manually:

1. Open the HTML file in a browser
2. Use the default values and click "Calculate ROI" — verify the results display correctly
3. Test edge cases: zero values, empty inputs, very large numbers
4. Check that net profit shows green when positive and red when negative
5. Confirm the Enter key triggers calculation from any input field
6. Test on mobile viewport widths to verify responsive layout

## Build & Deploy

No build step. The file can be deployed by serving it from any static host or sharing it directly.

## Important Notes for AI Assistants

- This is a **single-file application** — all changes (markup, styles, logic) happen in `Dog Trainer ROI Calculator.html`
- The filename contains spaces; always quote it in shell commands: `"Dog Trainer ROI Calculator.html"`
- The logo image in the header is a base64-encoded PNG embedded in an `<img>` `src` attribute — do not attempt to reference an external file for it
- There is no `.gitignore`, no CI/CD, and no linting configuration
- Keep the application self-contained with zero external dependencies
