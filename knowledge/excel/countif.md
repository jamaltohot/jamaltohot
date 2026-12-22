# Counting cells with COUNTIF

Count how many cells hold a value, contain some text or meet a condition.

The formulas are the same in Excel for Windows, Mac and the web.

## Which one to use

| You want to count | Use |
| --- | --- |
| Cells that meet one condition | COUNTIF |
| Rows that meet two or more conditions | COUNTIFS |
| Cells with numbers | COUNT |
| Cells that are not empty | COUNTA |
| Empty cells | COUNTBLANK |

## How to write it

`=COUNTIF(range, what to count)`

1. Click an empty cell.
2. Type `=COUNTIF(` and select the cells to look through.
3. Type a comma, then what to count, then `)` and press **Enter**.

| What to count | Write it as |
| --- | --- |
| A number | `0` |
| Text | `"apples"` |
| More than, less than, not equal | `">0"`, `"<10"`, `"<>0"` |
| Compared with a cell | `">"&E1` |
| Part of a text | `"*apple*"` (`*` is any run of characters, `?` is one) |
| A real `*` or `?` | put `~` in front, as in `"~*"` |

Capital letters do not matter.

## Example

| | A | B | C |
| --- | --- | --- | --- |
| 1 | Item | Region | Price |
| 2 | Apples | East | 0 |
| 3 | Pears | West | 2.5 |
| 4 | apples | West | 3 |
| 5 | Pineapple | East | 0.004 |
| 6 | | East | |
| 7 | Bananas | West | 0 |

Column C is formatted as currency, so C5 shows $0.00 although it holds 0.004. Cell E1 holds 1 and cell E2 holds apple.

| Task | Formula | Result |
| --- | --- | --- |
| Cells that say apples | `=COUNTIF(A2:A7,"apples")` | 2 |
| Cells that contain apple | `=COUNTIF(A2:A7,"*apple*")` | 3 |
| Cells that contain the word in E2 | `=COUNTIF(A2:A7,"*"&E2&"*")` | 3 |
| Cells with any text | `=COUNTIF(A2:A7,"*")` | 5 |
| Prices of exactly zero | `=COUNTIF(C2:C7,0)` | 2 |
| Prices that show as $0.00 | `=COUNTIFS(C2:C7,">-0.005",C2:C7,"<0.005")` | 3 |
| Prices above zero | `=COUNTIF(C2:C7,">0")` | 3 |
| Prices above the number in E1 | `=COUNTIF(C2:C7,">"&E1)` | 2 |
| Items filled in | `=COUNTA(A2:A7)` | 5 |
| Items left empty | `=COUNTBLANK(A2:A7)` | 1 |
| Prices that are numbers | `=COUNT(C2:C7)` | 5 |
| East with a price of zero | `=COUNTIFS(B2:B7,"East",C2:C7,0)` | 1 |
| East or West | `=COUNTIF(B2:B7,"East")+COUNTIF(B2:B7,"West")` | 6 |

## Counting $0.00

You may see this written as `=COUNTIF(C2:C204,"$0.00")`. With US settings it counts the same cells as `=COUNTIF(C2:C204,0)`. The plain `0` is easier to read.

Either way, COUNTIF looks at the value in the cell, not at how it is formatted. A cell holding 0.004 shows $0.00 but is not counted, and neither is an empty cell.

## Two or more conditions

`=COUNTIFS(range1, condition1, range2, condition2)`

- A row is counted only when every condition is true.
- All the ranges must be the same size.
- To count one value or another in the same column, add two COUNTIF formulas.

## Troubleshooting

- **The count is too low:** check for extra spaces or hidden characters. Clean them with `=TRIM(A2)` or `=CLEAN(A2)`.
- **Excel rejects the formula or shows #NAME?:** put quotes around text and conditions.
- **It shows #VALUE!:** the formula points at another workbook that is closed. Open it.
- **You want to count by color:** COUNTIF cannot count fill or font colors.

## Sources

Checked on 2026-12-22 against Microsoft's [COUNTIF function](https://support.microsoft.com/en-us/office/countif-function-e0de10c6-f885-4e71-abb4-1f464816df34) and [COUNTIFS function](https://support.microsoft.com/en-us/office/countifs-function-dda3dc6e-f74e-4aee-88bc-aa8c2a866842) pages. Those pages do not mention the `"$0.00"` form. The example results were tested in LibreOffice, not Excel.
