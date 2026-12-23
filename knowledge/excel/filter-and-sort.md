# Lists that filter and sort themselves

FILTER, SORT and UNIQUE make a new list that updates when the data changes.

They need Excel 2021, Excel 2024, Microsoft 365 or Excel for the web. Older Excel shows #NAME?.

The answer **spills**: you type the formula in one cell and it fills the cells below or beside it.

## Example data

| | A | B | C |
| --- | --- | --- | --- |
| 1 | Name | Team | Sales |
| 2 | Ana | Red | 300 |
| 3 | Ben | Blue | 150 |
| 4 | Cara | Red | 500 |
| 5 | Dev | Blue | 400 |

## Formulas

| Task | Formula | Result |
| --- | --- | --- |
| Names in the Red team | `=FILTER(A2:A5,B2:B5="Red")` | Ana, Cara |
| Say something when nothing matches | `=FILTER(A2:A5,B2:B5="Green","None")` | None |
| Both conditions true | `=FILTER(A2:A5,(B2:B5="Red")*(C2:C5>400))` | Cara |
| Either condition true | `=FILTER(A2:A5,(B2:B5="Blue")+(C2:C5>400))` | Ben, Cara, Dev |
| Names from Z to A | `=SORT(A2:A5,,-1)` | Dev, Cara, Ben, Ana |
| Names by sales, highest first | `=SORTBY(A2:A5,C2:C5,-1)` | Cara, Dev, Ana, Ben |
| Two highest sales | `=LARGE(C2:C5,SEQUENCE(2))` | 500, 400 |
| Each team once | `=UNIQUE(B2:B5)` | Red, Blue |
| Number of different teams | `=COUNTA(UNIQUE(B2:B5))` | 2 |
| Name a value with LET, then use it | `=LET(red,SUMIFS(C2:C5,B2:B5,"Red"),ROUND(red/SUM(C2:C5),2))` | 0.59 |

For whole rows, give FILTER all the columns, as in `=FILTER(A2:C5,B2:B5="Red")`.

## In older Excel

- **Filter:** click in the data, choose **Data > Filter** and use the arrows.
- **Sort:** choose **Data > Sort**.
- **List each value once:** see [Removing duplicates](remove-duplicates.md).

## Watch out for

- **#SPILL!:** something is in the way of the answer. Clear those cells.
- **#CALC!:** FILTER found nothing. Give it a third part, such as `"None"`.
- The condition must cover the same rows as the list you filter.
- Between two conditions, `*` means AND and `+` means OR.

## Sources

Function versions from Microsoft's [list of Excel functions](https://support.microsoft.com/en-us/office/excel-functions-alphabetical-b3944572-255d-4efb-bb96-c6d90033e188), checked 2026-12-23. Examples tested in LibreOffice, not Excel.
