# Loan EMI Calculator

**Calculate monthly EMI, total interest and total payment for any loan.**

[![Live](https://img.shields.io/badge/Live-emi-calculator-0F766E?style=for-the-badge)](https://sarfaraz-ahmad-sa.github.io/emi-calculator/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

Enter the loan amount, annual interest rate and tenure. The calculator uses the standard reducing-balance EMI formula used by banks: EMI = P × r × (1+r)ⁿ ÷ ((1+r)ⁿ − 1).

## Features

- Monthly EMI with paisa precision
- Total interest and total payment
- Tenure in months or years
- Live results as you type
- Works for PKR, USD, AED or any currency

## Live demo

**https://sarfaraz-ahmad-sa.github.io/emi-calculator/**

## How to use

Enter the loan amount, annual interest rate and tenure. Choose whether the tenure is in months or years — the EMI updates instantly.

## Privacy

- Runs entirely in your browser — nothing is uploaded to any server.
- No signup, no tracking scripts, no cookies.
- Works offline after the first load.

## Tech

Plain HTML, CSS and JavaScript in a single `index.html`. No build step, no dependencies.

## Run locally

```bash
python3 -m http.server 8080
# open http://localhost:8080
```

## Related tools

- [SEEF Tools hub — 123 free browser tools](https://sarfaraz-ahmad-sa.github.io/seef-tools/)
- [OpenReportOps](https://github.com/sarfaraz-ahmad-sa/OpenReportOps) — reporting analysis toolkit with an MCP server
- [sql-server-health-kit](https://github.com/sarfaraz-ahmad-sa/sql-server-health-kit) · [mysql-health-kit](https://github.com/sarfaraz-ahmad-sa/mysql-health-kit)
- [env-doctor](https://github.com/sarfaraz-ahmad-sa/env-doctor) · [laravel-production-checklist](https://github.com/sarfaraz-ahmad-sa/laravel-production-checklist)

## License

[MIT](LICENSE) © Sarfaraz Ahmad
