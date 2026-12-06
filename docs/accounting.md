# Accounting

Accounting features may include chart of accounts, journals/vouchers, ledgers, receivables, payables, trial balance, financial statements, tax reports and bank reconciliation.

## Core concepts

- **Chart of accounts:** structured list of ledger accounts.
- **Voucher/journal:** a recorded accounting transaction.
- **Ledger:** transaction history for an account.
- **Trial balance:** debit and credit balances across accounts.
- **P&L:** income and expenses for a period.
- **Balance sheet:** assets, liabilities and equity at a date.
- **Cash flow:** cash movement grouped by activity.
- **Bank reconciliation:** comparison of book and bank statement entries.

## Safe testing

Use an approved test company/tenant and synthetic transactions. Verify permissions, accounting period, voucher balancing, posting rules and audit trail.

## Reconciliation checks

- Debits and credits balance.
- Posted vouchers appear in the correct ledgers.
- Trial balance agrees with ledger balances.
- Financial statements reconcile to source accounts.
- Customer/vendor balances agree with subledgers.
- Bank opening/closing balances and outstanding items roll forward.
- Tax reports use the correct period and configured tax rules.

Never post test entries into production books. A receipt record is not proof of bank settlement.