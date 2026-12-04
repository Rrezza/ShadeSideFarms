# ShadeSide Ledger: Design Brief and Schema Map

Purpose: starting brief for the build in Claude Code. Supersedes the earlier overview document. Everything below was settled in a brainstorming session. Nothing in this brief has been built.

## 0. Build rules (read first)

- Target project: ShadSide Farms (project id `soxbgbpuzcpvkqvdufno`, region ap-south-1). This is the existing farm dashboard project.
- Do NOT use project `ekqqwgqgphguzlauzexk` ("ShadeSide Farm Ledger"). It was created by mistake, is empty, and is abandoned. Delete it from the Supabase dashboard.
- Build the ledger in its own Postgres schema named `ledger`. No changes to existing `public` tables in phase one.
- Every change goes through a tracked migration, not ad hoc SQL.
- Enable row-level security on every ledger table. House finances share this project, so do not expose the `ledger` schema through the public API without an explicit decision.
- Currency is Pakistani rupees. Use `numeric(14,2)` for money. All timestamps `timestamptz`. Timezone Asia/Karachi (UTC+05:00).
- Phase one scope is a cash monitoring system. Dashboard integration, inventory, and migration of dashboard money fields are deferred.

## 1. Product summary

A single financial ledger for the farm, the house, staff, day laborers, vendors, and customers. Entry is mostly spoken to Claude on a phone, in the moment, because small cash payments get lost during the day. Bulk entry and receipt photos are secondary. The first priority is knowing where physical cash goes.

## 2. Entry protocol (spoken entries)

1. Every entry must carry: amount, payee or payer, purpose, category. Nothing is inferred. Missing fields trigger a question.
2. Spoken names are matched against the master people list. Uncertain matches are read back for confirmation. New people are added only with explicit approval.
3. Every entry is read back in full. It is saved only after a "yes".
4. Entries can be edited in place. Every edit writes an audit record containing the previous values and a note.
5. Entries are in English, with Pakistani names.

## 3. Reference versus live (backfill handling)

- Every transaction has `record_mode`: `reference` or `live`.
- `reference` rows feed cost reports and history but never affect account balances. All backfilled history is `reference`.
- Balance tracking switches on at a go-live date, set after the build is tested. At go-live, opening balances for cash, bank, and mobile wallet are entered as the first `opening` transactions, and reconciliation starts from there.
- The flag is set explicitly. It is never inferred from the date alone, because a backfilled entry dated after go-live must not count as live.
- Until go-live, the default `record_mode` is `reference`.

## 4. Schema map (schema `ledger`)

Integer ids are used to match the dashboard's existing integer keys. Names below are proposals.

### 4.1 Configuration

**ledger.settings** (single row)
- go_live_date date null
- weekly_reminder_dow smallint default 1 (Monday)
- weekly_reminder_time time default '11:00'
- advance_checkin_days integer default 3 (proposed, confirm)

**ledger.accounts**
- id, name, account_type (`cash` | `bank` | `wallet`), active
- Seed: one cash, one bank, one mobile wallet. Opening balances are entered later as `opening` transactions, not stored here.

**ledger.categories**
- id, name, direction (`expense` | `income` | `both`), parent_id (self reference), active
- Initial list is NOT yet defined. Starting set to confirm with the owner: farm operations, house, salaries, bonuses, maintenance, construction, fuel, feed, veterinary, day labor, loans, advances, sales, other.
- Leave room for a future food and lodging category (provided to staff today, not deducted, not tracked).

### 4.2 People and agreements

**ledger.people** (master list; the ledger owns it)
- id, name, roles text[] (values: `house_staff`, `farm_hand`, `day_laborer`, `vendor`, `customer`, `service_provider`)
- default_location (`farm` | `house`), phone, notes, active
- monthly_salary_pkr numeric null, daily_rate_pkr numeric null (pay rates live here, not in the dashboard)
- worker_id integer null, references public.workers(id) (link only)
- supplier_id integer null, references public.suppliers(id) (link only)
- A one-time day laborer needs only a name.

**ledger.service_agreements** (example: Kamran)
- id, person_id, service_type (`tube_well_run` | `day_labor` | `tractor_tilling` | other)
- rate_basis (`per_run` | `per_day` | `per_acre` | `per_week` | `fixed_job`), rate_pkr, active, notes
- Kamran's known terms: tube well run is 2,000 rupees per run regardless of duration (farm supplies diesel). Day labor is paid per day. Tractor tilling is paid per acre or per day of use, with farm-supplied diesel.

### 4.3 Money movements

