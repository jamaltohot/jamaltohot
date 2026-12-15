# Flash Fill vs Auto Fill — Excel Tips and Tricks

Auto Fill extends a pattern that already exists (numbers, dates, days, formulas). Flash Fill learns a pattern from examples you type and uses it to extract, split, combine or reformat text.

## Auto Fill

Fills a series or pattern into the cells next to it.

1. Type the starting value, or two values to set a step (e.g. 1 and 2, or Jan and Feb).
2. Select the cell(s) and drag the **fill handle** (the small square at the bottom-right corner) across the range.
3. Excel continues the series. Use the **Auto Fill Options** button that appears to choose Copy Cells, Fill Series, Fill Formatting Only and so on.

Good for: number sequences, dates, days of the week, months, and copying formulas down a column.

Shortcuts: double-click the fill handle to fill down to the end of the data next to it; **Ctrl+D** fills down; **Ctrl+R** fills right.

## Flash Fill

Available in Excel 2013 and later.

1. In the column next to your data, type the result you want for the first row (e.g. "John" from "John Smith").
2. Start typing the second row. Excel shows a grey preview of the rest when it spots the pattern.
3. Press **Enter** to accept, or press **Ctrl+E** (or go to **Data > Flash Fill**).

Good for: splitting full names into first and last names, combining columns, pulling out part of a text string, and reformatting phone numbers, IDs or codes.

## Side by side

| | Auto Fill | Flash Fill |
| --- | --- | --- |
| Purpose | Extend an existing series or pattern | Extract, split, combine or format data |
| How you start | Drag the fill handle | Type one or two examples |
| Shortcut | Double-click the fill handle, Ctrl+D, Ctrl+R | Ctrl+E |
| Works on | Numbers, dates, days, formulas | Text patterns from a nearby column |
| Updates when the source changes | Yes, if it filled formulas | No: the results are fixed values |
| Version | All versions | Excel 2013 and later |

## Tips

- **Flash Fill not working?** Check that Flash Fill is on (**File > Options > Advanced > Automatically Flash Fill**). Also make sure your example column sits right next to the data with no blank column between. Then give one or two more examples and press Ctrl+E again.
- Flash Fill results are fixed values. If the source data changes, run Flash Fill again or use formulas instead (e.g. TEXTBEFORE / TEXTAFTER).
- Check Flash Fill results on irregular data, such as middle names or missing values, because it can guess the wrong pattern.

Source: r/Excel247 post "Flash Fill Vs Auto Fill - Excel Tips and Tricks" (ExcelTips247).
