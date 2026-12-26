# Finance apps

Contents: shared baseline, expense tracker, budget app, bills and subscriptions, debts and installments, bill splitting

## Shared baseline

People leave a money app when its numbers are wrong, so correctness comes before charts.

- Store amounts as whole minor units (cents) or decimals, never floating point.
- Handle refunds, and don't count transfers between a user's own accounts as spending.
- Let users edit, delete and undo any entry, including past ones.
- Support the local currency format and a custom start day for the month, because many people plan from payday.
- Support real pay schedules, including twice a month on any two dates (15th and 30th, 10th and 25th), for both paydays and repeating entries.
- If the app shows one "safe to spend" or "left" number, test which accounts feed it. In some countries, daily money sits in an e-wallet or a payroll savings account. Overdue and unpaid bills must stay subtracted until they are paid or skipped.
- App lock with biometrics or a PIN, and amounts hidden in the app switcher.
- Backup or sync, and CSV export. Losing two years of records is the worst thing this app can do.
- Work fully offline for manual entry.

## Expense tracker

**Core loop:** record a purchase in a few seconds, then see where the money went.

- **Must have:** entry that opens on the number pad, remembered categories, today and this-month totals, search and filter, recurring expenses, editing.
- **Often missed:** split one receipt across categories, a default category per shop, adding an expense for yesterday, a home screen widget or shortcut for quick entry.
- **Add next:** receipt photos, tags, multiple currencies, spending trends.
- **Skip at first:** bank connections, receipt scanning (OCR), AI insights. Bank connections add cost, support load and country limits. OCR errors damage trust until correcting them is easy.

## Budget app

**Core loop:** give money a job, check what is left before spending, adjust.

- **Must have:** income and spending plan, amount left per category, a clear overspending state, moving money between categories, month rollover rules, recurring bills.
- **Often missed:** irregular income, yearly bills spread over months, starting mid-month, recovering after a bad month without starting over.
- **Add next:** savings goals, shared budgets, alerts before a limit is reached, not only after.
- **Skip at first:** investments, net worth, credit scores, debt products. Each one is close to a separate product, and some are regulated.

## Bills and subscriptions

**Core loop:** know what is due before it is charged.

- **Must have:** due dates with repeat rules, reminders with a lead time the user chooses, mark as paid, monthly total, price-change history.
- **Often missed:** free-trial end dates, bills whose amount varies, month-end dates (the 31st in a 30-day month).
- **Skip at first:** cancelling on the user's behalf, automatic detection from email.

## Debts and installments

**Core loop:** know what I owe or am owed, record a payment, see it shrink.

- **Must have:** both directions (I owe, owed to me), person or lender, partial payments with history, remaining balance, installments shown as "4 of 12", due dates that count in the plan.
- **Often missed:** loans without interest or a fixed date between friends and family, interest and fees, paying off early.
- **Skip at first:** sending reminders to the other person, credit scoring, lending offers.

## Bill splitting

**Core loop:** add a shared cost, see who owes whom, settle up.

- **Must have:** groups, equal and unequal splits, simplified balances, settle-up records, visible edit history.
- **Often missed:** members without the app, rounding (someone has to take the last cent), leaving a group with a balance.
- **Skip at first:** moving money inside the app. Link to payment apps people already use, because handling payments brings licensing duties.
