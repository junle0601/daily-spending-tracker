# Product rules

The tracker helps a person plan monthly spending from net income, then compare recorded expenses against the plan. Each person has a separate record for each calendar month.

| View | What the person can do |
| --- | --- |
| Summary | Compare actual spending with cumulative targets, see remaining spendable funds, and inspect category totals. |
| Heatmap | Inspect spending by date and category and drill into individual entries. |
| Pacing & Allocation | Enter net income, savings, investment and commitments. Adjust daily targets by amount or percentage. |
| Data | Import spending, export data, and manage tracker settings. |

## How the numbers work

- Spendable funds equal net income less planned savings, investment and commitments. The allocation screen shows a deficit when these exceed income. The spending target uses a floor of zero.
- Each day's target equals spendable funds multiplied by its pacing percentage. Default pacing divides the month evenly, with rounding absorbed by the final day.
- The final day receives the unassigned percentage, down to zero. Current edge case: if the other days already exceed 100%, the total can exceed 100%. The README roadmap and this document do not settle how to handle those edits.
- The balance for a selected date equals cumulative target less cumulative actual spending through that date. RR divides those actuals by the cumulative target, expressed as a percentage. DSR divides commitments by net income.
- Full-month remaining subtracts all recorded expenses from spendable funds. Selecting an as-of date limits the expenses subtracted to those through that date.

## Worked check with fictional data

Use a 30-day month. Enter RM 3,000 income, RM 500 savings, RM 100 investment and RM 400 commitments. Spendable funds should be RM 2,000. Set day one's pacing to 5%, add an RM 60 day-one expense, and select that date. Its target is RM 100, its balance is RM 40, RR is 60%, DSR is 13.33%, and remaining funds are RM 1,940.

## Next milestone

The [roadmap](../README.md#roadmap) groups accounts, payment channels, entry editing, and month comparisons under v2. The app already supports some entry edits and commitment comparisons. Review the existing flows and choose the first missing v2 behavior before starting development.
