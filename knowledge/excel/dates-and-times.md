# Dates and times

Work out days between dates, due dates, and hours between two times.

Excel stores a date as a number of days and a time as a part of one day, so you can add and subtract them. These all work in Excel 2016 and newer.

## Today and now

| Type or press | You get |
| --- | --- |
| `=TODAY()` | today's date, which changes each day |
| `=NOW()` | the date and time, updated when the sheet recalculates |
| **Ctrl+;** | today's date, fixed (Windows) |
| **Ctrl+Shift+;** | the time now, fixed (Windows) |

## Example data

| | A | B | C | D |
| --- | --- | --- | --- | --- |
| 1 | Name | Date | Start | End |
| 2 | Ana | 2024-03-15 | 9:00 | 17:30 |
| 3 | Ben | 2026-12-01 | 22:00 | 6:30 |

## Dates

If a date answer shows as a plain number such as 45366, format the cell as a date.

| Task | Formula | Result |
| --- | --- | --- |
| Day of the week | `=TEXT(B2,"dddd")` | Friday |
| The year | `=YEAR(B2)` | 2024 |
| The month number | `=MONTH(B2)` | 3 |
| 90 days later | `=B2+90` | 2024-06-13 |
| Same day next month | `=EDATE(B2,1)` | 2024-04-15 |
| Last day of that month | `=EOMONTH(B2,0)` | 2024-03-31 |
| Days between two dates | `=B3-B2` | 991 |
| Full years between | `=DATEDIF(B2,B3,"Y")` | 2 |
| Full months between | `=DATEDIF(B2,B3,"M")` | 32 |
| Weekdays (Mon to Fri) to the end of 2026 | `=NETWORKDAYS(B3,DATE(2026,12,31))` | 23 |
| The same, skipping a holiday | `=NETWORKDAYS(B3,DATE(2026,12,31),DATE(2026,12,25))` | 22 |
| 10 weekdays later | `=WORKDAY(B3,10)` | 2026-12-15 |

For someone's age from a birth date in B2, use `=DATEDIF(B2,TODAY(),"Y")`.

## Hours between two times

| Task | Formula | Result |
| --- | --- | --- |
| Hours from start to end on the same day | `=(D2-C2)*24` | 8.5 |
| Hours when the end is after midnight | `=MOD(D3-C3,1)*24` | 8.5 |
| Take off a 30-minute break | `=MOD(D2-C2,1)*24-0.5` | 8 |
| Show as hours and minutes | `=TEXT(MOD(D3-C3,1),"h:mm")` | 8:30 |

`MOD(end-start,1)` works whether or not the times cross midnight, so it is the safest one to copy down. If the answer shows as a time, format the cell as a number.

## Watch out for

- **#####** in a time cell often means a negative time. Use MOD as above.
- **Totals over 24 hours** need the cell format `[h]:mm`.
- **A date sitting on the left side of its cell** is probably text, and date math will not work on it. Type it again as a date.
- **DATEDIF** does not show up in Excel's formula suggestions. Microsoft advises against its `"MD"` option.

## Sources

Checked 2026-12-23 against Microsoft's [DATEDIF function](https://support.microsoft.com/en-us/office/datedif-function-25dba1a4-2812-480b-84dd-8b32a451b35c). Examples tested in LibreOffice, not Excel.
