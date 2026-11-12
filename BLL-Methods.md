# BLL method reference

[Home](Home) · [BLL coding](BLL-Coding) · [Examples](BLL-Examples) · [Formatting](Formatting)

BLL expressions are JavaScript with additional functions and modules.
Choose a page for syntax, examples and important differences:

| Function or value | What it does | Guide |
| --- | --- | --- |
| `date` | Format a calendar date or clock time with a locale and time zone. | [date](BLL-Date) |
| `time` | Format an elapsed duration in milliseconds or seconds. | [time](BLL-Time) |
| `number` | Format a number as localized decimal, percent, currency or unit text. | [number](BLL-Number) |
| `now` | Current Unix time in milliseconds, captured at the start of an evaluation. It is a value, not `now()`. | [date and timestamps](BLL-Date#current-time-and-timestamps) |
| `math` | Math.js functions for calculations. | [Math.js](BLL-Math-Lodash#mathjs) |
| `_` | Lodash functions for lists, objects and other data. | [Lodash](BLL-Math-Lodash#lodash) |
| Your functions | Reuse JavaScript functions saved in BLL settings. | [Custom functions](BLL-Functions) |

These are expression features, not necessarily methods available in every
other Homey app. A supporting app must decode the particular text field.
Use `{[ date("dddd") ]}` in supported text, but `date("dddd")` in an
expression-only card. See [BLL coding](BLL-Coding) before copying examples.
