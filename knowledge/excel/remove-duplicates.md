# Removing duplicates

Find repeated rows, then highlight them, delete them, or make a separate clean list.

The steps and shortcuts are for Excel on Windows. Differences are under [Mac and Excel for the web](#mac-and-excel-for-the-web).

## Which one to use

| You want to | Use |
| --- | --- |
| See what repeats, without changing anything | Highlight duplicates |
| Delete the repeated rows | Remove Duplicates |
| Keep the original and get a clean list that updates | UNIQUE (Microsoft 365, Excel 2021 or 2024, Excel for the web) |
| Hide repeats in older Excel without deleting | Advanced filter |

## Highlight duplicates

1. Select the cells.
2. Go to **Home > Conditional Formatting > Highlight Cells Rules > Duplicate Values** and click **OK**.

This colors values that repeat in the cells you selected, not whole matching rows.

## Remove Duplicates

1. **Copy the data to another sheet first.** This deletes rows for good.
2. Select the data.
3. Go to **Data > Remove Duplicates**.
4. Tick the columns that decide what counts as a repeat, then click **OK**.

Excel keeps the first one and deletes the later rows. It ignores capital letters, so ann and Ann count as a repeat. If you made a mistake, press **Ctrl+Z** right away.

## Example

| | A | B |
| --- | --- | --- |
| 1 | Name | Email |
| 2 | Ana | ana@example.com |
| 3 | Ben | ben@example.com |
| 4 | Ana | ana@example.com |
| 5 | Ana Lee | ana@example.com |

| Ticked columns | Names left |
| --- | --- |
| Name and Email | Ana, Ben, Ana Lee |
| Email only | Ana, Ben |

## Formulas

| Task | Formula | Result |
| --- | --- | --- |
| Count how often a name appears (fill down) | `=COUNTIF($A$2:$A$5,A2)` | 2 beside each Ana |
| Mark only the later copies (fill down) | `=COUNTIF($A$2:A2,A2)>1` | TRUE on row 4 only |
| List each name once | `=UNIQUE(A2:A5)` | Ana, Ben, Ana Lee |
| List names that appear exactly once | `=UNIQUE(A2:A5,,TRUE)` | Ben, Ana Lee |

## Advanced filter

Go to **Data > Advanced** (in Sort & Filter), tick **Unique records only** and click **OK**. It hides repeats and deletes nothing.

## Mac and Excel for the web

**Excel for the web:** go to **Data > Remove Duplicates**, untick the columns you don't want compared and click **OK**. **Ctrl+Z** brings the rows back.

**Mac:** **Data > Remove Duplicates** is there too. Other menus have not been checked for this note.

## Troubleshooting

- **Rows that look the same were kept:** check for extra spaces. Clean them with `=TRIM(A2)` first.
- **The same date or number counted as different:** Excel compares what you see in the cell. Give the column one format first.
- **UNIQUE shows #SPILL!:** clear the cells below it.
- **UNIQUE shows #NAME?:** this Excel version doesn't have it. Use the Advanced filter.

## Sources

Checked on 2026-12-22 against Microsoft's [Find and remove duplicates](https://support.microsoft.com/en-us/office/find-and-remove-duplicates-00e35bea-b46a-4d5d-b28e-66a552dc138d), [Filter for unique values or remove duplicate values](https://support.microsoft.com/en-us/office/filter-for-unique-values-or-remove-duplicate-values-ccf664b0-81d6-449b-bbe1-8daaec1e83c2) and [UNIQUE function](https://support.microsoft.com/en-us/office/unique-function-c5ab87fd-30a3-4ce9-9d1a-40204fb85e1e).