**ledger.transactions**
- id, txn_date date, txn_type (`expense` | `income` | `transfer` | `opening`)
- amount_pkr numeric(14,2) check > 0
- account_id (source or target account), to_account_id (transfers only)
- person_id null, purpose text not null, category_id
- location_tag (`farm` | `house`) not null
- record_mode (`reference` | `live`) not null default `reference`
- Optional links (all nullable, kept empty at first so later filling needs no restructuring): plot_id references public.field_plots(id), animal_group_id references public.animal_groups(id), asset_id, project_id, commitment_id, stock_movement_id
- receipt_id null
- notes, created_at, updated_at, edit_note, previous_amount_pkr
- Balance logic: expense subtracts, income adds, transfer subtracts from account and adds to to_account, opening sets the starting amount. Transfers are never counted as expense or income in reports.

**ledger.edit_log**
- id, table_name, row_id, changed_at, old_values jsonb, note

**ledger.salary_payments**
- id, person_id, pay_month date, base_pkr, bonus_pkr default 0, loan_deduction_pkr default 0, net_pkr (generated), transaction_id
- Loan deductions also create a repayment event on the loan commitment (section 4.4).

### 4.4 Commitments (one structure for advances, jobs, purchase orders, credit sales, loans)

**ledger.commitments**
- id, kind (`advance` | `fixed_job` | `purchase_order` | `credit_sale` | `loan`)
- direction (`owed_by_owner` | `owed_to_owner`)
- person_id, description, location_tag, opened_date
- agreed_qty numeric null, unit text null (rupees, bags, kilograms, hours, acres, runs), agreed_amount_pkr numeric null
- status (`open` | `settled` | `written_off`), settled_date null, settlement_note null
- Optional links: plot_id, animal_group_id, asset_id, project_id, service_agreement_id

