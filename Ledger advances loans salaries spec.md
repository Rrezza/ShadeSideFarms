# ShadeSide Ledger: Advances, Loans and Salaries Upgrade

Spec for Claude Code. Written 2026-12-03 from a live phone session. Read `LEDGER.md` and `LEDGER_PHONE_INSTRUCTIONS.md` first; this document only describes what to change or add.

Target: Supabase project `soxbgbpuzcpvkqvdufno`, schema `ledger`. Follow the existing rules: all writes go through `ledger.*` functions, every change to existing rows writes to `edit_log` with a note, schema changes go through `apply_migration`, money is `numeric(14,2)` in rupees, "today" is `ledger.today()` (Karachi). Do not expose the schema to the API. Do not touch other projects.

## 1. Why this is needed (what failed in practice)

1. **One salary payment cannot deduct from two obligations.** Babar has two open items: a 10,000 rupee family loan (dated 2026-11-01) and a 5,000 rupee salary advance (dated 2026-11-20). His December salary is 40,000 rupees base, minus 15,000 rupees of deductions, so 25,000 rupees paid. `pay_salary(..., p_loan_deduction_pkr => 15000)` was refused because `pay_salary` deducts from a single loan (`p_loan_commitment_id`), capped at that loan's outstanding balance (10,000 rupees). Babar's December salary is currently **on hold** for this reason.
2. **Salary advances and loans are the same thing in the system, but behave differently in real life.** A salary advance is small, taken mid-month and recovered in full from the next salary. A loan (such as the family loan) is repaid in instalments over months, possibly with a different deduction each month. Both currently go through `open_loan`.
3. **Nothing pushes outstanding items to the owner.** `open_commitments.needs_checkin` exists but is only visible by running SQL. There is no board and no alert.

## 2. Current data state (verify before changing anything)

All entries are record only (`reference`) because go-live has not happened.

- Asif: family loan opened as 10,000 rupees, owed to owner, dated 2026-11-01, deduct from salary. December 2026 salary paid: base 40,000, loan deduction 10,000, 30,000 rupees cash (entries 79 and 80). His loan is now cleared.
- Babar: family loan 10,000 rupees dated 2026-11-01 (entry 78, open). Salary advance 5,000 rupees dated 2026-11-20 (entry 81, open). **December salary not yet saved.**
- Babar: errand advance of 5,000 rupees for hay and limestone, dated 2026-12-03 (entry 82, open, 5,000 outstanding). Needs a check-in by 2026-12-06.
- Original background: Asif and Babar are brothers who borrowed 100,000 rupees in total and have been repaying it. Only the remaining balance (10,000 rupees each) was entered, because the system started late.
- Scheduled tasks created in Claude: a daily "Overdue cash advance check" (9:07 AM Karachi, read only, push on) and a one-time push test. Their results were not confirmed at the time of writing.

Do not delete or re-enter these entries. After the upgrade, Babar's December salary should be saved through the new path (see 3.1), not by editing around the limitation.

## 3. Required changes

### 3.1 Salary: multiple deductions in one payment (highest priority)

Extend `pay_salary` with a new optional argument, for example `p_deductions jsonb`:

```
[{"commitment_id": 78, "amount_pkr": 10000}, {"commitment_id": 81, "amount_pkr": 5000}]
```

