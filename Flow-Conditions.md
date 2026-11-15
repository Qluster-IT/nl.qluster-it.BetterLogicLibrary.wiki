# Flow conditions

[Home](Home) · [Flows](Flows) · [Triggers](Flow-Triggers) · [Actions](Flow-Actions)

Use a condition in the **And** part of a Flow to decide whether it continues.

| Card | Purpose |
| --- | --- |
| [Text contains / Text does not contain](Flow-condition-Text-Contains) | Checks whether a text variable contains the supplied text; Homey also offers the inverted variant. |
| [Text starts with / Text does not start with](Flow-condition-Text-Starts-With) | Checks the start of a text variable against the supplied text; Homey also offers the inverted variant. |
| [Text is exact / Text is not exactly](Flow-condition-Text-Is-Exact) | Checks whether a text variable equals the supplied text; Homey also offers the inverted variant. |
| [Number is exactly / Number is not exactly](Flow-condition-Number-Is-Exactly) | Checks whether a number variable equals the supplied number; Homey also offers the inverted variant. |
| [Greater than / Not greater than](Flow-condition-Number-Greater-Than) | Checks whether a number variable is strictly greater than the supplied number. |
| [Less than / Not less than](Flow-condition-Number-Less-Than) | Checks whether a number variable is strictly less than the supplied number. |
| [Variable is true / Variable is false](Flow-condition-Yes-No-Variable-Is-True) | Checks the selected yes/no variable; Homey offers its opposite as the inverted variant. |
| [Math.js expression is true / is false](Flow-condition-MathJS-Expression) | Evaluates a Math.js expression as a yes/no Flow condition. |
| [BLL expression is true / is false](Flow-condition-BLL-Expression-Condition) | Evaluates a BLL expression as a yes/no Flow condition. |

## Compare variables

Text contains, prefix, and exact comparisons ignore letter case in the current implementation. Number exact is strict equality; greater-than and less-than are strict boundaries. Use a Math.js expression for inclusive comparisons or more complex numeric tests.

## Expression conditions

Use Math.js syntax and `$VariableName$` references in the Math.js card. Use BLL expressions without `{[ ]}`. A condition must produce boolean `true`; an evaluation error stops the Flow. Test expressions in BLL settings first.
