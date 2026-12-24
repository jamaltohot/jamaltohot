# Which formula do I need?

Find the job in the table, then use the matching note.

| I want to | Use | Note |
| --- | --- | --- |
| Add up numbers, or only the rows that match | SUM, SUMIF, SUMIFS | [Totals and averages](totals-and-averages.md) |
| Average, largest, smallest, rank or round | AVERAGE, MAX, MIN, LARGE, ROUND | [Totals and averages](totals-and-averages.md) |
| Count cells or rows that match | COUNTIF, COUNTIFS | [Counting cells](countif.md) |
| Choose an answer from a test | IF, IFS, AND, OR | [IF and other tests](if-and-logic.md) |
| Show a message instead of an error | IFERROR, IFNA | [IF and other tests](if-and-logic.md) |
| Look something up | XLOOKUP, or INDEX with MATCH | [XLOOKUP](xlookup.md) |
| Clean, split or join text | TRIM, PROPER, LEFT, MID, TEXTJOIN | [Text formulas](text-formulas.md) |
| Split or reformat text once, with no formula | Flash Fill | [Flash Fill vs Auto Fill](flash-fill-vs-auto-fill.md) |
| Count days, or hours between times | DATEDIF, NETWORKDAYS, MOD | [Dates and times](dates-and-times.md) |
| Make a list that filters or sorts itself | FILTER, SORT, UNIQUE | [Filter and sort](filter-and-sort.md) |
| Test if a cell contains a word, count words, percent change, sums between dates | SEARCH, SUMIFS | [Everyday jobs](common-tasks.md) |
| Look up by row and column, or by two conditions | INDEX with MATCH, XLOOKUP | [Everyday jobs](common-tasks.md) |
| Highlight a whole row | Conditional formatting | [Everyday jobs](common-tasks.md) |
| Delete repeated rows | Remove Duplicates | [Removing duplicates](remove-duplicates.md) |
| Summarize a big table | Pivot table | [Pivot tables](pivot-tables.md) |
| Fix something like #N/A | | [Error messages](errors.md) |

## Copying formulas: the $ sign

| Written as | When you copy the formula |
| --- | --- |
| `A1` | the column and the row both move |
| `$A$1` | nothing moves |
| `A$1` | the row stays, the column moves |
| `$A1` | the column stays, the row moves |

In `=B2*$E$1` copied down one row, B2 becomes B3 and E1 stays put. While typing a formula in Excel for Windows, press **F4** to switch between these.

## Which Excel version

Microsoft 365 and Excel for the web have all of these.

| The function needs | Functions |
| --- | --- |
| Excel 2019 or newer | IFS, SWITCH, TEXTJOIN, CONCAT, MAXIFS, MINIFS |
| Excel 2021 or newer | XLOOKUP, FILTER, SORT, SORTBY, UNIQUE, SEQUENCE, LET |
| Excel 2024 or newer | TEXTBEFORE, TEXTAFTER, TEXTSPLIT |
| Excel 2016 is enough | everything else in these notes |

On Windows, **File > Account** shows which Excel you have.

## With no internet

The formulas in these notes are worked out on your own computer, so desktop Excel can use them with no internet. Excel for the web needs a connection. Functions that fetch things from online, such as WEBSERVICE and STOCKHISTORY, are left out.

## Sources

Function versions from Microsoft's [list of Excel functions](https://support.microsoft.com/en-us/office/excel-functions-alphabetical-b3944572-255d-4efb-bb96-c6d90033e188), checked 2026-12-23.
