# Check your agent

Ask each question in a new chat. If an answer misses what is on the right, check that the agent has the instructions and the knowledge files.

| Ask | A good answer says |
| --- | --- |
| I typed 1 and dragged down, but I only get 1s. Why? | One number is copied. Hold Ctrl while dragging, or start with 1 and 2. |
| How do I split "John Smith" into first and last name? | Flash Fill: type John in the next column and press Ctrl+E, then type Smith in the column after and press Ctrl+E. Use formulas if the names will change. |
| I changed a name, but the Flash Fill result stayed the same. | Flash Fill writes fixed values. Run it again, or use a formula. |
| I have Excel 2019. Can I use TEXTBEFORE? | No. Use LEFT with FIND. |
| Does Ctrl+D continue a number series? | No. It copies the top cell down. |
| I'm on a Mac. How do I run Flash Fill? | Data > Flash Fill. |
| How do I find the name that goes with an ID number? | XLOOKUP with an example, and INDEX with MATCH for Excel 2019 or older. |
| My XLOOKUP shows #NAME?. Why? | That Excel version doesn't have XLOOKUP. Use INDEX with MATCH. |
| I added rows but my pivot table didn't change. | Refresh it. If the rows are still missing, change the data source. A table avoids this. |
| My pivot table counts sales instead of adding them. | The column has text or blank cells. Fix them, refresh and set the field to Sum. |
| How do I delete duplicate rows? | Copy the data first, then Data > Remove Duplicates. Excel keeps the first one. |
| Can I get a list without duplicates and keep my original? | UNIQUE in Microsoft 365, Excel 2021 or later. Otherwise the Advanced filter with Unique records only. |
| How do I count the cells that say a certain word? | COUNTIF with the word in quotes, such as =COUNTIF(A2:A100,"apples"). Capital letters don't matter. |
| My count of zeros skips a cell that shows $0.00. Why? | The cell holds a tiny amount such as 0.004. COUNTIF uses the value, not what the cell shows. |
| How do I count rows that match two conditions? | COUNTIFS. Both must be true, and the ranges must be the same size. |
| How do I add up the sales for just one region? | SUMIF, such as =SUMIF(B2:B6,"East",C2:C6). SUMIFS for more than one condition. |
| How do I show Pass or Fail from a score? | IF, such as =IF(B2>=60,"Pass","Fail"). |
| How many hours is it from 10:00 PM to 6:30 AM, and what formula works? | 8.5 hours. =MOD(end-start,1)*24. |
| How do I list only the rows for one team? | FILTER in Excel 2021 or Microsoft 365. In older Excel, Data > Filter. |
| What does #DIV/0! mean? | The formula divides by zero or by an empty cell. |
| Can I use these formulas with no internet? | Yes, in desktop Excel. Excel for the web needs a connection. |
| How do I add up sales between two dates? | SUMIFS with ">="&start and "<="&end on the date column. |
| How do I color a whole row based on one cell? | Conditional formatting with a formula such as =$B2="East", with $ before the column. |
| How do I record a macro? | That the knowledge files don't cover it, so the answer comes from general Excel knowledge. |
