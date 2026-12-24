# Everyday jobs

Ready-made formulas for jobs that come up often.

## Example data

The dates in column A are real dates. H2 has extra spaces, so it is shown inside quotes.

| | A | B | C | D | E | F | G | H |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Date | Region | Product | Sales | Size | Red | Blue | Note |
| 2 | 2026-01-05 | East | Apples | 100 | Small | 5 | 6 | "call  back next week " |
| 3 | 2026-01-20 | West | Pears | 200 | Large | 8 | 9 | |
| 4 | 2026-02-03 | East | Pears | 150 | | | | |
| 5 | 2026-02-17 | West | Apples | 50 | | | | |
| 6 | 2026-03-02 | East | Apples | 300 | | | | |

## Text

| Job | Formula | Result |
| --- | --- | --- |
| Does the cell contain "app"? | `=ISNUMBER(SEARCH("app",C2))` | TRUE |
| Answer Yes or No instead | `=IF(ISNUMBER(SEARCH("pear",C3)),"Yes","No")` | Yes |
| Count the words in a cell | `=LEN(TRIM(H2))-LEN(SUBSTITUTE(H2," ",""))+1` | 4 |
| Count the words (2024 or 365) | `=COUNTA(TEXTSPLIT(TRIM(H2)," "))` | 4 |

SEARCH ignores capital letters. The first word-count formula gives 1 for an empty cell.

## Lists

| Job | Formula | Result |
| --- | --- | --- |
| How many different products (2021 or newer) | `=COUNTA(UNIQUE(C2:C6))` | 2 |
| The same in any version | `=SUMPRODUCT(1/COUNTIF(C2:C6,C2:C6))` | 2 |
| Is a value in the list? | `=IF(COUNTIF($C$2:$C$6,"Bananas"),"OK","Missing")` | Missing |

The "any version" formula shows #DIV/0! if the range has an empty cell. To compare two lists, put the COUNTIF formula next to the first list, point it at the second list, and copy it down.

## Dates and amounts

| Job | Formula | Result |
| --- | --- | --- |
| Sales from 1 January to 15 February | `=SUMIFS(D2:D6,A2:A6,">="&DATE(2026,1,1),A2:A6,"<="&DATE(2026,2,15))` | 450 |
| Sales in one month (February) | `=SUMIFS(D2:D6,A2:A6,">="&DATE(2026,2,1),A2:A6,"<"&EDATE(DATE(2026,2,1),1))` | 200 |
| Percent change from 200 to 150 (format as %) | `=(D4-D3)/D3` | -0.25 |

To count rows instead of adding them, use COUNTIFS with the same date conditions and leave out the first range.

## Lookups

| Job | Formula | Result |
| --- | --- | --- |
| Look up by row and column (Large, Blue) | `=INDEX(F2:G3,MATCH("Large",E2:E3,0),MATCH("Blue",F1:G1,0))` | 9 |
| Match two conditions (2021 or newer) | `=XLOOKUP(1,(B2:B6="East")*(C2:C6="Pears"),D2:D6)` | 150 |
| Match two conditions in older Excel | `=INDEX(D2:D6,MATCH(1,(B2:B6="East")*(C2:C6="Pears"),0))` | 150 |

In Excel 2019 or older, finish the last formula with **Ctrl+Shift+Enter** instead of Enter.

## Highlight a whole row

1. Select the rows, such as A2:D6.
2. Choose **Home > Conditional Formatting > New Rule**.
3. Choose **Use a formula to determine which cells to format**.
4. Type the test for the first row you selected, then pick a color under **Format**.

| Job | Formula | Result |
| --- | --- | --- |
| Color East rows (row 2 matches) | `=$B2="East"` | TRUE |
| Row 3 does not match | `=$B3="East"` | FALSE |

The `$` before the column letter makes every cell in the row look at column B.

## Sources

Formula patterns checked on 2026-12-24 against exceljet's pages on [text in a cell](https://exceljet.net/formulas/cell-contains-specific-text), [unique values](https://exceljet.net/formulas/count-unique-values), [sums between dates](https://exceljet.net/formulas/sum-if-date-is-between), [sum by month](https://exceljet.net/formulas/sum-by-month), [two-way lookup](https://exceljet.net/formulas/two-way-lookup-with-index-and-match), [several conditions](https://exceljet.net/formulas/xlookup-with-multiple-criteria), [missing values](https://exceljet.net/formulas/find-missing-values), [word counts](https://exceljet.net/formulas/count-total-words-in-a-cell) and [highlighting rows](https://exceljet.net/formulas/highlight-entire-rows). The examples are our own, tested in LibreOffice, not Excel.
