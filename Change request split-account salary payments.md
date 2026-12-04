# Change request: split-account salary payments in ledger.pay\_salary

**Project:** ShadeSide Ledger, Supabase project soxbgbpuzcpvkqvdufno, schema `ledger` only. **Requested:** 2026-12-02 by the owner. **Reason:** salary is often paid partly from the Bank account and partly in Cash. Today `pay_salary` accepts one account only, so a split payment cannot be recorded correctly in one call.

## Current behaviour

`ledger.pay_salary(p_person_id, p_pay_month, p_base_pkr, p_bonus_pkr, p_loan_deduction_pkr, p_loan_commitment_id, p_account_id, p_date, p_record_mode, p_location, p_notes)` writes one `salary_payments` row and up to three expenses: salary in money (base minus loan deduction), salary kept against a loan (paid from Staff loans), and bonus. All money expenses come from the single `p_account_id`, which defaults to Cash.

## Requested change

Add one optional parameter, `p_account_splits jsonb DEFAULT NULL`, a list of objects with `account_id` and `amount_pkr`. Example: `[{"account_id": 2, "amount_pkr": 25000}, {"account_id": 1, "amount_pkr": 17000}]`.

### Rules

1. **Backward compatible.** When `p_account_splits` is null, behaviour is exactly as today. Existing calls must keep working unchanged.
2. **Mutually exclusive with `p_account_id`.** If both are given, refuse with a clear message.
3. **Totals must match.** The split amounts must add up to the money actually paid out: base minus loan deduction, plus bonus. If the sum is different, refuse and state the expected total and the sum received. No rounding or guessing.
4. **Allowed accounts.** Only real-money accounts: Cash, Bank, Mobile wallet. Refuse Advances outstanding, Staff loans and Loans payable. No duplicate accounts in one list. Each amount must be greater than zero.
5. **One salary payment row.** Still exactly one `salary_payments` row. Salary cost is still the full base. The loan still shrinks by the deduction only.
6. **Expenses per account.** The salary-in-money expense is written once per account in the split, in the Salary category, each with its own amount and account. The bonus expense follows the same rule if a bonus is given. Decide and document one approach: either allocate the bonus to a chosen account, or spread the splits across salary and bonus in order. The simpler option is preferred: splits apply to the combined money paid, with salary lines filled first and the bonus last.
7. **Loan-kept portion unchanged.** The salary-kept-against-loan expense still comes from Staff loans, not from the splits.
8. **Record mode applies per line.** `reference` and `live` are decided once for the whole payment as today, using the same go-live checks. Before go-live everything saves as reference and live is refused. After go-live the mode must be stated. Live lines move each account's balance by its own amount.
9. **Audit.** All rows written go through the normal edit log and carry the same note and date. Entries from one payment must be linked to the same `salary_payment_id`.
10. **Read-back.** `entry_readback` for any of the lines, and the return value of `pay_salary`, should show every line with account and amount, so the owner can hear the split spoken back.

### Edge cases to handle

- A split with only one item behaves like passing that account as `p_account_id`.
- A zero money payment, for example the whole salary deducted against a loan, with a split list given: refuse, since there is nothing to split.
- Deleting the payment with `delete_salary_payment` must remove every split line, not only the first.
- Editing one split line afterwards with `edit_entry` must still work and write to the edit log. If an edit would break the payment total, refuse with a clear message.

## Instruction updates needed

After the function change, update both documents.

- **LEDGER\_PHONE\_INSTRUCTIONS.md (the Project instructions):** in the Salary section, add that when the owner says part was paid from Bank or wallet and part in cash, call `pay_salary` with `p_account_splits`, read back every account and amount, and confirm the total equals base plus bonus minus any loan deduction. Never record a split as two separate salary payments.
- **LEDGER.md:** add the new parameter to the Functions table, add a line under How each case is recorded, and note the date of the change.

## Acceptance tests

Run in reference mode first, then delete the test rows with `delete_salary_payment` and a note.

1. Split payment for a person with a 42,000 rupee salary: 25,000 rupees from Bank and 17,000 rupees from Cash. Expect one salary payment row and two expense lines, totals correct.
2. Same with a bonus of 2,000 rupees and splits adding to 44,000 rupees.
3. Loan deduction of 5,000 rupees with splits adding to 37,000 rupees. Loan reduces by 5,000 rupees.
4. Splits adding to the wrong total: refused with expected and received totals.
5. Splits together with `p_account_id`: refused.
6. Splits including a holding account: refused.
7. Existing call without splits: unchanged result.
8. Delete the split payment: all lines gone, edit log has the full rows.
9. After go-live, the same split as a live payment: Bank and Cash balances each fall by their own amount only.

## Not in scope

Split payments for ordinary expenses and income through `add_entry`. Worth deciding separately whether the same split is wanted there, since the same situation can arise. No dashboard or app changes.
