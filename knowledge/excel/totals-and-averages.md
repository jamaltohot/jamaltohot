# Totals, averages and rounding

Add up, average, rank and round numbers, for every row or only the rows that match.

MAXIFS and MINIFS need Excel 2019 or newer, or Microsoft 365. The rest work in Excel 2016 and newer.

## Example data

| | A | B | C | D |
| --- | --- | --- | --- | --- |
| 1 | Item | Region | Units | Price |
| 2 | Apples | East | 10 | 1.5 |
| 3 | Pears | West | 4 | 2 |
| 4 | Apples | West | 6 | 1.5 |
| 5 | Bananas | East | 12 | 0.5 |
| 6 | Pears | East | 8 | 2 |

## Totals

| Task | Formula | Result |
| --- | --- | --- |
| Add all the units | `=SUM(C2:C6)` | 40 |
| Units sold in the East | `=SUMIF(B2:B6,"East",C2:C6)` | 30 |
| Apples in the East | `=SUMIFS(C2:C6,A2:A6,"Apples",B2:B6,"East")` | 10 |
| Units times price, added up | `=SUMPRODUCT(C2:C6,D2:D6)` | 54 |
| The same, East only | `=SUMPRODUCT((B2:B6="East")*C2:C6*D2:D6)` | 37 |
| Total of the rows a filter leaves showing | `=SUBTOTAL(9,C2:C6)` | 40 |
| Running total (copy down) | `=SUM($C$2:C4)` | 20 |
| Share of the total (format as %) | `=C2/SUM($C$2:$C$6)` | 0.25 |

## Averages, largest and smallest

| Task | Formula | Result |
| --- | --- | --- |
| Average units | `=AVERAGE(C2:C6)` | 8 |
| Average in the East | `=AVERAGEIF(B2:B6,"East",C2:C6)` | 10 |
| Average of Apples in the West | `=AVERAGEIFS(C2:C6,A2:A6,"Apples",B2:B6,"West")` | 6 |
| Largest | `=MAX(C2:C6)` | 12 |
| Smallest | `=MIN(C2:C6)` | 4 |
| Largest in the East | `=MAXIFS(C2:C6,B2:B6,"East")` | 12 |
| Smallest number of Pears | `=MINIFS(C2:C6,A2:A6,"Pears")` | 4 |
| Second largest | `=LARGE(C2:C6,2)` | 10 |
| Second smallest | `=SMALL(C2:C6,2)` | 6 |
| Rank of row 2, largest first | `=RANK.EQ(C2,$C$2:$C$6)` | 2 |

## Rounding

| Task | Formula | Result |
| --- | --- | --- |
| Round to 2 decimals | `=ROUND(C2/3,2)` | 3.33 |
| Always round up | `=ROUNDUP(C2/3,0)` | 4 |
| Always round down | `=ROUNDDOWN(C2/3,0)` | 3 |
| Nearest 5 | `=MROUND(C2/3,5)` | 5 |

## Watch out for

- **SUMIF and SUMIFS are in a different order.** SUMIFS takes the numbers to add first. SUMIF takes them last.
- All the ranges in one formula must be the same size.
- **A total that is too low** often means some numbers are stored as text. Select them and choose **Convert to Number** from the warning icon.
- **SUM counts hidden and filtered rows.** SUBTOTAL leaves out filtered rows. Use `109` instead of `9` to also leave out rows you hid by hand.
- Cell formatting changes only what you see. ROUND changes the number itself.

## Sources

Function versions from Microsoft's [list of Excel functions](https://support.microsoft.com/en-us/office/excel-functions-alphabetical-b3944572-255d-4efb-bb96-c6d90033e188), checked 2026-12-23. Examples tested in LibreOffice, not Excel.
