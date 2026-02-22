# Finance & Accounting Automation Workflows

> **300+ production-ready n8n workflows** for automating invoicing, expense management, reconciliation, reporting, tax compliance, and every other finance function your team handles daily.

Whether you are a solo founder tracking expenses in a spreadsheet or a finance team reconciling thousands of transactions per month, these workflows eliminate manual data entry, reduce errors, and give you real-time visibility into your financial health.

---

## Integrations

[QuickBooks](https://quickbooks.intuit.com/) | [Xero](https://www.xero.com/) | [FreshBooks](https://www.freshbooks.com/) | [Wave](https://www.waveapps.com/) | [Stripe](https://stripe.com/) | [PayPal](https://www.paypal.com/) | [Square](https://squareup.com/) | [Plaid](https://plaid.com/) | [Brex](https://www.brex.com/) | [Ramp](https://ramp.com/) | [Expensify](https://www.expensify.com/) | [Bill.com](https://www.bill.com/) | [Wise](https://wise.com/) | [Mercury](https://mercury.com/) | [Google Sheets](https://sheets.google.com/)

---

## Table of Contents

1. [Invoicing & Billing](#invoicing--billing)
2. [Expense Management](#expense-management)
3. [Accounts Payable](#accounts-payable)
4. [Accounts Receivable](#accounts-receivable)
5. [Financial Reporting](#financial-reporting)
6. [Bank Reconciliation](#bank-reconciliation)
7. [Tax & Compliance](#tax--compliance)
8. [Budgeting & Forecasting](#budgeting--forecasting)
9. [SaaS Metrics](#saas-metrics)
10. [Payment Processing](#payment-processing)
11. [Treasury & Cash Flow](#treasury--cash-flow)
12. [Getting Started](#getting-started)

---

## Invoicing & Billing

Automate the full invoice lifecycle from creation through delivery and follow-up. These workflows handle recurring invoices, late-payment reminders, multi-currency billing, and automatic syncing between your CRM and accounting platform.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---------------|---------|--------------|-------------|------------|
| 1 | Auto-Generate Invoice from Closed Deal | CRM webhook | Stripe, QuickBooks, Google Sheets | Creates a QuickBooks invoice automatically when a deal is marked as closed-won in the CRM, maps line items, and logs to a master sheet | Medium |
| 2 | Recurring Invoice Scheduler | Cron (1st of month) | QuickBooks, Gmail | Generates and sends recurring monthly invoices for all active subscriptions, attaching PDF copies via email | Medium |
| 3 | Invoice Payment Received Notifier | Stripe webhook | Stripe, Slack, QuickBooks | Listens for Stripe payment-succeeded events, marks the QuickBooks invoice as paid, and posts a Slack notification | Low |
| 4 | Overdue Invoice Reminder Sequence | Cron (daily) | QuickBooks, Gmail | Checks for invoices past due by 7, 14, and 30 days and sends escalating reminder emails to customers | Medium |
| 5 | Multi-Currency Invoice Creator | HTTP webhook | Wise, QuickBooks, Google Sheets | Accepts invoice requests via webhook, fetches live exchange rates from Wise, creates the invoice in the local currency, and logs the conversion | High |
| 6 | Stripe Invoice to QuickBooks Sync | Stripe webhook | Stripe, QuickBooks | Syncs every new Stripe invoice to QuickBooks as a corresponding invoice record with matching line items and customer mapping | Medium |
| 7 | Invoice Approval Workflow | Email trigger | Gmail, Google Sheets, QuickBooks | Routes draft invoices for manager approval via email; upon approval, finalizes and sends the invoice from QuickBooks | Medium |
| 8 | Credit Note Generator | HTTP webhook | QuickBooks, Gmail | Creates a credit note in QuickBooks when a refund or adjustment is requested, emails the credit note PDF to the customer | Medium |
| 9 | Batch Invoice Generator from Spreadsheet | Google Sheets trigger | Google Sheets, QuickBooks, Gmail | Reads a batch of invoice rows from a Google Sheet, creates each invoice in QuickBooks, and emails them to respective clients | High |
| 10 | Invoice Line Item Validator | HTTP webhook | Google Sheets, Slack | Validates incoming invoice line items against a product catalog in Google Sheets and alerts on Slack if mismatches are found | Medium |
| 11 | Xero Invoice Auto-Creator | CRM webhook | Xero, Google Sheets | Creates Xero invoices when new project milestones are completed and tracks them in a Google Sheet | Medium |
| 12 | FreshBooks Time-Based Invoice | Cron (weekly) | FreshBooks, Google Sheets | Pulls tracked time entries from FreshBooks, groups by client, and generates weekly invoices automatically | Medium |
| 13 | Invoice PDF Archive to Google Drive | QuickBooks webhook | QuickBooks, Google Drive | Saves a PDF copy of every finalized invoice to a structured Google Drive folder organized by client and month | Low |
| 14 | Late Payment Interest Calculator | Cron (daily) | QuickBooks, Google Sheets | Calculates interest on overdue invoices based on configurable rates and updates a tracking spreadsheet | Medium |
| 15 | Proforma Invoice Generator | HTTP webhook | Google Sheets, Gmail | Creates proforma invoices from quote data, generates a PDF, and sends it to the prospective client for review | Medium |
| 16 | Invoice Dispute Tracker | Email trigger | Gmail, Google Sheets, Slack | Captures invoice dispute emails, logs them in a tracking sheet, and alerts the finance team on Slack | Medium |
| 17 | Automatic Invoice Numbering System | HTTP webhook | Google Sheets, QuickBooks | Maintains a sequential invoice numbering system across multiple entities using a centralized Google Sheet counter | Low |
| 18 | Subscription Upgrade Invoice Adjuster | Stripe webhook | Stripe, QuickBooks | Detects subscription upgrades in Stripe, calculates the prorated amount, and creates an adjustment invoice in QuickBooks | High |
| 19 | Consolidated Monthly Client Invoice | Cron (end of month) | Google Sheets, QuickBooks, Gmail | Aggregates all billable items for each client over the month and generates a single consolidated invoice | High |
| 20 | Invoice Status Dashboard Updater | Cron (hourly) | QuickBooks, Google Sheets | Pulls all invoice statuses from QuickBooks and updates a live dashboard spreadsheet with aging categories | Medium |
| 21 | Wave to QuickBooks Invoice Migration | Manual trigger | Wave, QuickBooks | Migrates all open invoices from Wave to QuickBooks with line item mapping and customer matching | High |
| 22 | Deposit Invoice Creator | HTTP webhook | Stripe, QuickBooks | Creates a deposit invoice for a percentage of the project total when a new contract is signed | Medium |
| 23 | Invoice Email Open Tracker | Email webhook | Gmail, Google Sheets | Tracks whether invoice emails have been opened using read receipts and logs engagement data to a spreadsheet | Low |
| 24 | Milestone-Based Invoice Trigger | HTTP webhook | Google Sheets, QuickBooks, Gmail | Triggers invoices when specific project milestones are completed, pulling amounts from a milestone schedule sheet | Medium |
| 25 | Invoice Tax Line Auto-Populator | HTTP webhook | QuickBooks, Google Sheets | Looks up the applicable tax rate based on customer location and product type, then populates the correct tax line on the invoice | Medium |
| 26 | Duplicate Invoice Detector | Cron (daily) | QuickBooks, Slack | Scans recent invoices for potential duplicates based on customer, amount, and date proximity, and alerts on Slack | Medium |
| 27 | PayPal Invoice Creator and Tracker | PayPal webhook | PayPal, Google Sheets | Creates PayPal invoices from a spreadsheet queue and tracks their payment status in real time | Medium |
| 28 | Client Self-Service Invoice Portal Sync | HTTP webhook | Google Sheets, QuickBooks | Syncs invoice data to a client-facing portal spreadsheet so clients can view their outstanding and paid invoices | Medium |
| 29 | Invoice Reminder with Payment Link | Cron (daily) | QuickBooks, Stripe, Gmail | Sends overdue invoice reminders that include a direct Stripe payment link for one-click payment | Medium |
| 30 | FreshBooks to Xero Invoice Sync | Cron (daily) | FreshBooks, Xero | Synchronizes invoices created in FreshBooks to Xero for teams transitioning between platforms | High |
| 31 | Retainer Invoice Auto-Deduct | Cron (monthly) | QuickBooks, Google Sheets | Deducts monthly hours from a client retainer balance, generates an invoice for overages, and updates the retainer tracker | High |
| 32 | Invoice Currency Conversion Logger | QuickBooks webhook | QuickBooks, Wise, Google Sheets | Logs the exchange rate used for every multi-currency invoice and flags significant rate deviations | Medium |
| 33 | Voided Invoice Handler | QuickBooks webhook | QuickBooks, Google Sheets, Slack | Detects voided invoices, updates tracking sheets, reverses revenue recognition, and notifies the finance team | Medium |
| 34 | E-commerce Order to Invoice Bridge | HTTP webhook | Stripe, QuickBooks | Converts e-commerce order confirmations into formal invoices in QuickBooks with shipping and tax details | Medium |
| 35 | Invoice Aging Report Generator | Cron (weekly) | QuickBooks, Google Sheets, Gmail | Generates a weekly invoice aging report (current, 30, 60, 90+ days) and emails it to the CFO | Medium |
| 36 | Partner Commission Invoice Creator | Cron (monthly) | Google Sheets, QuickBooks, Gmail | Calculates partner commissions from a sales sheet, generates commission invoices, and sends them for review | High |
| 37 | Automatic Late Fee Applier | Cron (daily) | QuickBooks, Gmail | Adds late fees to invoices past the grace period according to contract terms and notifies the customer | Medium |
| 38 | Xero Repeating Invoice Manager | Cron (weekly) | Xero, Google Sheets | Monitors and manages Xero repeating invoices, adjusting amounts based on updated pricing in a spreadsheet | Medium |
| 39 | Invoice Batch Payment Matcher | Cron (daily) | Plaid, QuickBooks | Matches batch bank deposits from Plaid to multiple outstanding invoices and marks them as paid in QuickBooks | High |
| 40 | Client Billing Summary Email | Cron (monthly) | QuickBooks, Gmail | Sends each client a monthly summary of all invoices, payments received, and current outstanding balance | Medium |
| 41 | Invoice Workflow Audit Logger | QuickBooks webhook | QuickBooks, Google Sheets | Logs every invoice state change (created, sent, viewed, paid, voided) to an immutable audit trail spreadsheet | Low |
| 42 | Smart Invoice Due Date Calculator | HTTP webhook | Google Sheets, QuickBooks | Assigns invoice due dates based on client payment history and risk tier, applying net-15 to net-60 terms dynamically | Medium |

---

## Expense Management

Track, categorize, approve, and reconcile expenses across your organization. From receipt capture to policy enforcement, these workflows keep spending under control.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---------------|---------|--------------|-------------|------------|
| 1 | Receipt Email Auto-Capture | Email trigger | Gmail, Google Sheets, Google Drive | Scans incoming emails for receipt attachments, extracts key data (vendor, amount, date), and logs to a spreadsheet while archiving the file | Medium |
| 2 | Expense Report Auto-Builder | Cron (end of month) | Google Sheets, Gmail | Compiles all logged expenses for each employee into a formatted monthly expense report and emails it for approval | Medium |
| 3 | Expensify to QuickBooks Sync | Expensify webhook | Expensify, QuickBooks | Syncs approved Expensify reports to QuickBooks as expense entries with correct category mapping and receipt attachments | Medium |
| 4 | Brex Transaction Categorizer | Brex webhook | Brex, Google Sheets, Slack | Categorizes new Brex card transactions based on merchant category codes and flags uncategorized items on Slack | Medium |
| 5 | Ramp Spend Alert System | Ramp webhook | Ramp, Slack, Google Sheets | Monitors Ramp card transactions in real time and sends Slack alerts when spending exceeds per-transaction or daily thresholds | Low |
| 6 | Expense Policy Violation Detector | HTTP webhook | Google Sheets, Slack, Gmail | Checks submitted expenses against company policy rules (max amounts, approved categories) and flags violations | High |
| 7 | Corporate Card Reconciliation | Cron (weekly) | Brex, QuickBooks, Google Sheets | Reconciles weekly Brex card statements against QuickBooks entries and highlights discrepancies in a report | High |
| 8 | Per Diem Calculator and Tracker | HTTP webhook | Google Sheets, Gmail | Calculates per diem allowances for business trips based on destination and duration, and tracks utilization | Medium |
| 9 | Mileage Expense Logger | HTTP webhook | Google Sheets, QuickBooks | Logs mileage expenses from a mobile form submission, calculates reimbursement at the current IRS rate, and creates a QuickBooks entry | Low |
| 10 | Duplicate Expense Detector | Cron (daily) | Google Sheets, Slack | Scans the expense log for potential duplicates based on amount, date, and vendor and notifies the finance team | Medium |
| 11 | Expense Approval Routing Engine | HTTP webhook | Google Sheets, Gmail, Slack | Routes expense approvals based on amount thresholds: auto-approve under $50, manager approval under $500, VP approval above | High |
| 12 | Ramp Receipt Matching Automator | Ramp webhook | Ramp, Google Drive, Slack | Matches uploaded receipts to Ramp transactions and pings employees on Slack for any unmatched transactions older than 3 days | Medium |
| 13 | Travel Expense Pre-Approval | HTTP webhook | Google Sheets, Gmail | Manages travel expense pre-approval requests, routing them through the correct approval chain based on estimated cost | Medium |
| 14 | Expense Category Spend Summary | Cron (weekly) | Google Sheets, Slack | Generates a weekly spend summary broken down by expense category and posts it to the finance Slack channel | Low |
| 15 | Employee Reimbursement Processor | Cron (bi-weekly) | Google Sheets, QuickBooks, Gmail | Processes approved reimbursable expenses, creates payment entries in QuickBooks, and notifies employees of upcoming reimbursement | Medium |
| 16 | Vendor Expense Aggregator | Cron (monthly) | Google Sheets, QuickBooks | Aggregates all expenses by vendor for the month to identify top spending relationships and negotiate better terms | Medium |
| 17 | Expensify Auto-Report Submitter | Cron (end of month) | Expensify, Slack | Reminds employees with unsubmitted Expensify reports to submit before the deadline, then auto-submits after the grace period | Medium |
| 18 | Department Budget vs Actual Expense Tracker | Cron (weekly) | Google Sheets, Slack | Compares actual department spending against budgeted amounts and sends variance alerts when spending exceeds 80% of budget | Medium |
| 19 | Subscription Expense Monitor | Cron (monthly) | Brex, Google Sheets, Slack | Identifies recurring subscription charges on corporate cards, detects new or changed subscriptions, and alerts the team | Medium |
| 20 | Expense Audit Trail Generator | HTTP webhook | Google Sheets, Google Drive | Creates a complete audit trail for every expense including timestamps, approvers, receipt links, and policy check results | Medium |
| 21 | Foreign Currency Expense Converter | HTTP webhook | Wise, Google Sheets | Converts foreign currency expenses to the home currency using the transaction-date exchange rate from Wise | Low |
| 22 | Out-of-Policy Expense Escalator | HTTP webhook | Google Sheets, Gmail, Slack | Automatically escalates out-of-policy expenses to senior management with full context and policy reference | Medium |
| 23 | Petty Cash Tracker | HTTP webhook | Google Sheets, Slack | Tracks petty cash disbursements, maintains a running balance, and alerts when the fund needs replenishment | Low |
| 24 | Expense Report PDF Generator | HTTP webhook | Google Sheets, Gmail, Google Drive | Generates a formatted PDF expense report from spreadsheet data and archives it in Google Drive | Medium |
| 25 | Credit Card Statement Importer | Cron (monthly) | Plaid, Google Sheets | Pulls monthly credit card statements via Plaid and imports transactions into the expense tracking spreadsheet | Medium |
| 26 | Employee Spending Limit Monitor | Brex webhook | Brex, Slack | Monitors each employee's cumulative monthly spending against their assigned limit and alerts when approaching the cap | Low |
| 27 | Expense Tag and Project Allocator | HTTP webhook | Google Sheets, QuickBooks | Tags expenses with project codes and allocates costs to the correct projects in QuickBooks for accurate project accounting | Medium |
| 28 | Missing Receipt Chaser | Cron (weekly) | Google Sheets, Slack, Gmail | Identifies expenses without attached receipts, sends reminder emails to employees, and escalates after 14 days | Medium |
| 29 | Expense Trend Analyzer | Cron (monthly) | Google Sheets, Slack | Analyzes month-over-month expense trends by category and flags anomalous spending patterns to the finance channel | Medium |
| 30 | Brex to Xero Expense Sync | Brex webhook | Brex, Xero | Syncs Brex card transactions to Xero as expense claims with automatic category mapping based on merchant codes | Medium |
| 31 | Team Expense Leaderboard | Cron (monthly) | Google Sheets, Slack | Creates a monthly department spending leaderboard highlighting most cost-effective teams and posts to Slack | Low |
| 32 | Expense Data Anonymizer for Reporting | Cron (quarterly) | Google Sheets | Creates anonymized expense datasets for external auditors by removing personal identifiers while preserving financial data | Medium |

---

## Accounts Payable

Streamline vendor payments, purchase order management, and payable tracking. These workflows ensure bills are paid on time, early-payment discounts are captured, and nothing falls through the cracks.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---------------|---------|--------------|-------------|------------|
| 1 | Vendor Bill Auto-Entry from Email | Email trigger | Gmail, QuickBooks, Google Drive | Extracts vendor bill details from email attachments, creates bill records in QuickBooks, and archives the original document | High |
| 2 | Bill.com Payment Scheduler | Cron (weekly) | Bill.com, Google Sheets | Reviews upcoming bill due dates in Bill.com and schedules payments to optimize cash flow while avoiding late fees | Medium |
| 3 | Purchase Order to Bill Matcher | HTTP webhook | Google Sheets, QuickBooks | Matches incoming vendor bills to approved purchase orders and flags discrepancies in quantity or price | High |
| 4 | Three-Way Match Validator | HTTP webhook | Google Sheets, QuickBooks, Slack | Performs three-way matching between purchase orders, receiving reports, and vendor invoices before approving payment | High |
| 5 | Vendor Payment Approval Chain | HTTP webhook | Google Sheets, Gmail, Slack | Routes vendor payments through a multi-level approval chain based on payment amount and vendor risk tier | High |
| 6 | Early Payment Discount Tracker | Cron (daily) | QuickBooks, Google Sheets, Slack | Identifies bills eligible for early payment discounts, calculates the savings, and recommends which discounts to capture | Medium |
| 7 | Recurring Vendor Bill Auto-Pay | Cron (weekly) | Bill.com, QuickBooks | Automatically pays pre-approved recurring vendor bills (rent, utilities, subscriptions) and records the transactions | Medium |
| 8 | Vendor Onboarding Workflow | HTTP webhook | Google Sheets, Gmail, Google Drive | Collects W-9 forms and banking details from new vendors, validates information, and sets them up in the payment system | High |
| 9 | AP Aging Report Generator | Cron (weekly) | QuickBooks, Google Sheets, Gmail | Generates a weekly accounts payable aging report and emails it to the AP team with current, 30, 60, and 90-day buckets | Medium |
| 10 | Duplicate Bill Detector | Cron (daily) | QuickBooks, Slack | Scans for potential duplicate vendor bills based on vendor, amount, and invoice number, and alerts the AP team | Medium |
| 11 | Vendor Payment Confirmation Sender | QuickBooks webhook | QuickBooks, Gmail | Sends payment confirmation emails to vendors immediately after a payment is processed in QuickBooks | Low |
| 12 | Bill.com to QuickBooks Sync | Bill.com webhook | Bill.com, QuickBooks | Synchronizes all bill and payment data between Bill.com and QuickBooks to maintain consistent records | Medium |
| 13 | Purchase Order Creation Automator | HTTP webhook | Google Sheets, QuickBooks, Gmail | Creates purchase orders in QuickBooks from approved requisitions in a Google Sheet and sends them to vendors | Medium |
| 14 | Vendor Spend Analysis Report | Cron (monthly) | QuickBooks, Google Sheets | Analyzes total spend by vendor for the month, ranks vendors by spend volume, and identifies consolidation opportunities | Medium |
| 15 | International Wire Payment Preparer | HTTP webhook | Wise, Google Sheets, Slack | Prepares international wire payments through Wise, fetches current exchange rates, and routes for approval | High |
| 16 | Contractor Invoice Processor | Email trigger | Gmail, Google Sheets, QuickBooks | Processes contractor invoices received via email, validates against contract terms, and queues for payment | Medium |
| 17 | AP Month-End Close Checklist | Cron (end of month) | Google Sheets, Slack, Gmail | Runs the AP month-end close checklist, verifies all bills are entered, accruals are posted, and sends status updates | High |
| 18 | Vendor Credit Memo Tracker | HTTP webhook | QuickBooks, Google Sheets | Tracks vendor credit memos and automatically applies them to future bills to prevent overpayment | Medium |
| 19 | Utility Bill Auto-Logger | Email trigger | Gmail, Google Sheets, QuickBooks | Captures utility bills from email, extracts amount and usage data, and creates corresponding entries in QuickBooks | Medium |
| 20 | Bill Payment Forecast | Cron (weekly) | QuickBooks, Google Sheets | Forecasts upcoming bill payments for the next 4 weeks and calculates the required cash reserves | Medium |
| 21 | Vendor W-9 Annual Renewal Reminder | Cron (yearly) | Google Sheets, Gmail | Sends annual W-9 renewal requests to all active vendors and tracks completion status | Low |
| 22 | AP Approval Delegation Manager | HTTP webhook | Google Sheets, Gmail | Manages temporary approval delegations when AP approvers are out of office, rerouting approvals automatically | Medium |
| 23 | Vendor Payment Terms Optimizer | Cron (quarterly) | QuickBooks, Google Sheets | Analyzes vendor payment patterns and suggests optimal payment terms to negotiate based on spending volume and cash flow | Medium |
| 24 | Petty Cash Replenishment Requester | HTTP webhook | Google Sheets, Gmail, QuickBooks | Submits petty cash replenishment requests when the balance falls below threshold and creates the corresponding GL entry | Low |
| 25 | Multi-Entity Bill Router | HTTP webhook | Google Sheets, QuickBooks | Routes incoming vendor bills to the correct subsidiary or department entity in QuickBooks based on coding rules | High |
| 26 | Vendor 1099 Preparation Tracker | Cron (quarterly) | Google Sheets, QuickBooks | Tracks vendor payments against the 1099 threshold and maintains a running list of vendors requiring year-end 1099s | Medium |
| 27 | AP Exception Report Generator | Cron (weekly) | QuickBooks, Google Sheets, Slack | Identifies AP exceptions such as unapproved bills, missing POs, and variance overrides, and compiles them into a weekly report | Medium |
| 28 | Vendor Payment Batch Processor | Cron (weekly) | Bill.com, QuickBooks, Google Sheets | Groups approved payments into optimized batches by payment method (ACH, wire, check) and processes them together | High |
| 29 | Subscription Renewal Tracker | Cron (monthly) | Google Sheets, Slack, Gmail | Tracks upcoming software and service subscription renewals, alerts stakeholders 30 days before renewal, and logs decisions | Medium |
| 30 | Vendor Risk Score Calculator | Cron (quarterly) | Google Sheets, QuickBooks | Calculates a risk score for each vendor based on payment history, dependency level, and financial health indicators | High |
| 31 | Bill.com Approval Sync to Slack | Bill.com webhook | Bill.com, Slack | Posts pending Bill.com approvals to a Slack channel with one-click approve or reject buttons | Medium |

---

## Accounts Receivable

Manage incoming payments, customer credit, collections, and revenue tracking. These workflows accelerate cash collection and reduce days sales outstanding.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---------------|---------|--------------|-------------|------------|
| 1 | Payment Application Automator | Stripe webhook | Stripe, QuickBooks | Automatically applies incoming Stripe payments to the correct open invoices in QuickBooks based on customer and amount matching | Medium |
| 2 | Collections Escalation Sequence | Cron (daily) | QuickBooks, Gmail, Slack | Runs a multi-stage collections sequence: friendly reminder at 7 days, firm notice at 30 days, collections warning at 60 days, and internal escalation at 90 days | High |
| 3 | Customer Credit Limit Monitor | Cron (daily) | QuickBooks, Google Sheets, Slack | Monitors customer outstanding balances against their approved credit limits and alerts sales when a customer approaches their cap | Medium |
| 4 | AR Aging Dashboard Updater | Cron (daily) | QuickBooks, Google Sheets | Updates a real-time AR aging dashboard with current, 30, 60, 90, and 120-day buckets for all customers | Medium |
| 5 | Unapplied Payment Resolver | Cron (weekly) | QuickBooks, Google Sheets, Slack | Identifies unapplied payments in QuickBooks and suggests matching invoices for the AR team to review | Medium |
| 6 | Customer Payment Behavior Analyzer | Cron (monthly) | QuickBooks, Google Sheets | Analyzes each customer's payment history to calculate average days to pay and flags deteriorating payment patterns | Medium |
| 7 | Dunning Email Campaign Manager | Cron (daily) | QuickBooks, Gmail | Manages automated dunning email campaigns with customizable templates, frequencies, and escalation rules per customer segment | High |
| 8 | Bad Debt Write-Off Preparer | Cron (monthly) | QuickBooks, Google Sheets, Gmail | Identifies invoices eligible for bad debt write-off based on aging and collection history, and prepares journal entries for review | Medium |
| 9 | Customer Statement Generator | Cron (monthly) | QuickBooks, Gmail | Generates and emails monthly customer statements showing all transactions, payments, and outstanding balances | Medium |
| 10 | Payment Plan Manager | HTTP webhook | Google Sheets, QuickBooks, Gmail | Sets up and tracks customer payment plans for large outstanding balances, sending reminders before each installment | High |
| 11 | Revenue Recognition Scheduler | Cron (monthly) | QuickBooks, Google Sheets | Automates revenue recognition entries for deferred revenue, recognizing amounts monthly based on service delivery schedules | High |
| 12 | Customer Deposit Tracker | HTTP webhook | Stripe, QuickBooks, Google Sheets | Tracks customer deposits and advance payments, maintaining a ledger and applying them as invoices are generated | Medium |
| 13 | AR to Collections Handoff | Cron (weekly) | QuickBooks, Google Sheets, Gmail | Transfers accounts past the internal collection threshold to an external collections agency with full documentation | High |
| 14 | Refund Request Processor | HTTP webhook | Stripe, QuickBooks, Slack | Processes customer refund requests, routes for approval based on amount, executes the Stripe refund, and updates QuickBooks | High |
| 15 | Customer Credit Application Workflow | HTTP webhook | Google Sheets, Gmail, Slack | Manages the customer credit application process from submission through credit check to approval decision and limit assignment | High |
| 16 | Payment Reminder with Self-Service Link | Cron (daily) | QuickBooks, Stripe, Gmail | Sends overdue payment reminders containing a personalized Stripe payment link and current balance summary | Medium |
| 17 | DSO (Days Sales Outstanding) Calculator | Cron (weekly) | QuickBooks, Google Sheets, Slack | Calculates rolling DSO metrics overall and by customer segment and posts the trend to the finance Slack channel | Medium |
| 18 | Customer Account Reconciliation | Cron (monthly) | QuickBooks, Google Sheets | Reconciles customer accounts by matching all invoices, payments, credits, and adjustments for the period | High |
| 19 | Partial Payment Handler | Stripe webhook | Stripe, QuickBooks, Gmail | Handles partial payments by applying the received amount, updating the remaining balance, and notifying the customer | Medium |
| 20 | AR Month-End Close Automator | Cron (end of month) | QuickBooks, Google Sheets, Slack | Runs AR month-end procedures including aging snapshot, reserve calculation, write-off review, and status report generation | High |
| 21 | New Customer Payment Terms Assigner | HTTP webhook | Google Sheets, QuickBooks | Assigns payment terms to new customers based on their credit application, industry, and order size | Medium |
| 22 | Customer Overpayment Handler | QuickBooks webhook | QuickBooks, Gmail, Google Sheets | Detects customer overpayments, creates credit balance entries, and notifies the customer with options for refund or credit on account | Medium |
| 23 | Lockbox Payment Processor | Cron (daily) | Plaid, QuickBooks, Google Sheets | Processes lockbox payment files, matches payments to invoices, and reports exceptions for manual review | High |
| 24 | AR Forecast Generator | Cron (weekly) | QuickBooks, Google Sheets | Forecasts expected cash receipts for the next 4 weeks based on outstanding invoices and historical payment behavior | Medium |
| 25 | Customer Balance Confirmation Sender | Cron (quarterly) | QuickBooks, Gmail | Sends quarterly balance confirmation requests to customers for audit preparation and reconciliation purposes | Medium |
| 26 | Write-Off Recovery Tracker | HTTP webhook | Google Sheets, QuickBooks | Tracks and records payments received on previously written-off accounts and reverses the bad debt entries | Medium |

---

## Financial Reporting

Generate, distribute, and analyze financial reports automatically. From daily flash reports to quarterly board decks, these workflows keep stakeholders informed.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---------------|---------|--------------|-------------|------------|
| 1 | Daily Flash Report Generator | Cron (8 AM daily) | QuickBooks, Google Sheets, Slack | Generates a daily financial flash report with revenue, expenses, cash position, and key variances, posted to Slack | Medium |
| 2 | Weekly P&L Summary | Cron (Monday 9 AM) | QuickBooks, Google Sheets, Gmail | Creates a weekly profit and loss summary with comparison to budget and prior week, emailed to management | Medium |
| 3 | Monthly Financial Close Checklist | Cron (end of month) | Google Sheets, Slack, Gmail | Manages the monthly close process with a step-by-step checklist, task assignments, and deadline tracking | High |
| 4 | Balance Sheet Reporter | Cron (monthly) | QuickBooks, Google Sheets | Generates a monthly balance sheet report with comparative periods and calculates key financial ratios | Medium |
| 5 | Cash Flow Statement Generator | Cron (monthly) | QuickBooks, Google Sheets | Creates a monthly cash flow statement categorized by operating, investing, and financing activities | High |
| 6 | Revenue by Product Line Report | Cron (monthly) | QuickBooks, Google Sheets, Slack | Breaks down monthly revenue by product line and compares to targets, posting results to the sales Slack channel | Medium |
| 7 | Expense Variance Analysis | Cron (monthly) | QuickBooks, Google Sheets, Gmail | Compares actual expenses to budget by category, calculates variances, and highlights items requiring management attention | Medium |
| 8 | KPI Dashboard Auto-Updater | Cron (daily) | QuickBooks, Stripe, Google Sheets | Updates a comprehensive financial KPI dashboard with metrics from multiple sources including revenue, margins, burn rate, and runway | High |
| 9 | Board Report Data Compiler | Cron (quarterly) | QuickBooks, Google Sheets, Stripe | Compiles quarterly board report data packages including financials, growth metrics, and cohort analysis | High |
| 10 | Gross Margin Calculator | Cron (weekly) | QuickBooks, Google Sheets | Calculates gross margins by product, customer segment, and overall business, trending over the last 12 weeks | Medium |
| 11 | Cost Center Performance Report | Cron (monthly) | QuickBooks, Google Sheets, Gmail | Generates performance reports for each cost center comparing actual spending to budgeted amounts | Medium |
| 12 | Revenue Waterfall Builder | Cron (monthly) | QuickBooks, Google Sheets | Creates a monthly revenue waterfall showing new business, expansion, contraction, and churn components | High |
| 13 | Intercompany Transaction Report | Cron (monthly) | QuickBooks, Google Sheets | Consolidates and reports on intercompany transactions across multiple entities, flagging elimination entries | High |
| 14 | Financial Ratio Tracker | Cron (monthly) | QuickBooks, Google Sheets | Calculates and tracks key financial ratios (current ratio, quick ratio, debt-to-equity, ROE) over time | Medium |
| 15 | Departmental Spend Report | Cron (monthly) | QuickBooks, Google Sheets, Gmail | Generates per-department spending reports and emails them to department heads with budget utilization percentages | Medium |
| 16 | Vendor Spend Concentration Report | Cron (quarterly) | QuickBooks, Google Sheets | Analyzes vendor spend concentration risk by identifying over-reliance on single vendors per category | Medium |
| 17 | Revenue Recognition Report | Cron (monthly) | QuickBooks, Google Sheets | Produces a detailed revenue recognition report showing deferred revenue, recognized amounts, and remaining balances | High |
| 18 | Multi-Currency Consolidation Report | Cron (monthly) | QuickBooks, Wise, Google Sheets | Consolidates financial results across currencies, applies period-end exchange rates, and calculates translation adjustments | High |
| 19 | Cash Burn Rate Calculator | Cron (weekly) | QuickBooks, Google Sheets, Slack | Calculates the current weekly and monthly cash burn rate, updates runway projections, and alerts if runway falls below 6 months | Medium |
| 20 | Profitability by Customer Report | Cron (quarterly) | QuickBooks, Google Sheets | Analyzes profitability at the individual customer level including direct costs and allocated overhead | High |
| 21 | Financial Snapshot Email Digest | Cron (daily) | QuickBooks, Stripe, Gmail | Sends a daily email digest with key financial snapshots to the C-suite team | Low |
| 22 | Trial Balance Auto-Generator | Cron (monthly) | QuickBooks, Google Sheets | Generates a trial balance report at month-end and flags any accounts with unusual balances for review | Medium |
| 23 | Headcount Cost Report | Cron (monthly) | Google Sheets, QuickBooks | Calculates fully-loaded headcount costs by department including salary, benefits, taxes, and overhead allocation | Medium |
| 24 | Chart of Accounts Change Tracker | QuickBooks webhook | QuickBooks, Google Sheets, Slack | Monitors changes to the chart of accounts and logs all additions, modifications, and deactivations for audit purposes | Low |
| 25 | Custom Management Report Builder | HTTP webhook | QuickBooks, Google Sheets | Builds custom management reports based on configurable parameters including date range, cost centers, and metric selections | High |
| 26 | YoY Comparison Report Generator | Cron (monthly) | QuickBooks, Google Sheets | Creates year-over-year comparison reports for revenue, expenses, and key metrics with percentage change calculations | Medium |
| 27 | Weekly Accounts Summary Digest | Cron (Friday 4 PM) | QuickBooks, Google Sheets, Slack | Summarizes the week's financial activity including total receipts, disbursements, and notable transactions | Medium |
| 28 | Investor Update Data Package | Cron (monthly) | QuickBooks, Stripe, Google Sheets | Compiles monthly investor update data including financial performance, growth metrics, and operational highlights | High |
| 29 | Budget vs Actual Heatmap Generator | Cron (monthly) | Google Sheets, Slack | Creates a color-coded heatmap of budget vs actual performance across all departments and posts it to Slack | Medium |
| 30 | Fixed Asset Depreciation Report | Cron (monthly) | QuickBooks, Google Sheets | Calculates monthly depreciation for all fixed assets, posts journal entries, and updates the fixed asset register | Medium |
| 31 | Operational Expense Ratio Tracker | Cron (monthly) | QuickBooks, Google Sheets | Tracks operational expense ratios (OpEx as % of revenue) by category to monitor operational efficiency over time | Medium |
| 32 | Quarterly Earnings Prep Workflow | Cron (quarterly) | QuickBooks, Google Sheets, Gmail | Assembles all data needed for quarterly earnings preparation including reconciled financials and supporting schedules | High |
| 33 | Payroll Expense Allocator | Cron (bi-weekly) | Google Sheets, QuickBooks | Allocates payroll expenses across departments and projects based on time allocation percentages and creates GL entries | High |
| 34 | Account Reconciliation Status Tracker | Cron (monthly) | Google Sheets, Slack | Tracks the reconciliation status of all balance sheet accounts during month-end close and posts progress updates | Medium |
| 35 | Financial Data Quality Checker | Cron (daily) | QuickBooks, Google Sheets, Slack | Runs data quality checks on financial records including missing entries, unusual amounts, and unbalanced transactions | Medium |

---

## Bank Reconciliation

Automate the matching of bank transactions to accounting records. These workflows reduce reconciliation time from hours to minutes.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---------------|---------|--------------|-------------|------------|
| 1 | Daily Bank Feed Importer | Cron (daily) | Plaid, Google Sheets | Pulls daily bank transactions via Plaid and imports them into a reconciliation spreadsheet with running balances | Medium |
| 2 | Automatic Transaction Matcher | Cron (daily) | Plaid, QuickBooks, Google Sheets | Matches bank transactions from Plaid to QuickBooks entries based on amount, date, and payee, flagging unmatched items | High |
| 3 | Mercury Account Reconciler | Cron (daily) | Mercury, QuickBooks, Google Sheets | Reconciles Mercury bank account transactions with QuickBooks records and generates a daily reconciliation report | Medium |
| 4 | Multi-Account Bank Reconciliation | Cron (daily) | Plaid, QuickBooks, Google Sheets | Reconciles transactions across multiple bank accounts simultaneously and produces a consolidated reconciliation status | High |
| 5 | Unmatched Transaction Investigator | Cron (daily) | Google Sheets, Slack | Reviews unmatched transactions from the previous day's reconciliation and routes them to the appropriate team member via Slack | Medium |
| 6 | Bank Fee Tracker and Analyzer | Cron (monthly) | Plaid, Google Sheets | Extracts and categorizes all bank fees from monthly statements, tracking trends and identifying opportunities to negotiate | Medium |
| 7 | Outstanding Check Tracker | Cron (weekly) | QuickBooks, Google Sheets, Gmail | Identifies checks that have been outstanding for more than 30 days and sends follow-up reminders to recipients | Medium |
| 8 | Credit Card Statement Reconciler | Cron (monthly) | Plaid, QuickBooks, Google Sheets | Reconciles monthly credit card statements against QuickBooks entries and generates an exception report | High |
| 9 | Interbank Transfer Reconciler | Cron (daily) | Plaid, QuickBooks | Matches interbank transfers between company accounts to ensure both sides of each transfer are properly recorded | Medium |
| 10 | Bank Balance Alert System | Cron (twice daily) | Plaid, Slack | Monitors bank balances across all accounts and sends Slack alerts when any account falls below its minimum threshold | Low |
| 11 | Stripe Payout Reconciler | Cron (daily) | Stripe, Plaid, QuickBooks | Matches Stripe payout deposits in the bank to the individual transactions that make up each payout for accurate reconciliation | High |
| 12 | PayPal Balance Reconciler | Cron (daily) | PayPal, QuickBooks, Google Sheets | Reconciles PayPal account activity with QuickBooks entries, handling fees, holds, and currency conversions | High |
| 13 | Reconciliation Exception Resolver | HTTP webhook | Google Sheets, Slack, Gmail | Manages the resolution workflow for reconciliation exceptions, tracking status, assigned owner, and resolution notes | Medium |
| 14 | Month-End Bank Reconciliation Report | Cron (end of month) | Plaid, QuickBooks, Google Sheets, Gmail | Produces a formal month-end bank reconciliation report for each account with outstanding items and balance proof | High |
| 15 | Wise Account Reconciler | Cron (daily) | Wise, QuickBooks, Google Sheets | Reconciles Wise multi-currency account transactions with QuickBooks entries, handling currency conversion differences | High |
| 16 | Duplicate Bank Transaction Detector | Cron (daily) | Plaid, Google Sheets, Slack | Identifies potential duplicate bank transactions that may indicate double-charges or processing errors | Medium |
| 17 | Bank Reconciliation Audit Trail | Cron (daily) | Google Sheets | Maintains a complete audit trail of all reconciliation actions including matches, adjustments, and write-offs with timestamps | Low |
| 18 | Square Deposit Reconciler | Cron (daily) | Square, Plaid, QuickBooks | Matches Square settlement deposits to individual card transactions for precise revenue reconciliation | High |
| 19 | Cash Position Dashboard Updater | Cron (twice daily) | Plaid, Mercury, Google Sheets | Updates a real-time cash position dashboard showing balances, pending transactions, and available funds across all accounts | Medium |
| 20 | Stale Dated Transaction Reviewer | Cron (weekly) | Google Sheets, Slack | Flags reconciliation items older than 30 days that remain unresolved and escalates them to the controller | Medium |
| 21 | ACH Payment Reconciler | Cron (daily) | Plaid, QuickBooks, Google Sheets | Reconciles ACH payments sent and received against bank statement entries, matching by trace number and amount | High |

---

## Tax & Compliance

Manage tax obligations, compliance tracking, and regulatory reporting. These workflows help ensure timely filing and accurate tax calculations.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---------------|---------|--------------|-------------|------------|
| 1 | Sales Tax Rate Lookup Engine | HTTP webhook | Google Sheets | Looks up the correct sales tax rate based on customer shipping address using a maintained tax rate table and returns the applicable rate | Medium |
| 2 | Quarterly Sales Tax Summary | Cron (quarterly) | QuickBooks, Google Sheets | Compiles quarterly sales tax collected by jurisdiction and prepares the filing summary for each state | Medium |
| 3 | 1099-NEC Preparation Workflow | Cron (January) | QuickBooks, Google Sheets, Gmail | Identifies all vendors meeting the 1099 threshold, compiles payment totals, and generates 1099-NEC data for filing | High |
| 4 | W-9 Collection and Validation | HTTP webhook | Google Sheets, Gmail, Google Drive | Manages W-9 collection from contractors, validates TIN format, and tracks completion status with automated reminders | Medium |
| 5 | Sales Tax Nexus Monitor | Cron (monthly) | Stripe, Google Sheets, Slack | Monitors sales volume by state to identify when economic nexus thresholds are approaching or have been exceeded | High |
| 6 | Estimated Tax Payment Reminder | Cron (quarterly) | Google Sheets, Gmail | Calculates estimated quarterly tax payments based on year-to-date income and sends reminders before the filing deadline | Medium |
| 7 | Tax Document Organizer | Cron (January) | Gmail, Google Drive, Google Sheets | Collects and organizes all received tax documents (W-2s, 1099s, 1098s) into a structured Google Drive folder for CPA review | Medium |
| 8 | International VAT Calculator | HTTP webhook | Google Sheets, QuickBooks | Calculates the correct VAT amount for international transactions based on product type and customer location | Medium |
| 9 | Payroll Tax Deposit Tracker | Cron (bi-weekly) | Google Sheets, Slack | Tracks federal and state payroll tax deposit deadlines and amounts, alerting the team before each deposit is due | Medium |
| 10 | Annual Tax Calendar Manager | Cron (weekly) | Google Sheets, Slack, Gmail | Maintains a rolling tax calendar with all federal, state, and local filing deadlines and sends advance reminders | Medium |
| 11 | Withholding Tax Compliance Checker | Cron (monthly) | QuickBooks, Google Sheets | Verifies that correct withholding rates are applied to contractor payments based on their W-9 status and state | Medium |
| 12 | Sales Tax Exemption Certificate Tracker | HTTP webhook | Google Sheets, Gmail, Google Drive | Manages customer sales tax exemption certificates including collection, validation, expiration tracking, and renewal reminders | Medium |
| 13 | R&D Tax Credit Time Tracker | Cron (weekly) | Google Sheets | Aggregates qualifying R&D activities and time logs from engineering teams for R&D tax credit documentation | Medium |
| 14 | State Income Tax Allocation Calculator | Cron (quarterly) | Google Sheets, QuickBooks | Calculates state income tax allocation factors (sales, payroll, property) for multi-state filing requirements | High |
| 15 | Tax Provision Estimator | Cron (quarterly) | QuickBooks, Google Sheets | Estimates the quarterly income tax provision based on year-to-date actual results and full-year projections | High |
| 16 | Contractor vs Employee Classification Checker | HTTP webhook | Google Sheets, Slack | Evaluates worker classification against IRS criteria and flags potential misclassification risks for legal review | High |
| 17 | Transfer Pricing Documentation Tracker | Cron (quarterly) | Google Sheets, Google Drive | Tracks intercompany transactions for transfer pricing compliance and maintains required documentation | High |
| 18 | Property Tax Payment Tracker | Cron (semi-annual) | Google Sheets, Gmail | Tracks property tax payment deadlines across all locations and sends reminders 30 days before each due date | Low |
| 19 | Tax Audit Request Responder | HTTP webhook | Google Sheets, Google Drive, Gmail | Manages tax audit information requests by tracking items requested, gathering documentation, and monitoring response deadlines | High |
| 20 | Use Tax Accrual Calculator | Cron (monthly) | Google Sheets, QuickBooks | Identifies purchases lacking sales tax and calculates the use tax liability to be accrued for each jurisdiction | Medium |
| 21 | Business License Renewal Tracker | Cron (monthly) | Google Sheets, Gmail | Tracks business license and permit renewal dates across all jurisdictions and initiates the renewal process in advance | Low |
| 22 | Sales Tax Return Data Preparer | Cron (monthly) | QuickBooks, Google Sheets | Prepares sales tax return data by jurisdiction including taxable sales, exempt sales, and tax collected | Medium |
| 23 | Charitable Donation Tracker | HTTP webhook | QuickBooks, Google Sheets | Tracks charitable donations for tax deduction purposes, verifying 501(c)(3) status and maintaining donation receipts | Low |
| 24 | Tax Loss Harvesting Identifier | Cron (quarterly) | Google Sheets | Reviews investment positions and identifies tax loss harvesting opportunities based on current market values versus cost basis | Medium |
| 25 | Year-End Tax Planning Checklist | Cron (November) | Google Sheets, Gmail, Slack | Initiates year-end tax planning activities including deduction timing, income deferral, and retirement contribution optimization | High |
| 26 | Cryptocurrency Tax Transaction Logger | HTTP webhook | Google Sheets | Logs cryptocurrency transactions with cost basis, proceeds, and holding period for capital gains tax reporting | Medium |

---

## Budgeting & Forecasting

Build, manage, and track budgets with automated variance analysis. These workflows bring financial planning into your daily operating rhythm.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---------------|---------|--------------|-------------|------------|
| 1 | Annual Budget Template Generator | Cron (November) | Google Sheets, Gmail | Creates pre-populated annual budget templates for each department using prior year actuals as a baseline and distributes for input | High |
| 2 | Budget vs Actual Variance Tracker | Cron (weekly) | QuickBooks, Google Sheets, Slack | Calculates weekly budget-to-actual variances by category and posts significant deviations to the finance Slack channel | Medium |
| 3 | Rolling Forecast Updater | Cron (monthly) | Google Sheets, QuickBooks | Updates the rolling 12-month forecast by replacing the completed month with actuals and extending the forecast by one month | High |
| 4 | Department Budget Submission Collector | HTTP webhook | Google Sheets, Gmail, Slack | Collects and consolidates budget submissions from department heads, validates totals, and flags items exceeding guidelines | Medium |
| 5 | Revenue Forecast Model Updater | Cron (weekly) | Stripe, Google Sheets | Updates the revenue forecast model with actual weekly sales data, pipeline conversion rates, and seasonal adjustments | High |
| 6 | Headcount Planning Tracker | HTTP webhook | Google Sheets, Slack | Manages headcount planning by tracking approved positions, filled dates, start dates, and fully-loaded cost impacts on the budget | Medium |
| 7 | Capital Expenditure Request Workflow | HTTP webhook | Google Sheets, Gmail, Slack | Routes capital expenditure requests through the approval process, tracks against the CapEx budget, and logs approved purchases | High |
| 8 | Budget Reforecast Trigger | Cron (monthly) | Google Sheets, Slack, Gmail | Evaluates whether a budget reforecast is needed based on YTD variance thresholds and initiates the reforecast process if triggered | Medium |
| 9 | Scenario Planning Model Runner | HTTP webhook | Google Sheets | Runs budget scenarios (best case, base case, worst case) by applying configurable assumptions to the base budget model | High |
| 10 | Cost Savings Initiative Tracker | HTTP webhook | Google Sheets, Slack | Tracks identified cost savings initiatives, their estimated impact, implementation status, and actual realized savings | Medium |
| 11 | Payroll Budget Forecaster | Cron (monthly) | Google Sheets | Forecasts payroll costs for the next 12 months based on approved headcount plan, salary bands, and benefit cost projections | High |
| 12 | Marketing Spend Budget Tracker | Cron (weekly) | Google Sheets, Slack | Tracks marketing spend against monthly budgets by channel (paid, content, events) and alerts when pacing ahead or behind | Medium |
| 13 | Project Budget Tracker | HTTP webhook | Google Sheets, QuickBooks | Monitors individual project budgets against actuals, calculates earned value metrics, and flags projects at risk of overrun | High |
| 14 | Travel Budget Monitor | Cron (monthly) | Expensify, Google Sheets | Tracks travel spending against annual travel budgets by department and alerts when utilization exceeds quarterly targets | Medium |
| 15 | Software Spend Budget Controller | Cron (monthly) | Brex, Google Sheets, Slack | Monitors software and SaaS spending against the IT budget, identifies shadow IT purchases, and tracks license utilization | Medium |
| 16 | Budget Approval Workflow | HTTP webhook | Google Sheets, Gmail | Routes final budget proposals through the executive approval chain with summary dashboards at each approval stage | High |
| 17 | Seasonal Adjustment Calculator | Cron (monthly) | Google Sheets | Applies seasonal adjustment factors to the annual budget to create monthly allocations that reflect business patterns | Medium |
| 18 | Vendor Contract Budget Impact Analyzer | HTTP webhook | Google Sheets | Analyzes the budget impact of proposed vendor contracts including multi-year commitments and price escalation clauses | Medium |
| 19 | Zero-Based Budget Builder | Cron (annually) | Google Sheets, Gmail | Facilitates zero-based budgeting by requiring each department to justify all expenses from scratch rather than adjusting prior year | High |
| 20 | Cash Flow Forecast Builder | Cron (weekly) | QuickBooks, Google Sheets | Builds a rolling 13-week cash flow forecast incorporating AR collections, AP payments, payroll, and known one-time items | High |
| 21 | FTE Cost Calculator | HTTP webhook | Google Sheets | Calculates the fully loaded cost of a new hire including salary, benefits, taxes, equipment, and overhead allocation | Medium |
| 22 | Budget Variance Commentary Collector | Cron (monthly) | Google Sheets, Gmail, Slack | Collects budget variance explanations from department managers for all material variances and compiles them into a management report | Medium |
| 23 | Long-Range Planning Model Updater | Cron (quarterly) | Google Sheets | Updates the 3-year or 5-year financial plan with actual results and revised assumptions for out-year projections | High |
| 24 | Contingency Budget Release Tracker | HTTP webhook | Google Sheets, Gmail | Manages requests to release contingency budget reserves, tracking approvals and the running contingency balance | Medium |
| 25 | Budget Calendar and Deadline Manager | Cron (weekly) | Google Sheets, Slack | Maintains the budgeting cycle calendar with key milestones, submission deadlines, and review dates, sending weekly reminders | Low |
| 26 | Hiring Plan to Budget Bridge | HTTP webhook | Google Sheets | Translates approved hiring plans into budget line items with start-date adjustments and partial-year cost calculations | Medium |

---

## SaaS Metrics

Track subscription-specific metrics that drive SaaS business decisions. These workflows automate MRR, churn, LTV, and cohort analysis calculations.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---------------|---------|--------------|-------------|------------|
| 1 | MRR Calculator and Tracker | Cron (daily) | Stripe, Google Sheets | Calculates daily MRR from active Stripe subscriptions, breaks it into new, expansion, contraction, and churned components | High |
| 2 | Churn Rate Analyzer | Cron (monthly) | Stripe, Google Sheets, Slack | Calculates monthly gross and net churn rates by revenue and customer count and posts trends to the Slack channel | Medium |
| 3 | Customer LTV Calculator | Cron (monthly) | Stripe, Google Sheets | Computes customer lifetime value using historical churn rates and average revenue per account, segmented by plan tier | High |
| 4 | ARR Milestone Tracker | Stripe webhook | Stripe, Google Sheets, Slack | Monitors ARR progress and sends celebratory notifications when the company crosses milestone thresholds (1M, 5M, 10M, etc.) | Low |
| 5 | Net Revenue Retention Calculator | Cron (monthly) | Stripe, Google Sheets | Calculates net revenue retention by cohort, measuring expansion revenue against contraction and churn for each monthly cohort | High |
| 6 | Trial-to-Paid Conversion Tracker | Cron (daily) | Stripe, Google Sheets | Tracks trial conversion rates by cohort, source, and plan type to identify which acquisition channels produce the best converters | Medium |
| 7 | CAC Payback Period Calculator | Cron (monthly) | Stripe, Google Sheets | Calculates the customer acquisition cost payback period by dividing CAC by the average monthly gross margin per customer | Medium |
| 8 | Expansion Revenue Monitor | Stripe webhook | Stripe, Google Sheets, Slack | Detects subscription upgrades and add-on purchases, calculates expansion MRR contribution, and logs to the metrics sheet | Medium |
| 9 | Cohort Retention Analysis Builder | Cron (monthly) | Stripe, Google Sheets | Builds monthly cohort retention tables showing the percentage of each signup cohort that remains active over time | High |
| 10 | Quick Ratio Calculator | Cron (monthly) | Stripe, Google Sheets | Calculates the SaaS Quick Ratio (new MRR + expansion MRR) / (churned MRR + contraction MRR) as a growth efficiency metric | Medium |
| 11 | ARPU Tracker by Segment | Cron (monthly) | Stripe, Google Sheets | Tracks average revenue per user by customer segment (startup, SMB, enterprise) and monitors trends over time | Medium |
| 12 | Customer Health Score Calculator | Cron (weekly) | Stripe, Google Sheets | Computes a customer health score based on usage patterns, payment history, support interactions, and engagement metrics | High |
| 13 | Revenue Churn Reason Tagger | HTTP webhook | Google Sheets, Stripe, Slack | Tags churned subscriptions with cancellation reasons, aggregates by category, and identifies top churn drivers | Medium |
| 14 | Gross Margin by Plan Tier | Cron (monthly) | Stripe, Google Sheets, QuickBooks | Calculates gross margin for each subscription plan tier by allocating infrastructure and support costs | High |
| 15 | Runway Calculator | Cron (weekly) | Mercury, Google Sheets, Slack | Calculates remaining runway in months based on current cash balance and trailing 3-month average burn rate | Medium |
| 16 | Rule of 40 Tracker | Cron (monthly) | Stripe, QuickBooks, Google Sheets | Calculates the Rule of 40 score (revenue growth rate + profit margin) and tracks the trend over time | Medium |
| 17 | Subscription Downgrade Detector | Stripe webhook | Stripe, Google Sheets, Slack | Detects subscription downgrades in real time, logs the revenue impact, and alerts the customer success team for outreach | Medium |
| 18 | Customer Concentration Risk Monitor | Cron (monthly) | Stripe, Google Sheets, Slack | Monitors customer revenue concentration and alerts when any single customer exceeds a configurable percentage of total revenue | Medium |
| 19 | MRR Forecast vs Actual | Cron (monthly) | Stripe, Google Sheets | Compares forecasted MRR to actual MRR, calculates the accuracy of the forecast, and adjusts the forward model | Medium |
| 20 | Deferred Revenue Waterfall | Cron (monthly) | Stripe, Google Sheets, QuickBooks | Builds a deferred revenue waterfall showing opening balance, new bookings, recognized revenue, and closing balance per period | High |
| 21 | SaaS Metrics Board Report | Cron (monthly) | Stripe, Google Sheets, Gmail | Compiles a comprehensive SaaS metrics report for board distribution including MRR, churn, LTV, CAC, and growth trends | High |
| 22 | Pricing Tier Performance Analyzer | Cron (quarterly) | Stripe, Google Sheets | Analyzes the performance of each pricing tier including adoption rate, conversion velocity, expansion frequency, and churn risk | High |
| 23 | Annual Contract Value Tracker | Cron (monthly) | Stripe, Google Sheets | Tracks ACV for annual subscriptions, monitors renewal dates, and calculates weighted average contract values by segment | Medium |
| 24 | Logo Churn vs Revenue Churn Comparator | Cron (monthly) | Stripe, Google Sheets | Compares logo churn (number of lost customers) to revenue churn (lost MRR) to identify if churn is concentrated in small or large accounts | Medium |
| 25 | Magic Number Calculator | Cron (quarterly) | Stripe, Google Sheets | Calculates the SaaS Magic Number (net new ARR / sales and marketing spend) to assess sales efficiency | Medium |

---

## Payment Processing

Manage payment lifecycles, disputes, refunds, and reconciliation across multiple payment processors. These workflows ensure every transaction is tracked and resolved.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---------------|---------|--------------|-------------|------------|
| 1 | Failed Payment Recovery Sequence | Stripe webhook | Stripe, Gmail, Slack | Initiates a smart dunning sequence when a payment fails, sending customized retry and card-update requests over 14 days | High |
| 2 | Stripe Dispute Auto-Responder | Stripe webhook | Stripe, Google Sheets, Gmail | Detects new Stripe disputes, gathers evidence from order records, and prepares a dispute response template for review | High |
| 3 | Payment Method Expiration Alerter | Cron (monthly) | Stripe, Gmail | Identifies customers with payment methods expiring in the next 30 days and sends proactive update reminders | Low |
| 4 | Multi-Processor Payment Consolidator | Cron (daily) | Stripe, PayPal, Square, Google Sheets | Consolidates daily payment totals from Stripe, PayPal, and Square into a single reconciliation spreadsheet | High |
| 5 | Refund Request Processing Pipeline | HTTP webhook | Stripe, Google Sheets, Slack, Gmail | Routes refund requests through approval, processes approved refunds in Stripe, logs the transaction, and notifies the customer | High |
| 6 | PayPal Dispute Manager | PayPal webhook | PayPal, Google Sheets, Slack | Tracks PayPal disputes and claims, logs all activity, and alerts the support team with recommended actions | Medium |
| 7 | Subscription Payment Retry Optimizer | Cron (daily) | Stripe, Google Sheets | Optimizes payment retry timing based on historical success rates by day of week and time of day | High |
| 8 | High-Value Transaction Alerter | Stripe webhook | Stripe, Slack | Sends immediate Slack notifications for transactions above a configurable threshold for fraud monitoring | Low |
| 9 | Payment Fee Analyzer | Cron (monthly) | Stripe, PayPal, Square, Google Sheets | Analyzes payment processing fees across all processors by transaction type and recommends cost optimization strategies | Medium |
| 10 | Stripe Connect Payout Manager | Cron (weekly) | Stripe, Google Sheets | Manages payouts to connected Stripe accounts, calculates platform fees, and tracks payout statuses | High |
| 11 | ACH Payment Status Tracker | Cron (daily) | Stripe, Google Sheets, Slack | Monitors ACH payment statuses through the settlement lifecycle and alerts on failures or returns | Medium |
| 12 | Chargeback Prevention Monitor | Stripe webhook | Stripe, Google Sheets, Slack | Identifies transaction patterns that precede chargebacks and flags high-risk transactions for proactive outreach | High |
| 13 | Square Transaction to QuickBooks Sync | Square webhook | Square, QuickBooks | Syncs Square point-of-sale transactions to QuickBooks with correct category mapping and tax handling | Medium |
| 14 | Payment Gateway Health Monitor | Cron (every 5 minutes) | Stripe, PayPal, Slack | Monitors payment gateway uptime and success rates, alerting immediately when failure rates spike above normal | Medium |
| 15 | Recurring Payment Schedule Manager | HTTP webhook | Stripe, Google Sheets | Manages custom recurring payment schedules that do not fit standard subscription intervals, such as quarterly or milestone-based | Medium |
| 16 | Cross-Border Payment Fee Optimizer | HTTP webhook | Wise, Stripe, Google Sheets | Compares cross-border payment costs between Stripe and Wise and recommends the most cost-effective routing for each transaction | High |
| 17 | Payment Reconciliation Exception Handler | Cron (daily) | Stripe, QuickBooks, Google Sheets | Identifies payment reconciliation exceptions (amount mismatches, missing records) and routes them for resolution | Medium |
| 18 | Stripe Webhook Event Logger | Stripe webhook | Stripe, Google Sheets | Logs all Stripe webhook events to a searchable spreadsheet for debugging and audit purposes | Low |
| 19 | Customer Payment History Reporter | HTTP webhook | Stripe, Google Sheets, Gmail | Generates a complete payment history report for a specific customer and emails it upon request | Medium |
| 20 | Payment Decline Code Analyzer | Cron (weekly) | Stripe, Google Sheets, Slack | Analyzes payment decline codes, categorizes them by type (insufficient funds, card expired, bank declined), and identifies trends | Medium |
| 21 | Wise Batch Payment Executor | Cron (weekly) | Wise, Google Sheets, Slack | Processes batched international payments through Wise from an approved payment queue and logs all transfer details | High |
| 22 | Payment SLA Monitor | Cron (daily) | Stripe, Google Sheets, Slack | Tracks payment processing times against SLAs and alerts when settlement or payout delivery exceeds expected windows | Medium |
| 23 | Stripe Revenue Recognition Sync | Cron (daily) | Stripe, QuickBooks | Syncs Stripe Revenue Recognition data to QuickBooks for accurate accrual-basis revenue recording | High |
| 24 | Involuntary Churn Recovery Dashboard | Cron (weekly) | Stripe, Google Sheets | Tracks involuntary churn (failed payments) recovery rates and revenue saved through the dunning process | Medium |
| 25 | Payment Fraud Pattern Detector | Cron (daily) | Stripe, Google Sheets, Slack | Analyzes transaction patterns for potential fraud indicators such as velocity, geographic anomalies, and amount clustering | High |

---

## Treasury & Cash Flow

Optimize cash management, liquidity planning, and fund movements. These workflows give you complete visibility into your cash position and help you make better capital allocation decisions.

| # | Workflow Name | Trigger | Integrations | Description | Complexity |
|---|---------------|---------|--------------|-------------|------------|
| 1 | Daily Cash Position Report | Cron (7 AM daily) | Plaid, Mercury, Google Sheets, Slack | Aggregates balances across all bank accounts and payment processors and posts the daily cash position to Slack | Medium |
| 2 | 13-Week Cash Flow Forecast | Cron (weekly) | QuickBooks, Google Sheets | Builds and updates a rolling 13-week cash flow forecast incorporating all known inflows, outflows, and contingencies | High |
| 3 | Inter-Account Transfer Automator | Cron (daily) | Mercury, Plaid, Google Sheets | Automatically transfers funds between operating and reserve accounts to maintain target balances in each account | High |
| 4 | Cash Runway Calculator | Cron (weekly) | Mercury, Google Sheets, Slack | Calculates remaining cash runway in months based on trailing average burn rate and current cash balance, alerting on threshold breaches | Medium |
| 5 | Liquidity Ratio Monitor | Cron (weekly) | QuickBooks, Google Sheets | Calculates current ratio, quick ratio, and cash ratio weekly and tracks trends against target thresholds | Medium |
| 6 | Cash Sweep Optimizer | Cron (daily) | Mercury, Google Sheets | Identifies excess cash above operating requirements and recommends sweep amounts to higher-yield accounts | Medium |
| 7 | Vendor Payment Timing Optimizer | Cron (weekly) | QuickBooks, Google Sheets | Optimizes vendor payment timing to maximize cash on hand while capturing early payment discounts and avoiding late fees | High |
| 8 | Payroll Cash Reservation | Cron (weekly) | Google Sheets, Mercury | Calculates upcoming payroll obligations and ensures sufficient funds are reserved in the payroll account before each run | Medium |
| 9 | Working Capital Dashboard | Cron (daily) | QuickBooks, Google Sheets | Updates a working capital dashboard showing current assets, current liabilities, and net working capital with trend analysis | Medium |
| 10 | Foreign Currency Exposure Tracker | Cron (weekly) | Wise, Google Sheets | Tracks foreign currency positions across all accounts and calculates the total FX exposure and potential impact of rate movements | High |
| 11 | Debt Covenant Compliance Monitor | Cron (monthly) | QuickBooks, Google Sheets, Gmail | Monitors financial metrics against debt covenant requirements and alerts the CFO when any covenant is at risk of breach | High |
| 12 | Tax Payment Cash Planner | Cron (monthly) | Google Sheets | Plans cash requirements for upcoming tax payments including estimated taxes, payroll taxes, and sales tax remittances | Medium |
| 13 | Capital Call Tracker | HTTP webhook | Google Sheets, Gmail | Tracks capital call notices from investors, manages the collection process, and updates the cap table upon receipt | Medium |
| 14 | Cash Flow Variance Analyzer | Cron (weekly) | Google Sheets, Slack | Compares actual cash flows to the forecast, calculates variances, and identifies the drivers of over or under performance | Medium |
| 15 | Investment Maturity Tracker | Cron (weekly) | Google Sheets, Gmail | Tracks maturity dates for short-term investments, CDs, and money market positions and alerts before upcoming maturities | Low |
| 16 | Revenue Collection Velocity Monitor | Cron (weekly) | Stripe, Plaid, Google Sheets | Measures the speed of cash collection from invoicing to bank deposit and tracks improvements over time | Medium |
| 17 | Cash Buffer Calculator | Cron (monthly) | Google Sheets, QuickBooks | Calculates the recommended cash buffer size based on operating expense volatility, revenue predictability, and risk tolerance | Medium |
| 18 | Line of Credit Usage Tracker | Cron (weekly) | Google Sheets, Slack | Tracks revolving line of credit usage, available capacity, and costs, alerting when utilization exceeds policy thresholds | Medium |
| 19 | Cash Conversion Cycle Calculator | Cron (monthly) | QuickBooks, Google Sheets | Calculates the cash conversion cycle (DIO + DSO - DPO) and identifies opportunities to accelerate cash conversion | Medium |
| 20 | Treasury Report Generator | Cron (weekly) | Plaid, Mercury, Google Sheets, Gmail | Generates a comprehensive weekly treasury report covering cash positions, forecasts, investments, and FX exposures for the CFO | High |
| 21 | Emergency Cash Reserve Monitor | Cron (daily) | Mercury, Google Sheets, Slack | Monitors the emergency cash reserve fund against the target level and alerts immediately if the balance falls below the minimum | Low |

---

## Getting Started

### Prerequisites

- **n8n instance** (self-hosted or n8n Cloud) running version 1.0 or later
- **Credentials** configured in n8n for each integration you plan to use
- **API keys** or OAuth connections for your accounting platform (QuickBooks, Xero, or FreshBooks)
- **Plaid account** (if using bank reconciliation workflows)
- **Stripe account** (if using payment processing or SaaS metrics workflows)

### Quick Start

1. **Choose a workflow** from the category tables above that matches your immediate need.
2. **Import the workflow** JSON file into your n8n instance.
3. **Configure credentials** by connecting the required integrations listed in the workflow's Integrations column.
4. **Set up triggers** -- update cron schedules to match your timezone and preferred timing, or configure webhook URLs as needed.
5. **Test with sample data** before enabling production triggers. Use n8n's manual execution feature to verify each step.
6. **Enable the workflow** once testing is complete.

### Tips

- Start with low-complexity workflows to get familiar with the patterns before moving to high-complexity ones.
- Many workflows use Google Sheets as an intermediate data layer. Create a dedicated Google Drive folder for finance automation spreadsheets.
- Set up a dedicated Slack channel (e.g., `#finance-automation`) to receive alerts and notifications.
- Review and adjust dollar thresholds, approval chains, and schedule frequencies to match your organization's policies.
- Back up your workflow configurations regularly using n8n's export feature.

### Folder Structure

```
finance-accounting/
├── README.md                      # This file
├── invoicing-billing/             # Workflow JSON files for invoicing
├── expense-management/            # Workflow JSON files for expenses
├── accounts-payable/              # Workflow JSON files for AP
├── accounts-receivable/           # Workflow JSON files for AR
├── financial-reporting/           # Workflow JSON files for reporting
├── bank-reconciliation/           # Workflow JSON files for reconciliation
├── tax-compliance/                # Workflow JSON files for tax
├── budgeting-forecasting/         # Workflow JSON files for budgets
├── saas-metrics/                  # Workflow JSON files for SaaS metrics
├── payment-processing/            # Workflow JSON files for payments
└── treasury-cash-flow/            # Workflow JSON files for treasury
```

---

## Contributing

To add a new workflow to this collection:

1. Create the workflow in n8n and test it thoroughly.
2. Export the workflow as a JSON file.
3. Place it in the appropriate subcategory folder.
4. Add an entry to the relevant table in this README with all columns filled in.
5. Submit a pull request with a description of what the workflow does and which integrations it requires.

---

## License

These workflows are provided as-is for educational and operational use. Adapt them to your specific business requirements and always test thoroughly before deploying to production environments.
