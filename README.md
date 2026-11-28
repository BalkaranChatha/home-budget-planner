# Harbor — Home Payment Planner

A responsive, browser-based mortgage estimate and monthly budget snapshot built with HTML, CSS, and JavaScript. It runs without a server, package installation, external assets, or account connections.

## Features

- Estimate principal and interest from home price, down payment, rate, and loan term
- Add estimated property tax, homeowners insurance, mortgage insurance, and HOA fees
- View a monthly payment breakdown, total interest over the selected term, and down payment percentage
- Compare the estimated payment with entered take-home income and other monthly expenses
- Responsive layout and accessible form labels
- Reset to sample values with one click

## Run locally

Open `index.html` in a modern web browser. The calculator updates as you change the fields. No personal financial information is sent or saved by this demo.

## Calculation notes

The principal-and-interest estimate uses the standard fixed-rate amortizing loan formula, based on the principal, monthly interest rate, and number of monthly payments. Taxes and insurance are entered as annual amounts and divided by 12; mortgage insurance and HOA fees are entered as monthly amounts. The total estimate adds these items to principal and interest.

This is a planning estimate only. Actual payments can differ based on lender terms, escrow, taxes, insurance, mortgage insurance, fees, and other costs. The app does not provide a loan offer or financial advice.

## Project roadmap

This first version focuses on mortgage estimates and a simple budget snapshot. A future version could add budgeting tools and account connections through a secure financial-data provider. This demo does not connect to bank or financial accounts.

## Files

```text
home-budget-planner/
├── index.html
└── README.md
```
