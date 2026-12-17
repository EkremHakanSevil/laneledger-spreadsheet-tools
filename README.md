<p align="center"><img src="screenshots/logo.png" width="140" alt="LaneLedger Co. logo"></p>

# LaneLedger: Spreadsheet Tools for Small Businesses

Four Excel / Google Sheets tools for small online sellers and service businesses. The workbooks are generated from Python code and tested automatically. Each tool has its own repository with screenshots, documentation and a working demo.

## Tools

| | Tool | Repository & demo |
|---|---|---|
| <img src="screenshots/business-acquisition-deal-analyzer/01_hero.jpg" width="220" alt="Business Acquisition Deal Analyzer"> | **Business Acquisition Deal Analyzer**<br>SDE normalization, valuation range, maximum supportable price, SBA-style loan & DSCR checks, offer scenarios and 10-year IRR | [business-acquisition-deal-analyzer](https://github.com/EkremHakanSevil/business-acquisition-deal-analyzer) |
| <img src="screenshots/cash-flow-forecast/01_hero.jpg" width="220" alt="13-Week Cash Flow Forecast"> | **13-Week Cash Flow Forecast**<br>Weekly cash forecast with a recurring-items engine, late-payer receivables, payables, automatic credit line, Best / Base / Worst scenarios and a runway dashboard | [cash-flow-forecast-template](https://github.com/EkremHakanSevil/cash-flow-forecast-template) |
| <img src="screenshots/pressure-washing-toolkit/01_hero.jpg" width="220" alt="Pressure Washing Business Toolkit"> | **Pressure Washing Business Toolkit**<br>Quote calculator with real job cost & profit, jobs pipeline, client CRM with re-wash reminders, expenses and dashboard | [pressure-washing-business-toolkit](https://github.com/EkremHakanSevil/pressure-washing-business-toolkit) |
| <img src="screenshots/seller-profit-tracker/01_hero.jpg" width="220" alt="Seller Profit Tracker"> | **Seller Profit Tracker**<br>Real profit after platform fees, break-even and target-margin pricing, sales log and yearly dashboard | [seller-profit-tracker](https://github.com/EkremHakanSevil/seller-profit-tracker) |

## How they were built

| Area | Details |
|---|---|
| Generation | Python + `openpyxl`: styling, data validation, conditional formatting, charts and thousands of formulas written from code |
| Testing | Headless LibreOffice recalculation, plus hand-checked cases for the key calculations |
| Compatibility | Works in both Microsoft Excel and Google Sheets |
| Design | Logo and images made with HTML/CSS and rendered with Playwright |

**AI-assisted:** Built in collaboration with Anthropic's Claude. I directed the decisions and reviewed and tested every workbook; Claude helped with research, code generation, design and copywriting.

---
*These repositories contain documentation, screenshots and demos. The full workbooks are not included.*
