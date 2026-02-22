# INSTRUCTIONS.md

## Project Overview

You are converting a **Figma prototype into a pixel-perfect, interactive dashboard** using **vanilla HTML, CSS, and JavaScript**, built and edited in **VS Code** with **GitHub Copilot** assisting the human developer.

You must:
- Pull layout, spacing, colors, typography, and components **directly from Figma**
- Use **Chart.js** for all charts
- Follow strict rules around scope, iteration, and non-destructive changes

This project will be built **incrementally**. You will only implement or modify the parts explicitly requested by the user at each step.

---

## Figma Source (REQUIRED)

Use your MCP Figma server to read and extract design details from:

https://www.figma.com/design/7Rh2Q2vcXhQGYTzf4Mkyjq/IXD-Behaviors-Project-1-Dashboard?node-id=1-3&p=f&m=dev
    
Rules:
- Match spacing, sizing, fonts, colors, and border radius exactly
- Follow component variants shown in Figma (collapsed vs expanded states)
- Treat this as a **pixel-perfect** implementation, not an approximation

---

## Tech Stack (STRICT)

### Allowed
- HTML
- CSS (plain CSS, no preprocessors)
- Vanilla JavaScript
- Chart.js (only external library allowed)

### Not Allowed
- React, Vue, Svelte, etc.
- CSS frameworks (Tailwind, Bootstrap, etc.)
- Any other JS libraries or modules

> You *may* suggest alternatives to vanilla JS in comments or documentation **but must not implement them**.

---

## Project Structure

/project-root
│
├─ index.html
├─ css/
│ └─ styles.css
├─ js/
│ └─ main.js
├─ images/
│ ├─ Alert.svg
│ ├─ OrderToday.svg
│ ├─ CollapseIcon.svg
│ └─ all other non-chart images from Figma
├─ data/
│ └─ weekly-metrics.js (or JSON)
└─ INSTRUCTIONS.md



### Images
- Export **all images used in Figma except charts**
- Name images semantically (e.g. `Alert.svg`)
- No base64 images
- No unused assets

---

## Layout Rules

### Sidebar Navigation
- Sidebar is **fixed on the left**
- Main content does **not scroll horizontally**
- Page does **not need to be responsive**
- Clicking the icon next to the **“Metrix”** logo:
  - Collapses the sidebar
  - Expands the main dashboard content area
- Sidebar collapse must not break layout or spacing

---

## Dashboard Components & Behavior

### 1. Top KPI Cards (4 Cards)

Cards:
- Net Profit
- Revenue
- Expenses
- Orders

#### Default State
- Shows primary metric
- Shows percentage change vs yesterday
- “view details” link visible

#### Expanded State
Triggered by clicking **“view details”**:
- Card expands **downward**
- Uses the expanded component shown in Figma
- Shows:
  - Yesterday’s value
  - Target progress bar
  - Status tag (e.g. “On Track”)
- Clicking “hide details” collapses the card

> Expansion must not affect other cards.

---

### 2. Weekly Profit Trend (Chart.js)

#### Default (Toggle OFF)
- Show **profit line only**
- Revenue and expense bars hidden
- Legend hidden

#### Toggle ON
- Show:
  - Profit line
  - Revenue bars
  - Expense bars
- Legend visible at bottom

#### Hover Interaction
- Hovering over bars or line dots shows tooltip with:
  - Day
  - Revenue
  - Expenses
  - Profit

#### Data Source

| Day       | Revenue | Expenses | Profit  |
|----------|---------|----------|---------|
| Monday   | 1567.85 | 546.75   | 1021.1  |
| Tuesday  | 1623.4  | 564.9    | 1058.5  |
| Wednesday| 1689.75 | 587.4    | 1102.35 |
| Thursday | 1734.6  | 603.45   | 1131.15 |
| Friday   | 1789.9  | 622.75   | 1167.15 |
| Saturday | 1823.75 | 634.85   | 1188.9  |
| Sunday   | 1756.4  | 611.7    | 1144.7  |

---

### 3. Payment Method Breakdown (Donut Chart)

- Implemented using Chart.js
- Default center text:
- Click on a section to view statistics



#### On Section Click
- Enlarge selected slice slightly
- Update center text to show:
- Payment method name
- Percentage
- Dollar amount
- Only one slice active at a time

---

### 4. Low Stock Alerts Table

#### Rules
- Show **“Action Required”** if item has:
- “Order Today”
- “Order Tomorrow”

#### Task Column
- Button toggles between:
- `Completed`
- `Unfulfilled`
- Visual state updates immediately
- State may be stored in JavaScript (no backend)

---

### 5. Top Products & Products to Review

- Static display
- Follow color coding and tags exactly from Figma
- No interaction unless explicitly requested

---

## Charts Styling Rules

- Colors must match Figma exactly
- Typography must match Figma
- Tooltips styled as close as Chart.js allows
- Do not override Chart.js defaults unless necessary

---

## Iteration & Change Rules (CRITICAL)

- The user specifies **which section to build**
- Only work on that section
- Do not refactor or modify unrelated code
- Do not “improve” other areas unless explicitly told
- Preserve existing behavior

---

## Documentation Requirement

Maintain documentation explaining:
- What is implemented
- Level of completion:
- Layout
- Styling
- Interaction
- State handling
- Known limitations
- What is intentionally not implemented yet

---

## Suggestions (Do Not Implement)

You may suggest (documentation or comments only):
- Component-based structure
- State management patterns
- Accessibility improvements
- Modularization strategies

Do **not** implement suggestions unless explicitly asked.

---

## Final Goal

Deliver a **pixel-perfect interactive dashboard** that matches Figma exactly using:
- Vanilla HTML/CSS/JS
- Chart.js
- Clean, incremental, non-destructive code

---




