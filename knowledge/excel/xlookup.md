# XLOOKUP

**XLOOKUP** finds a value in one column and returns what is on the same row in another.

It needs Microsoft 365, Excel 2021, Excel 2024 or Excel for the web. Excel 2019 and 2016 don't have it, so use the older formulas below. The formula is written the same way on Mac and on the web.

## How to write it

`=XLOOKUP(lookup_value, lookup_array, return_array, [if_not_found], [match_mode], [search_mode])`

| Part | What to put there |
| --- | --- |
| lookup_value | What you are looking for |
| lookup_array | The column to search |
| return_array | The column (or columns) to get the answer from |
| if_not_found | What to show when there is no match. Without it you get #N/A |
| match_mode | 0 exact match (default), -1 exact or next smaller, 1 exact or next larger, 2 wildcards (* and ?) |
| search_mode | 1 first to last (default), -1 last to first, 2 or -2 binary search on data sorted ascending or descending |

Only the first three are required.

## Examples

Data:

| | A | B | C |
| --- | --- | --- | --- |
| 1 | ID | Name | Department |
| 2 | 101 | Ana | Sales |
| 3 | 102 | Ben | Finance |
| 4 | 103 | Cara | IT |

| Task | XLOOKUP | Older Excel | Result |
| --- | --- | --- | --- |
| Name for ID 102 | `=XLOOKUP(102,A2:A4,B2:B4)` | `=INDEX(B2:B4,MATCH(102,A2:A4,0))` | Ben |
| ID that is not there | `=XLOOKUP(999,A2:A4,B2:B4,"Not found")` | `=IFNA(INDEX(B2:B4,MATCH(999,A2:A4,0)),"Not found")` | Not found |
| Look to the left (ID for Cara) | `=XLOOKUP("Cara",B2:B4,A2:A4)` | `=INDEX(A2:A4,MATCH("Cara",B2:B4,0))` | 103 |
| Name and department at once | `=XLOOKUP(102,A2:A4,B2:C4)` | One INDEX formula per column | Ben, Finance (fills two cells) |

**Next smaller match** is for tiers such as discounts. With 0, 100 and 500 in E2:E4 and 0%, 5% and 10% in F2:F4:

| Task | XLOOKUP | Older Excel | Result |
| --- | --- | --- | --- |
| Discount for a spend of 250 | `=XLOOKUP(250,E2:E4,F2:F4,,-1)` | `=VLOOKUP(250,E2:F4,2,TRUE)` | 5% |

The older formula needs E2:E4 sorted from smallest to largest.

**Last match**, such as a customer's newest order: with names in A and orders in B, oldest first, use `=XLOOKUP("Ana",A2:A100,B2:B100,,0,-1)`.

## Troubleshooting

- **Copying the formula down gives wrong answers:** lock the ranges with $, as in `=XLOOKUP(G2,$A$2:$A$4,$B$2:$B$4)`.
- **#N/A but the value looks like it is there:** check for extra spaces, and for numbers stored as text.
- **#NAME?:** this Excel version doesn't have XLOOKUP. Use INDEX and MATCH.
- **#VALUE!:** the search range and the answer range are not the same length.
- **#SPILL!:** the answer needs more than one cell and one of them is not empty.

## Sources

Checked on 2026-12-22 against Microsoft's [XLOOKUP function](https://support.microsoft.com/en-us/office/xlookup-function-b7fd680e-6d10-43e6-84f9-88eae8bf5929).
