# Excel AI Agent: Knowledge Base

Excel tips and how-tos that my AI agent uses to answer Excel questions.

## Set up your agent

1. Copy the text in [instructions.md](instructions.md) into your agent's instructions.
2. Give the agent the files in the `knowledge/` folder to read.
3. Test it with the questions in [check-your-agent.md](check-your-agent.md). Don't give it that file, because it has the answers.

## Contents

### Excel
- [Which formula do I need?](knowledge/excel/formula-finder.md): start here. Also $ references and which Excel version has what.
- [Everyday jobs](knowledge/excel/common-tasks.md): contains a word, between dates, two-way lookups, highlight a row.
- [IF and other tests](knowledge/excel/if-and-logic.md): IF, IFS, AND, OR, IFERROR.
- [Totals, averages and rounding](knowledge/excel/totals-and-averages.md): SUMIFS, AVERAGEIFS, largest, rank, ROUND.
- [Text formulas](knowledge/excel/text-formulas.md): clean, split and join text.
- [Dates and times](knowledge/excel/dates-and-times.md): days, weekdays and hours, including past midnight.
- [Filter and sort](knowledge/excel/filter-and-sort.md): FILTER, SORT, UNIQUE and LET.
- [Error messages](knowledge/excel/errors.md): what each one means and the fix.
- [Flash Fill vs Auto Fill](knowledge/excel/flash-fill-vs-auto-fill.md): which to use, steps, shortcuts, example formulas and troubleshooting.
- [XLOOKUP](knowledge/excel/xlookup.md): look up a value, with formulas for older Excel too.
- [Pivot tables](knowledge/excel/pivot-tables.md): set up the data, make one, change the calculation and refresh.
- [Removing duplicates](knowledge/excel/remove-duplicates.md): highlight, delete or list each value once.
- [Counting cells](knowledge/excel/countif.md): COUNTIF and COUNTIFS for words, numbers, zeros and more than one condition.

## Adding a tip

1. Create a new Markdown file in `knowledge/excel/`, one topic per file.
2. Start with a one-line summary, then the steps, examples and shortcuts.
3. Add a link to it under **Contents** above.