Rules:
- Each item must reference an open `owed_to_owner` commitment for the same person, with `amount_pkr` at most its outstanding balance.
- Total deductions must not exceed base + bonus (or the person's net pay would go negative). Salary cost remains the full base, as today.
- Cash paid = base + bonus minus total deductions. This still works with `p_account_splits`; the split must add up to the money actually paid.
- Keep the existing `p_loan_deduction_pkr` and `p_loan_commitment_id` arguments working unchanged. Passing both the old and the new style is an error.
- One `salary_payments` row. Record each deduction as its own line so `entry_readback` shows every commitment reduced and by how much.
- Deleting or editing the payment (`delete_salary_payment`, `edit_entry`) must restore or adjust every commitment it reduced.
- Acceptance test: Babar, pay month 2026-12-01, base 40,000, deductions 10,000 against entry 78 and 5,000 against entry 81, 25,000 rupees paid from Cash, record mode `reference`. Both commitments end at zero outstanding and close.

### 3.2 Salary preview (read before save)

Add `salary_preview(p_person_id, p_pay_month)` returning: base salary, any bonus passed in, every open `deduct_from_salary` commitment for the person with its outstanding balance and a suggested deduction, the net cash payable, and a warning if the month already has a payment. The phone flow should call this first and read it back, so the owner sees "40,000 minus 10,000 family loan minus 5,000 advance equals 25,000 rupees" before confirming.

Suggested deduction logic: salary advances default to their full outstanding balance; loans default to their configured instalment (see 3.3), capped at the outstanding balance.

### 3.3 Separate "salary advance" from "loan"

Add a `kind` distinction on commitments owed to the owner, for example `loan` versus `salary_advance` (extend the existing kind field or add a subtype column; choose the least disruptive option and keep `open_commitments` backward compatible).

- **Salary advance:** `give_salary_advance(p_person_id, p_amount_pkr, p_purpose, p_date, p_record_mode, ...)`. Always deducted from the next salary, full outstanding by default. Same accounting as today (transfer Cash to Staff loans).
- **Loan:** keeps `open_loan`, plus an optional `p_instalment_pkr` (default deduction per salary) and an optional `p_note` for the original borrowed amount. Repayment history stays visible.
- Both keep using the Staff loans holding account, so balances and `go_live` carry-over need no change.
- Reports (`open_commitments`) must show the subtype, original amount, outstanding amount, instalment, age and, for salary advances, the month they are expected to be recovered.
- Existing rows: migrate Babar's entry 81 to the salary advance subtype, all other loans stay as loans. Write the migration so it is reversible and logged.

### 3.4 Errand advances: reconciliation tracking

Errand advances (`give_advance`) already exist. Add what is missing so the owner is pushed to reconcile cash handed out:

- Optional `due_date` (default = date + `advance_checkin_days`) on each errand advance.
- `open_commitments` already exposes `needs_checkin`; add `days_open` and `days_overdue` and sort overdue first.
- Settlement flow unchanged (`settle_advance`), but make sure partial settlement with `p_close => false` leaves a clear remaining balance.

### 3.5 Monthly salary run

Add `salary_due(p_pay_month)` returning, for every active person with a `monthly_salary_pkr`, whether that month is paid, base salary, outstanding deductions and the suggested net. This is the checklist the owner works through at month end, and the base for a future "who has not been paid yet" alert. Include house staff once their salaries are set.

### 3.6 Alerts and a board

1. **Daily alert (cheap, build first):** a scheduled job that reads `open_commitments` and notifies the owner's phone only when something is overdue (errand advance past check-in, or salary advance not recovered by its expected month). Silent otherwise. A scheduled task on the Claude side already exists as a prototype; decide whether to keep it or move the logic to a Supabase scheduled function sending a push. The owner does not want email, because it gets buried.
2. **Monday reminder:** weekly cash count nudge at 11:00 on Mondays (already listed as undecided in `LEDGER.md`). Keep it separate from the overdue alert.
3. **Board (later):** an owner-only "Open items" view in the dashboard showing each outstanding advance and loan as a card with person, original and outstanding amount, age, overdue flag and a settle action. This requires the explicit decision noted in `LEDGER.md` to expose the schema with owner-only policies. Do not do this without confirming with the owner.

## 4. Phone instructions to update

Update `LEDGER_PHONE_INSTRUCTIONS.md` and the "ShadeSide Ledger" Claude Project so that:
- Salary entries call `salary_preview` first, read back every deduction, then call `pay_salary` with `p_deductions`.
- Salary advances use `give_salary_advance`; loans use `open_loan` with an instalment; errand advances use `give_advance`.
- The old "if several loans, ask which" rule is replaced by "list every open deduction, confirm each amount".
- The read-back always states the record mode.

Also update `LEDGER.md` (Functions table, "How each case is recorded", "Not done yet") and log the decisions.

## 5. Order of work

1. 3.1 and 3.2 (unblocks Babar's December salary).
2. 3.3 (salary advance versus loan).
3. 3.4 and 3.5.
4. Phone instructions and `LEDGER.md`.
5. 3.6 alerts, then the board after confirming the schema exposure decision.

## 6. Questions to confirm with the owner before building

1. Should a salary advance always be recovered fully from the next salary, or can the owner choose a smaller amount and carry the rest forward?
2. For loans, is a fixed monthly instalment wanted, or is the deduction decided freely each month?
3. Can a deduction ever exceed the salary (for example, a very large advance)? Default in this spec: no, refused.
4. Should errand advances above a certain amount, or older than a certain number of days, trigger a stronger alert?
5. Where should alerts arrive: phone push from Claude scheduled tasks, or a push from the database side?

## 7. Test checklist

- Babar December salary with two deductions (3.1 acceptance test), then delete the payment and confirm both commitments are restored in `open_commitments` and the edit log has the notes.
- Deduction larger than a commitment's outstanding balance is refused with a plain message.
- Deductions larger than base + bonus are refused.
- Old single-loan `pay_salary` calls still behave exactly as before (Asif's December payment is the regression case).
- Split payment across Bank and Cash with two deductions adds up.
- `salary_preview` output matches the amounts actually saved.
- Salary advance is recovered in the next salary run and closes at zero.
- Overdue alert fires for a test errand advance dated 4 days ago and stays silent otherwise (use a clearly labelled test entry, deleted afterwards with a note, or test against a read-only copy).
