# Flash Fill vs Auto Fill

**Auto Fill** continues a series or copies a formula. **Flash Fill** learns a text pattern from examples you type, then splits, combines or reformats your data.

The steps and shortcuts are for Excel on Windows. Differences are under [Mac and Excel for the web](#mac-and-excel-for-the-web).

## Which one to use

| You want to | Use |
| --- | --- |
| Number rows, or list dates, days or months | Auto Fill |
| Copy a formula down a column | Auto Fill |
| Split, combine or reformat text one time | Flash Fill (Ctrl+E) |
| Do the same and have it update when the data changes | A formula, filled down with Auto Fill |

## Auto Fill

1. Type the first value.
2. Drag the **fill handle** (the small square at the bottom-right corner of the cell) across the cells you want filled.

What you get depends on what you start with:

| Start with | Dragging gives |
| --- | --- |
| One number, such as 1 | 1, 1, 1 (a copy). Hold **Ctrl** while dragging to get 1, 2, 3 |
| Two numbers, such as 2 and 4 (select both) | 2, 4, 6, 8 |
| A date, day or month, such as Mon | Mon, Tue, Wed |
| Text ending in a number, such as Item 1 | Item 1, Item 2, Item 3 |

The **Auto Fill Options** button that appears afterward switches between Copy Cells and Fill Series.

Shortcuts:

- **Double-click the fill handle** to fill down as far as the neighboring column has data.
- **Ctrl+D** copies the top cell of a selection down. **Ctrl+R** copies the left cell to the right. Neither one counts up a series.

## Flash Fill

Excel 2013 and later.

1. In a column right next to your data, type the result you want for the first row.
2. Start typing the second row. If Excel shows a grey preview, press **Enter** to accept it.
3. No preview? Press **Ctrl+E**, or use **Data > Flash Fill**.

## Examples

Flash Fill can do each of these. The formulas give the same result, update when the data changes, and also work in older Excel.

| Task | Data | Result | Formula |
| --- | --- | --- | --- |
| First name | A2: John Smith | John | `=LEFT(A2,FIND(" ",A2)-1)` |
| Last name | A2: John Smith | Smith | `=MID(A2,FIND(" ",A2)+1,LEN(A2))` |
| Last name when there is a middle name | A2: John Q Smith | Smith | `=TRIM(RIGHT(SUBSTITUTE(A2," ",REPT(" ",LEN(A2))),LEN(A2)))` |
| Combine names | A2: John, B2: Smith | John Smith | `=A2&" "&B2` |
| Last name, first name | A2: John, B2: Smith | Smith, John | `=B2&", "&A2` |
| Initials | A2: John Smith | JS | `=LEFT(A2,1)&MID(A2,FIND(" ",A2)+1,1)` |
| Email domain | A2: jsmith@example.com | example.com | `=MID(A2,FIND("@",A2)+1,LEN(A2))` |
| Phone number | A2: 5551234567 | (555) 123-4567 | `=TEXT(A2,"(000) 000-0000")` |

The "Last name" and "Initials" formulas expect two words (first and last). "First name", "Last name" and "Initials" show #VALUE! if there is no space.

- **Extra spaces in names?** Use `TRIM(A2)` everywhere a name formula says `A2`.
- **Phone numbers with dashes?** The phone formula above needs a plain number. Use `=TEXT(SUBSTITUTE(A2,"-",""),"(000) 000-0000")` instead.

Microsoft 365, Excel 2024 and Excel for the web have shorter versions (older Excel shows #NAME? for these):

- First name: `=TEXTBEFORE(A2," ")`
- Last name, even with a middle name: `=TEXTAFTER(A2," ",-1)`

## Mac and Excel for the web

**Mac:**

- Run Flash Fill from **Data > Flash Fill**.
- **Cmd+D** (or Ctrl+D) fills down. **Cmd+R** (or Ctrl+R) fills right.
- To count 1, 2, 3, start with two numbers, or choose **Fill Series** under **Auto Fill Options**.
- Settings are under **Excel > Preferences**, not File > Options.

**Excel for the web:**

- Press **Ctrl+E** to run Flash Fill.
- Other shortcuts and menus have not been checked for this note.

## Troubleshooting

- **No fill handle:** turn on **File > Options > Advanced > Enable fill handle and cell drag-and-drop**.
- **Auto Fill repeats the same number:** hold **Ctrl** while dragging, or start with two numbers.
- **Flash Fill does nothing:** check that **File > Options > Advanced > Automatically Flash Fill** is on, keep your example column right next to the data, type one or two more examples and press **Ctrl+E**.
- **Flash Fill filled something wrong:** it guesses from your examples. Type an example of the odd case (a middle name, a missing value) and check the results.
- **Results did not change after you edited the data:** Flash Fill writes fixed values. Run it again, or use a formula.

## Sources

- r/Excel247 post "Flash Fill Vs Auto Fill - Excel Tips and Tricks" (ExcelTips247), with added examples and corrections.
- Microsoft pages used to check parts of this note (2026-12-22): [Using Flash Fill](https://support.microsoft.com/en-us/excel/using-flash-fill-in-excel), [Fill data automatically](https://support.microsoft.com/en-us/office/fill-data-automatically-in-worksheet-cells-74e31bdd-d993-45da-aa82-35a236c5b5db), [Enter a series](https://support.microsoft.com/en-us/excel/enter-a-series-of-numbers-dates-or-other-items), [TEXTAFTER](https://support.microsoft.com/en-us/excel/functions/textafter-function), [Keyboard shortcuts](https://support.microsoft.com/en-us/office/keyboard-shortcuts-in-excel-1798d9d5-842a-42b8-9c99-9b7213f0040f).
