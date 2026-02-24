# Track Expense 💰

A **free, open-source Personal Finance Management PWA** built with React 18.

## Features

### 📊 Dashboard
- Welcome screen with date/day
- Annual spending overview (Jan–Dec bar chart)
- Monthly summary: Total Expenses, Credit Card Bills, EMIs, Fixed Spends
- Net Balance (Income – Expenses)
- Expandable Total Savings with individual bank balances
- EMI Pending Status (auto-calculated)
- Credit Card Due Status

### 💸 Expense Tracking
- **Other Expenses** - Category, amount, payment mode, bank selection
- **Credit Cards** - Card number, total/min due, due date, payment tracking
- **EMI** - Auto-propagation from start to end date, monthly tracking, pending count
- **Grocery** - Bought vs Need to Buy, camera access, expiry date tracking
- **Fixed Spend** - Maid, Milk, Paper, Electricity, Internet, Gas (auto-repeatable, customizable)
- Year/Month/Date filters on all expense views
- Edit and delete capability on all items

### 🏦 Savings
- Multi-bank account tracking
- Add/Edit/Delete bank accounts
- Inline balance editing
- Last updated date tracking

### 👁️ View Savings
- Total savings across all banks
- Individual bank balance bars with percentage breakdown
- Real-time updated values reflecting all deductions

### 📈 Reports
- **Monthly Report** - Total spent, category breakdown, budget vs actual
- **Yearly Overview** - Bar chart of monthly spending trends
- Category-wise analysis
- Export to CSV

### ⚙️ Settings
- Manage Banks (Add/Edit/Delete)
- Manage Categories
- Manage Payment Methods
- Manage Fixed Spend Categories
- UI Color customization (accent + background)
- Currency symbol
- Monthly budget setting
- Data backup/restore (JSON export/import)
- Reset all data

### 🔄 Sync Logic
When an expense, EMI, or credit card is paid via:
- Debit Card, GPay, UPI, Net Banking, Bank Transfer
→ The respective bank balance is automatically deducted
→ Dashboard reflects updated totals in real-time

### 📱 EMI Auto-Propagation
- Set start date, end date, and monthly amount
- System auto-generates an entry for each month
- Each entry trackable as Paid/Unpaid
- Pending count auto-calculated
- Progress bar shows completion

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18 (CDN) |
| Styling | Custom CSS Variables (themeable) |
| Fonts | DM Sans + Space Mono (Google Fonts) |
| Storage | localStorage (persistent) |
| PWA | Service Worker + Web App Manifest |
| Deployment | Any static host (Vercel, Netlify, GitHub Pages) |

## Deployment

### Vercel (Recommended)
1. Push this folder to a GitHub repository
2. Import the repo in [Vercel](https://vercel.com)
3. Set output directory to the project root
4. Deploy — it's instant!

### Local Development
Simply open `index.html` in a browser. No build step needed.

### GitHub Pages
1. Push to GitHub
2. Go to Settings → Pages → Source: main branch
3. Your app is live!

## Data Architecture

All data stored in `localStorage` under key `track_expense_data`:

```
{
  expenses: [...],      // Other expenses
  emis: [...],          // EMIs with auto-propagated entries
  creditCards: [...],   // Credit card tracking with payments
  groceries: [...],     // Grocery items (bought + need to buy)
  fixedSpends: [...],   // Fixed monthly spends
  savings: [...],       // Bank accounts with balances
  settings: {...},      // App configuration
  income: {...}         // Monthly income by year-month key
}
```

## File Structure

```
track-expense/
├── index.html       # Complete app (single-file React)
├── manifest.json    # PWA manifest for installability
├── sw.js            # Service worker for offline support
└── README.md        # This file
```

## License

MIT — Free and open source.
