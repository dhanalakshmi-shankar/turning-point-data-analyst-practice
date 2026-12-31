# Week 1 — Excel

Deliverable: `attrition-report.xlsx` in this folder.
Dataset: `../data/hr-employee-attrition.csv`
Time: 30–45 minutes/day, one task per day. Hints only — no formulas given.

## Day 1 — Understand the data
- Goal: How many employees and how many columns are in the dataset?
- Hint: Open the CSV in Excel. Freeze the top row. Add filters.
- Output: Write the row and column count on a sheet named `Notes`.
- Check: Last data row number = employees + 1 header row.

## Day 2 — First KPI
- Goal: How many employees left vs stayed? What is the attrition %?
- Hint: PivotTable with `Attrition` in Rows.
- Output: A small KPI table on a sheet named `KPI`.
- Check: Left + Stayed = 1,470.

## Day 3 — Attrition by department
- Goal: Which department loses the most people?
- Hint: PivotTable with `Department` and `Attrition`.
- Output: Table sorted highest to lowest attrition.
- Check: Department totals add up to 1,470.

## Day 4 — Overtime
- Goal: Do employees who work overtime leave more?
- Hint: PivotTable with `OverTime` and `Attrition`, show values as %.
- Output: Compare Yes vs No attrition %.
- Check: Write 1 sentence finding under the table.

## Day 5 — Chart + findings
- Goal: Make 1 bar chart of attrition by department. Write 3 findings in plain English.
- Hint: Select the PivotTable, then Insert Chart. Add a clear title.
- Output: Chart + 3 findings on the `KPI` sheet.
- Check: Another person can understand the chart without your explanation.

When finished, send the Excel file for review before starting Week 2.
