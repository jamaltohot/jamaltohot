# Text formulas

Clean, split and join text.

TEXTJOIN and CONCAT need Excel 2019 or newer, or Microsoft 365. TEXTBEFORE, TEXTAFTER and TEXTSPLIT need Excel 2024 or Microsoft 365. The rest work in Excel 2016 and newer.

## Example data

Cell A3 has extra spaces, so it is shown inside quotes here.

| | A | B |
| --- | --- | --- |
| 1 | Full name | Code |
| 2 | ana lopez | AB-1023-NY |
| 3 | "  Ben   Ito " | CD-88-TX |

## Clean up

| Task | Formula | Result |
| --- | --- | --- |
| Capital first letters | `=PROPER(A2)` | Ana Lopez |
| All capitals | `=UPPER(A2)` | ANA LOPEZ |
| All small letters | `=LOWER(B2)` | ab-1023-ny |
| Remove extra spaces | `=TRIM(A3)` | Ben Ito |
| Swap one thing for another | `=SUBSTITUTE(B2,"-","/")` | AB/1023/NY |

## Pick out part of a text

| Task | Formula | Result |
| --- | --- | --- |
| Number of characters | `=LEN(B2)` | 10 |
| First two characters | `=LEFT(B2,2)` | AB |
| Last two characters | `=RIGHT(B2,2)` | NY |
| Four characters starting at the 4th | `=MID(B2,4,4)` | 1023 |
| Position of the first space | `=FIND(" ",A2)` | 4 |
| First name | `=LEFT(A2,FIND(" ",A2)-1)` | ana |
| Last name | `=MID(A2,FIND(" ",A2)+1,LEN(A2))` | lopez |
| Text before the first dash (2024 or 365) | `=TEXTBEFORE(B2,"-")` | AB |
| Text after the last dash (2024 or 365) | `=TEXTAFTER(B2,"-",-1)` | NY |
| Split across three cells (2024 or 365) | `=TEXTSPLIT(B2,"-")` | AB, 1023, NY |

## Join text and change its type

| Task | Formula | Result |
| --- | --- | --- |
| Join with your own characters | `=A2&" ("&B2&")"` | ana lopez (AB-1023-NY) |
| Join a list with commas (2019 or newer) | `=TEXTJOIN(", ",TRUE,B2:B3)` | AB-1023-NY, CD-88-TX |
| Show a number as money | `=TEXT(1234.5,"$#,##0.00")` | $1,234.50 |
| Turn text into a number | `=VALUE(MID(B2,4,4))+1` | 1024 |

## Watch out for

- **FIND cares about capital letters. SEARCH does not.**
- LEFT, MID, RIGHT and TEXT give text, even when it looks like a number. Use VALUE before doing math with it.
- **#VALUE! from FIND** means the character is not there. `=IFERROR(LEFT(A2,FIND(" ",A2)-1),A2)` keeps the whole text instead.
- For a one-time split or reformat, [Flash Fill](flash-fill-vs-auto-fill.md) is quicker.

## Sources

Function versions from Microsoft's [list of Excel functions](https://support.microsoft.com/en-us/office/excel-functions-alphabetical-b3944572-255d-4efb-bb96-c6d90033e188), checked 2026-12-23. Examples tested in LibreOffice, not Excel.
