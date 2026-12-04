# ShadeSide Ledger — Reference

Database-only for now: the `ledger` schema in Supabase project `soxbgbpuzcpvkqvdufno`. No app pages yet. Built 2026-12-01 (phase one, cash monitoring) from `ledger-design-brief.md`; this file records what was built and where it differs from the brief.

## Access

- The schema is **not exposed through the API**. The anonymous and signed-in roles have no access to the schema, its tables or its functions. Row-level security is on for every table with no policies (the Supabase advisor's "RLS enabled, no policy" notices for `ledger.*` are intended).
- Entries are written by calling the functions below through the Supabase connector (which runs as the database owner). Exposing the ledger to the dashboard later needs an explicit decision: expose the schema and add owner-only policies.

## Farm workers: two records, kept in step (2026-12-01)

`public.workers` says who does farm work (dashboard, Farmhand app); `ledger.people` says who gets paid. Pay lives **only** in the ledger — `workers.daily_rate_pkr` was dropped (it was monthly salary ÷ 30, never used in a calculation).

- Adding a farm hand in the ledger (or giving someone the `farm_hand` role) creates the linked dashboard worker (type permanent). One-off day labourers stay ledger-only.
- Adding a worker on Setup › Workers creates the linked ledger person (farm hand, or day labourer for type "Day labor"), location farm.
- Renaming, retiring or reactivating on either side updates the other. Dashboard-side changes reach the ledger's edit log with the note "Changed on dashboard Setup > Workers".
- Triggers: `ledger.sync_person_to_worker` on `ledger.people`, `ledger.sync_worker_to_person` on `public.workers` (security definer — the dashboard can't see the ledger, so it runs with the owner's rights and only creates/updates the one linked person). The transaction-local flag `ledger.syncing` stops the two bouncing.
- Reza and Ababeel are dashboard-only workers with no ledger person.
- A linked worker can't be deleted on Setup › Workers (the ledger link blocks it, and the page says to deactivate instead).
- **Labour costing** (the original purpose of the day rate) should be calculated inside the ledger when built, not by copying pay into `public` — the Farmhand app reads `public` without signing in.

## Core rules

- **Money:** Pakistani rupees, `numeric(14,2)`. **Dates:** "today" is Karachi time (`ledger.today()`); the database clock is UTC.
- **record_mode:** `reference` rows count in cost reports but never move balances; `live` rows move balances. The test for each entry (decided 2026-12-02): *did this money come out of, or go into, Cash, Bank or the wallet on or after go-live?* Yes → live, even when entered late. No → reference: anything before go-live (the opening count already reflects it) or money that never touched those accounts. Backfilled or imported entries are checked for a duplicate (same person, same amount, within 3 days) before saving. Before go-live everything defaults to `reference` and `live` is refused. Once `settings.go_live_date` is set, every entry must state its mode explicitly — never inferred from the date. Live rows can't be dated before go-live, and go-live can't move past existing live rows.
- **Every expense and income** needs an amount, a person, a purpose, a category and farm/house. Use the catch-alls "Misc shop" and "Bank" for one-off payees.
- **Audit:** every update or delete on any ledger table writes the full old row (and new row) to `ledger.edit_log` with a required note. The log is append-only (update, delete and truncate are blocked). Functions take the note as `p_note`; direct SQL needs `set local ledger.edit_note = '…'` first.

## Accounts

Real money: Cash, Bank, Mobile wallet. Holding accounts (not counted as cash on hand):

| Account | Goes up when | Goes down when | Balance means |
|---|---|---|---|
| Advances outstanding | cash handed out for an errand | receipts settled, change returned, remainder tipped | errand money not yet accounted for |
| Staff loans | money lent (incl. salary advances) | repaid in money or deducted from salary | owed to you |
| Loans payable | (goes negative) when you borrow | you repay | negative = what you owe |

**Going live:** `go_live(p_date, p_cash_pkr, p_bank_pkr, p_wallet_pkr)` sets the go-live date and enters every opening balance in one call. Advances outstanding and Staff loans open at the total still outstanding on advances and loans entered before go-live (those save as reference automatically), so their later settlement or repayment is simply entered live. It refuses if a loan owed by the owner is open (Loans payable can't take a negative opening yet — none exist). Decided 2026-12-02: go live on the first day of testing, since test entries are real.

## How each case is recorded

- **Errand advance:** `give_advance` = transfer Cash → Advances. `settle_advance` = receipts as expenses in their real category paid *from* Advances, change returned as a transfer back, remainder kept as a tip (Tips & gifts). The cost is counted only when settled. Closing requires the whole amount to be accounted for (or `p_close => false` to settle part).
- **Correcting an advance or loan entry** (fixed 2026-12-04): `edit_entry` on any of its entries moves the debt with it — amount, date (a handover date also moves the opened and due dates), cash / bank / wallet account, and the person while the handover is its only entry. Repaying more than was given is refused; the debt settles or reopens to match. The type and bookkeeping-account side can't be changed.
- **Salary advance** (added 2026-12-04): `give_salary_advance` = transfer Cash → Staff loans. A subtype of loan (`loan_terms.loan_type = 'salary_advance'`), so repayment, balances and go-live are the same. Expected out of the salary of the month it was given, or the next month with no salary recorded; suggested in full, a smaller amount may be taken and the rest rolls on.
- **Loan given:** `open_loan('owed_to_owner', …)` = transfer Cash → Staff loans. Optional usual deduction per salary (`p_installment_pkr`, changed with `update_loan_terms`); original borrowed amount goes in `p_notes`. Repaid with `repay_loan` or through salary.
- **Loan taken:** `open_loan('owed_by_owner', …)` = transfer Loans payable → Cash. Repaid with `repay_loan`. Interest paid is an ordinary expense (Loan interest).
- **Salary:** `pay_salary` writes one `salary_payments` row, the money lines, one kept-back line per debt repaid, and any bonus. Salary cost is the full base. Base defaults to the person's `monthly_salary_pkr`. Salary for month M is paid in the first week of M+1.
- **Several deductions** (added 2026-12-04): `p_deductions => '[{"commitment_id": 10, "amount_pkr": 10000}, …]'`, any open advance or loan owed by that person. Total at most base + bonus; anything above the base is booked as bonus cost. `loan_deduction_pkr` is the total kept back. Errand cash is kept from the Advances account, loans and salary advances from Staff loans. The old `p_loan_deduction_pkr` / `p_loan_commitment_id` still work; passing both styles is refused. `salary_preview` shows the suggestion first. `delete_salary_payment` restores every debt; editing a kept-back line with `edit_entry` moves the repayment with it (totals must still add up).
- **Salary paid from more than one account** (added 2026-12-02): `pay_salary(…, p_account_splits => '[{"account_id": 2, "amount_pkr": 25000}, {"account_id": 1, "amount_pkr": 17000}]')`. Instead of `p_account_id`, never with it. Cash, Bank or wallet only, each once, each above zero, adding up exactly to base − deduction + bonus. The splits are applied in order to the money paid: salary lines filled first, the bonus last (so a split account can carry one salary line and one bonus line). Still one `salary_payments` row; the loan part still comes from Staff loans. `entry_readback` of any line lists every line of its payment (`salary_payment_lines`). Edits that leave a payment's lines not adding up are refused at the end of the call, so two lines can be changed together in one call.
- **Weekly count:** `record_count` saves expected vs actual. A difference is saved as "investigating"; recount after fixing what's found. `p_adjust => true` books what's left as an `adjustment` entry (no category, linked to the count) so the next count starts clean. It returns the entries since the last count that wasn't under investigation (by date, plus anything saved after it). Statuses: matched / investigating / unexplained / explained.
- **Receipts:** `add_receipt(entry_id)` returns the file name to save the photo under, e.g. `2026-12-01_misc-shop_4500_a3f91c.jpg` (6-character code, not 4, so codes don't collide). One entry can have several receipts.

## Functions

| Purpose | Function |
|---|---|
| Find a person / category by spoken name | `find_people(text)`, `find_categories(text)` |
| Expense, income, transfer, opening balance | `add_entry(p_type, p_amount_pkr, p_purpose, p_person_id, p_category_id, p_location, p_account_id, p_to_account_id, p_date, p_record_mode, p_notes, p_plot_id, p_animal_group_id)` |
| Correct / delete an entry | `edit_entry(id, changes jsonb, note)`, `delete_entry(id, note)` |
| Read an entry back | `entry_readback(id)` |
| Advances | `give_advance(… p_due_date)`, `settle_advance(id, p_spent jsonb, p_returned_pkr, p_tip_pkr, p_close, …)` |
| Loans | `open_loan(direction, person, amount, purpose, …)`, `repay_loan(id, amount, …)`, `update_loan_terms(id, changes, note)` |
| Salary advance | `give_salary_advance(person, amount, purpose, date, record_mode, …)` |
| Salary | `salary_preview(person, month, bonus, base)`, `pay_salary(person, month, p_base_pkr, p_bonus_pkr, …, p_account_splits, p_deductions)`, `salary_due(month)`, `set_salary_month(id, month, note)` |
| Reminders | `alerts()` |
| Remove a whole advance/loan or salary payment | `delete_commitment(id, note)`, `delete_salary_payment(id, note)` |
| Count | `record_count(account, actual, p_date, p_adjust, p_status, p_explanation)` |
| Receipt file name | `add_receipt(entry_id, p_extension, p_notes)` |
| People | `add_person(…)` (returns look-alikes), `update_person(id, changes, note)` |
| Categories | `add_category(name, direction, parent_id)`, `update_category(id, changes, note)` — rename, move, or retire with `{"active": false}` |
| Accounts, settings | `update_account(id, changes, note)`, `update_settings(changes, note)` — e.g. `{"go_live_date": "2027-01-01"}` |
| Reports | `weekly_summary(week_start)`, `balance_as_of(account, date)` |
| Start balance tracking (once) | `go_live(date, cash, bank, wallet)` |

Phone entry: `LEDGER_PHONE_INSTRUCTIONS.md` holds the instructions for the Claude Project used on the phone (entry rules, read-back, live vs reference, every call with an example).

Views: `account_balances`, `open_commitments` (most overdue first: `subtype` errand_advance / salary_advance / loan, original and outstanding amounts, instalment, `due_date`, `expected_recovery_month`, `days_open`, `days_overdue`, `needs_checkin` once an errand advance is past its due date — default `advance_checkin_days` = 3 after it was given), `monthly_running_costs` (reference + live, with the live share shown separately).

Categories the functions rely on are found by `system_key` (salary, bonus, tips, loan_interest_paid, loan_interest_received), so renaming them is safe.

## Reminders (2026-12-04)

All rules are in `ledger.alerts()`; the routines only relay it. Errand cash past its due date (urgent at `alert_urgent_days` = 7 days overdue or `alert_urgent_amount_pkr` = 20,000); salary advance not recovered by day `salary_due_day` = 7 of the month after its expected salary month; any salary not recorded by that day, from `salary_tracking_from` = November 2026 (`people.salary_start_month` for later joiners). Change thresholds with `update_settings`.

Two claude.ai routines with phone push (https://claude.ai/code/routines): **Daily ledger alerts**, 9:07 Karachi, silent when nothing is due; **Monday cash count and open items**, about 11:00, always sends (so a broken daily check is noticed) and asks for a cash count once live. Their Supabase connector can write; only their instructions keep them read-only.

## Decisions (2026-12-04)

- Salary advance is a loan subtype, not a new commitment kind.
- Loans have an optional usual deduction; none means decide each month.
- Errand cash is never suggested as a salary deduction; deducted only when named.
- The four salaries saved as December 2026 (and Babar's) are November's.
- Alerts come from claude.ai routines, not a database push service (would need a third-party app receiving names and amounts).
- Dashboard board not built; exposing the schema still needs an explicit decision.

## Differences from the brief (decided 2026-12-01)

- Advances and loans go through holding accounts rather than counting as expenses; "advances" and "loans" are not spending categories.
- Added `adjustment` entry type for unexplained count differences, and an `explained` count status.
- Removed the duplicate links: `transactions.receipt_id`, `transactions.commitment_id`, `previous_amount_pkr`, `edit_note` (the edit log holds the history; receipts and commitment events hold the links).
- Later-phase link columns (`asset_id`, `project_id`, `stock_movement_id`, `commitment_id` on service agreements) are left out until those tables exist; `plot_id` and `animal_group_id` are in, linked to the dashboard.
- Farm/house tag is required on expenses and income, optional on transfers.
- Deletes are allowed (with a note); the full row stays in the edit log.
- Starting categories exclude "farm operations" and "house" (covered by the farm/house tag).
- The brief said a backfilled entry dated after go-live must not count as live. Refined: what matters is whether the money moved through a tracked account after go-live, not whether it's "backfill". A late-entered payment from cash after go-live is live (or the count shows a gap); a duplicate of something already entered isn't saved at all.

## Not done yet

- Salaries on file: Babar 40,000, Asif 40,000, Arif 10,000, Rashid 38,000, Seemi 42,000, Owais 30,000.
- Re-paste `LEDGER_PHONE_INSTRUCTIONS.md` into the phone Claude Project after changes.
- Open items board in the dashboard (needs the schema exposure decision).
- Set up the "ShadeSide Ledger" Claude Project from `LEDGER_PHONE_INSTRUCTIONS.md`; check the Supabase connector works on the phone.
- Go live on the first day of testing: enter any advances or loans already out, count cash/bank/wallet, call `go_live`.
- Later phases from the brief: service agreements and fixed jobs, purchase orders, credit sales, assets and usage, fuel stock, projects, per-plot/per-group cost reports, historical import, dashboard integration.
