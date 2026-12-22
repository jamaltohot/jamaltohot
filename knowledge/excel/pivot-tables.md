# Pivot tables

A **pivot table** totals, counts or averages a long list by category, without writing formulas.

The steps and shortcuts are for Excel on Windows. Differences are under [Mac and Excel for the web](#mac-and-excel-for-the-web).

## Get the data ready

- One header row, with a different, non-blank label on every column. No merged cells.
- No blank rows or columns inside the data.
- One kind of data in each column. Don't mix text into a number column.
- Best: click in the data and press **Ctrl+T** to make it a table. New rows are then included when you refresh.

## Make one

1. Click any cell in the data.
2. Go to **Insert > PivotTable**.
3. Choose **New Worksheet** and click **OK**.
4. In the field list, drag a category to **Rows** and a number to **Values**.

## Example

| Region | Product | Sales |
| --- | --- | --- |
| East | Apples | 100 |
| West | Apples | 150 |
| East | Pears | 50 |
| West | Pears | 200 |
| East | Apples | 25 |

Region in **Rows** and Sales in **Values** gives:

| Region | Sum of Sales |
| --- | --- |
| East | 175 |
| West | 350 |
| Grand Total | 525 |

Add Product to **Columns** to split each region. East is Apples 125 and Pears 50. West is Apples 150 and Pears 200.

## Sum, Count or Average

In the **Values** box, click the arrow beside the field, choose **Value Field Settings**, pick the calculation and click **OK**.

## Refresh

With the pivot table selected, press **Alt+F5**, or right-click it and choose **Refresh**. To refresh every pivot table in the workbook, use **PivotTable Analyze > Refresh > Refresh All**.

Some newer Microsoft 365 versions can refresh on their own (the **Auto Refresh** button). Older versions don't, so refresh after changing the data.

## Mac and Excel for the web

**Mac:**

- Make one: click in the data, then **Insert > PivotTable**.
- Change the calculation: **Field Settings > Summarize by**.
- Refresh: Control-click the pivot table and choose **Refresh**.

**Excel for the web:**

- Make one: select the data, then **Insert > PivotTable**.
- Change the calculation: right-click a value and choose **Summarize Values By**.
- Refresh: right-click the pivot table and choose **Refresh**.

## Troubleshooting

- **"PivotTable field name is not valid":** a column has no header.
- **It shows Count instead of Sum:** the column has text or blank cells. Fix them, refresh, then set the field to Sum.
- **New rows are missing after a refresh:** they are outside the data range. Use **PivotTable Analyze > Change Data Source**. Making the data a table first avoids this.
- **Numbers look old:** refresh.

## Sources

Checked on 2026-12-22 against Microsoft's [Create a PivotTable](https://support.microsoft.com/en-us/office/create-a-pivottable-to-analyze-worksheet-data-a9a84538-bfe9-40a9-a8e9-f99134456576) and [Refresh PivotTable data](https://support.microsoft.com/en-us/office/refresh-pivottable-data-6d24cece-a038-468a-8176-8b6568ca9be2).
