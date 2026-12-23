# IF and other tests

Make a formula choose what to show.

IF, AND, OR, NOT and IFERROR work in every current version. IFNA needs Excel 2013 or newer. IFS and SWITCH need Excel 2019 or newer, or Microsoft 365.

## How to write IF

`=IF(test, answer if true, answer if false)`

Tests use `=`, `<>` (not equal), `>`, `<`, `>=` and `<=`. Put text in quotes and leave numbers without them.

## Example data

| | A | B | C |
| --- | --- | --- | --- |
| 1 | Name | Score | Paid |
| 2 | Ana | 92 | Yes |
| 3 | Ben | 75 | No |
| 4 | Cara | 58 | Yes |
| 5 | Dev | | No |

## Formulas

| Task | Formula | Result |
| --- | --- | --- |
| Pass at 60 or more | `=IF(B2>=60,"Pass","Fail")` | Pass |
| The same test for Cara | `=IF(B4>=60,"Pass","Fail")` | Fail |
| Both must be true | `=IF(AND(B2>=60,C2="Yes"),"Ready","Check")` | Ready |
| Either one is enough | `=IF(OR(B3>=90,C3="Yes"),"OK","Check")` | Check |
| The opposite of a test | `=IF(NOT(C3="Yes"),"Remind","Done")` | Remind |
| Grade bands (2019 or newer) | `=IFS(B2>=90,"A",B2>=80,"B",B2>=70,"C",TRUE,"D")` | A |
| Grade bands in any version | `=IF(B3>=90,"A",IF(B3>=80,"B",IF(B3>=70,"C","D")))` | C |
| Turn one value into another (2019 or newer) | `=SWITCH(C2,"Yes","Paid","No","Owes","?")` | Paid |
| Say when a cell is empty | `=IF(B5="","Missing","Entered")` | Missing |
| An empty cell counts as 0 in a test | `=IF(B5>=60,"Pass","Fail")` | Fail |
| Message instead of any error | `=IFERROR(B2/B5,"No score")` | No score |
| Message only when not found | `=IFNA(MATCH("Eve",A2:A5,0),"Not on list")` | Not on list |

## Watch out for

- **IF inside IF** and **IFS** stop at the first true test, so test the highest band first.
- **IFS shows #N/A** when no test is true. End with `TRUE` and an answer for everything else.
- **IFERROR hides every error**, including typing mistakes. For lookups, IFNA is safer.
- **Empty cells:** check for them first, as in `=IF(B5="","",IF(B5>=60,"Pass","Fail"))`.

## Sources

Function versions from Microsoft's [list of Excel functions](https://support.microsoft.com/en-us/office/excel-functions-alphabetical-b3944572-255d-4efb-bb96-c6d90033e188), checked 2026-12-23. Examples tested in LibreOffice, not Excel.
