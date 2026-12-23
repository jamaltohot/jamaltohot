# Error messages

What each Excel error means and how to fix it.

| You see | It means | Try this |
| --- | --- | --- |
| #DIV/0! | dividing by zero or by an empty cell | check the cell you divide by, or use `=IF(B1=0,"",A1/B1)` |
| #N/A | a lookup did not find the value | check spelling and extra spaces, or use IFNA to show a message |
| #NAME? | Excel does not know a word in the formula | check the function name, the quotes around text and your Excel version |
| #VALUE! | the wrong kind of value, often text in math | look for text or spaces in number cells |
| #REF! | a cell the formula used was deleted or is out of range | press Ctrl+Z, or point the formula at the right cells |
| #NUM! | a number Excel cannot work with | check for the square root of a negative, or dates in the wrong order |
| #NULL! | a space where a colon or comma belongs | write `A1:A5` or `A1,A5`, not `A1 A5` |
| #SPILL! | no room for an answer that fills several cells | clear the cells in the way |
| #CALC! | an empty result, such as FILTER with no matches | give FILTER a third part |
| ##### | the column is too narrow, or a date or time is negative | widen the column, or use MOD for times |

A **circular reference** warning means a formula includes its own cell. Change the range so it stops before that cell.

## Example data

| | A | B |
| --- | --- | --- |
| 1 | apple | 0 |
| 2 | 5 | |

## Examples

| Cause | Formula | Result |
| --- | --- | --- |
| Divides by zero | `=A2/B1` | #DIV/0! |
| Looks for something that is not there | `=MATCH("pear",A1:A2,0)` | #N/A |
| Misspelled function | `=SUMM(A2:B2)` | #NAME? |
| Math on a word | `=A1+1` | #VALUE! |
| Square root of a negative number | `=SQRT(-1)` | #NUM! |
| Asks for row 3 of a 2-row list | `=INDEX(A1:A2,3)` | #REF! |

## Find the cause

- On Windows, click the cell and use **Formulas > Evaluate Formula** to work through it one step at a time.
- Fix the cause before you hide an error with IFERROR.

## Sources

General Excel knowledge. The example formulas were tested in LibreOffice, not Excel.