**ledger.commitment_events**
- id, commitment_id, event_date
- event_type (`handover` | `delivery` | `payment` | `return` | `receipt_settlement` | `written_off` | `adjustment`)
- qty numeric null, unit_price_pkr numeric null, amount_pkr numeric null
- transaction_id null, note
- Each delivery carries its own price (the restaurant's weekly salad and herb prices are set by the owner per delivery).

**ledger.loan_terms** (one row per loan commitment)
- commitment_id, schedule_type (`none` | `fixed` | `flexible`), installment_pkr null, frequency null, interest_pct default 0, deduct_from_salary boolean

How each real case maps:
- Cash advance with unknown final cost (blades to be sharpened): handover event, later a receipt settlement. The difference is either a `return` (money back) or a `written_off` discretionary tip to the farmhand. Open advances show as outstanding.
- Fixed-sum job (tube well run): each run is a `delivery`, paid in one batch after two or three runs.
- Purchase order: agreed quantity versus delivered quantity, agreed amount versus paid amount. Overpayment is flagged when paid runs ahead of delivered value.
- Credit sale (restaurant): deliveries accumulate through the month, one payment at month end, partial payments allowed, remainder carries forward.
- Staff loan: running balance, repayment by salary deduction, ad hoc cash, fixed schedule, or flexible. Interest is zero unless set.

### 4.5 Assets, usage, and stock (later phases)

**ledger.assets**
- id, name, asset_type (`vehicle` | `machine` | `generator` | `other`), usage_unit (`kilometers` | `hours`), location_tag, tool_id null references public.tools(id), active

**ledger.usage_readings**
- id, asset_id, reading_date, reading_value numeric, transaction_id null, stock_movement_id null
- Recorded with fuel fills and servicing. Gives fuel use and cost per kilometer or per hour.

**ledger.stock_items** and **ledger.stock_movements**
- stock_items: id, name (diesel, petrol), unit (liters)
- stock_movements: id, stock_item_id, movement_date, movement_type (`in` | `out` | `adjustment`), quantity, total_cost_pkr null, transaction_id null, used_for (asset_id or commitment_id or plot_id), note
- Purchases are typically 20 to 30 liters. Cost per draw comes from the actual batch price. Diesel is currently used only for Kamran's jobs. Petrol is already multi-use (auger, weed whacker, motorcycle).

**ledger.projects**
- id, name, location_tag, status (examples: carpentry, painting, electrical work at the house)

### 4.6 Reconciliation and receipts

**ledger.reconciliations**
- id, account_id, count_date, expected_pkr, actual_pkr, difference_pkr (generated), status (`matched` | `investigating` | `unexplained`), explanation, created_at
- Unexplained differences are logged as such and never forced into a category.

**ledger.receipts**
- id, file_name, captured_date, transaction_id null, notes
- Files live in a local folder on the owner's computer (no cloud storage for now). Generated file name carries date, payee, amount, and a short unique id, for example `2026-12-01_vendorname_4500_a3f9.jpg`. The transaction stores the receipt id, and the id in the file name points back. A periodic backup of that folder is advised.

### 4.7 Views

- `ledger.account_balances`: per account, opening + live movements on or after go-live. Reference rows excluded.
- `ledger.open_commitments`: open advances, loans, receivables, purchase orders with outstanding amounts and age.
- `ledger.weekly_summary`: cash on hand per account plus total, open advances, staff loans outstanding, restaurant receivable, spending by category for the week.
- `ledger.monthly_running_costs` and `ledger.costs_by_group` (plot, animal group, asset, project).

## 5. Reminders and reports

- Weekly: Monday at 11:00 AM (Asia/Karachi). The summary plus a prompt to count actual cash, bank, and wallet balances. Claude cannot push messages on its own, so this is a recurring reminder (Reminders app or scheduled task) that prompts the owner to ask.
- Time-based check-in on any advance open longer than `advance_checkin_days`. Loans are included in both the weekly summary and the check-ins.
- Priority reports: monthly running costs, running costs per group (plot or animal group), projections (rough until several months of data exist), cost per machine.
- Reconciliation: weekly count per account, difference recorded, guided investigation working back through the period's transactions, open advances, and cash movements.

## 6. Dashboard integration (deferred, plan only)

Existing dashboard tables to reference (do not modify in phase one): `workers`, `locations`, `field_plots`, `animal_groups`, `animals`, `suppliers`, `tools`.

Direction agreed: the ledger becomes the home for financial data, and the dashboard reads costs from it. Migrate gradually, one table at a time, with the dashboard reading from the ledger before any old column is removed. Operational records stay; only the money moves.

Dashboard columns that currently hold money (candidates for later migration): `farm_expenses.amount_pkr` (table has zero rows, agreed to be absorbed into the ledger), `animals.purchase_cost_pkr`, `intake_batches.total_cost_pkr` and `per_head_cost_pkr`, `animal_sales.sale_price_pkr`, `animal_health_events.cost_pkr`, `medicine_movements.cost_pkr`, `pesticide_movements.cost_pkr`, `fertilizer_purchases.cost_per_unit`, `ingredient_acquisitions.total_cost_pkr`, `crop_stock_movements.cost_pkr` and `price_pkr`, `tool_repairs.cost_pkr`, `tools.purchase_cost_pkr`, `processing_transactions.processing_fee_pkr`, `production_event_inputs.cost_pkr`, `production_event_labor.effective_hourly_rate`, `workers.daily_rate_pkr`.

Risks and rules:
- `workers.id` is referenced by many dashboard tables (feeding, weighing, watering, and others). Add a link column to `workers` later; never replace the table.
- Double counting: a purchase must be recorded in exactly one place. During migration, one system is the source of truth per record type.
- The dashboard's cost analyses depend on the current money columns. Keep them until the dashboard reads from the ledger.
- Inventory: the dashboard already holds partial inventory (ingredients, medicines, fertilizer, pesticides). Whether inventory becomes its own component is undecided.
- If the dashboard is ever shared with others, lock down the `ledger` schema with row-level security and per-schema grants.

## 6a. Feed pricing note

Feed purchases are dated records with item, quantity, unit, and price per unit, so current price is the latest purchase and price history comes for free. Home-grown feed has no purchase price and needs a derived cost later (seed, labor, tilling, tube well runs, diesel, fertilizer). The dashboard already logs feeding per animal group per day in kilograms by feed type.

## 7. Phasing

Phase one (cash monitoring): settings, accounts, categories, people, transactions, edit log, commitments (advances and loans), loan terms, salary payments, reconciliations, receipts, balance and summary views.

Later: service agreements and fixed jobs, purchase orders with delivered quantity, credit sales and receivables, assets and usage readings, fuel stock, projects, per-plot and per-group cost reports, receipt photo import, historical import, dashboard integration.

Historical import: mixed formats (paper notebooks, spreadsheets, bank statements, receipt photos). Import in reviewed batches, all flagged `reference`. Handwriting needs a human check before saving.

## 8. Open items

1. Category list (starting set in section 4.1 needs confirmation).
2. Opening balances and go-live date. Entered after the build is tested.
3. Advance check-in threshold (proposed default: 3 days).
4. Whether the Monday reminder runs as a Reminders app entry or a scheduled task.
5. Whether to expose the `ledger` schema to the API, and how the phone-based voice entry will write to it (connector, edge function, or direct tools).
6. Inventory as a separate component.

## 9. Suggested first prompt for Claude Code

"Read ledger-design-brief.md. Inspect the existing schemas in project soxbgbpuzcpvkqvdufno read-only first. Then propose a migration plan for phase one in schema `ledger`, listing each table and view, before applying anything. Do not touch existing public tables. Wait for approval before applying migrations."
