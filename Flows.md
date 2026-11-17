# Flows

[Home](Home) · [Getting started](Getting-Started) · [Variables](Variables) · [Devices](Devices)

This is the complete index of current Better Logic Library app cards. The app-card tables are derived from the manifest. Each card links to its own page with arguments, outputs, behavior, an example, and limitations. Device cards come from Homey’s built-in capabilities and are documented separately.

## App flowcards

## App triggers

| Card | Purpose |
| --- | --- |
| [A variable changed](Flow-trigger-Variable-Changed) | Starts when the selected BLL variable changes to a different value. |
| [A variable is set](Flow-trigger-Variable-Is-Set) | Starts whenever the selected BLL variable is written, even if its value stays the same. |
| [A number variable changed](Flow-trigger-Number-Variable-Changed) | Starts when a selected number changes by at least the threshold in the chosen direction. |
| [One of these variables changed](Flow-trigger-One-of-These-Variables-Changed) | Starts when any named variable in a comma-separated list changes. |
| [Any variable changed (DEBUG)](Flow-trigger-Any-Variable-Changed-Debug) | A diagnostic trigger entry exposed by the current manifest for variable changes. |
| [Any variable changed](Flow-trigger-Any-Variable-Changed) | Starts on a BLL value change and provides the changed variable name, type, and typed value as trigger tokens. |
| [When a number variable has been a certain value for a period](Flow-trigger-Number-Variable-Sustained) | Starts after a number comparison remains true for the configured duration. |
| [When a text variable has been a certain value for a period](Flow-trigger-Text-Variable-Sustained) | Starts after a text comparison remains true for the configured duration. |
| [When a yes/no variable has been a certain value for a period](Flow-trigger-Yes-No-Variable-Sustained) | Starts after a yes/no comparison remains true for the duration. |

## App conditions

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

## App actions

| Card | Purpose |
| --- | --- |
| [Format datetime](Flow-action-Format-DateTime) | Formats a date/time value and returns it in a text result tag. |
| [Format time](Flow-action-Format-Time) | Formats a duration and returns it as text. |
| [Format number](Flow-action-Format-Number) | Formats a number as a locale-aware decimal, currency, percent, or unit string. |
| [Format JSON as CSV](Flow-action-Format-JSON-as-CSV) | Converts JSON data into comma-separated text and returns a result tag. |
| [Format JSON as Excel](Flow-action-Format-JSON-as-Excel) | Converts JSON into Excel workbook data and returns a result tag. |
| [Execute BLL-expression (as Tag)](Flow-action-Execute-BLL-Expression-as-Tag) | Evaluates a BLL expression and exposes text, number, yes/no, and JSON tags. |
| [Execute Text (as Tag)](Flow-action-Execute-Text-as-Tag) | Decodes a text field with embedded BLL coding and exposes the result as tags. |
| [Execute BLL-expression](Flow-action-Execute-BLL-Expression) | Evaluates a BLL expression and stores the result in the selected variable. |
| [Set a variable](Flow-action-Set-a-Variable) | Sets a text, number, or yes/no variable from a text field, including decoded BLL coding. |
| [Set text variable](Flow-action-Set-Text-Variable) | Sets a selected text variable, decoding BLL coding in its text field. |
| [Set number variable](Flow-action-Set-Number-Variable) | Sets a selected number variable to the configured numeric value. |
| [Set boolean variable](Flow-action-Set-Boolean-Variable) | Sets a selected yes/no variable to the checkbox value. |
| [Increment number variable](Flow-action-Increment-Number-Variable) | Adds the configured amount to a selected number variable. |
| [Decrement number variable](Flow-action-Decrement-Number-Variable) | Subtracts the configured amount from a selected number variable. |
| [Execute Math.js expression](Flow-action-Execute-MathJS-Expression) | Evaluates a Math.js expression and writes the numeric result to a selected number variable. |
| [Flip boolean variable](Flow-action-Flip-Boolean-Variable) | Changes a selected yes/no value from true to false or false to true. |
| [Execute a trigger](Flow-action-Execute-a-Trigger) | Executes a selected trigger variable so its matching BLL trigger Flows can run. |
| [Get all variables](Flow-action-Get-All-Variables) | Returns the BLL variable collection in the chosen export format as a tag. |
| [Get variable properties](Flow-action-Get-Variable-Properties) | Returns the variable’s last-set time as a formatted string and numeric timestamp tag. |

## Device flowcards

### BitFlip

| Card | Purpose |
| --- | --- |
| [BitFlip: When turned on](Devices-BitFlip-Flowcards-When-Turned-On) | Starts when the on/off capability changes to on. |
| [BitFlip: When turned off](Devices-BitFlip-Flowcards-When-Turned-Off) | Starts when the on/off capability changes to off. |
| [BitFlip: Is on / is off](Devices-BitFlip-Flowcards-Is-On) | Checks the current on/off value; Homey provides the inverse. |
| [BitFlip: Turn on](Devices-BitFlip-Flowcards-Turn-On) | Sets the linked boolean variable to true. |
| [BitFlip: Turn off](Devices-BitFlip-Flowcards-Turn-Off) | Sets the linked boolean variable to false. |

### NumSlide

| Card | Purpose |
| --- | --- |
| [NumSlide: Dim level changed](Devices-NumSlide-Flowcards-Dim-Level-Changed) | Starts when the slider capability changes. |
| [NumSlide: Compare dim level](Devices-NumSlide-Flowcards-Compare-Dim-Level) | Checks the slider’s current numeric level using Homey’s available capability conditions. |
| [NumSlide: Set dim level](Devices-NumSlide-Flowcards-Set-Dim-Level) | Sets the slider level and linked variable. |

### Trigger

| Card | Purpose |
| --- | --- |
| [Trigger: Button pressed](Devices-Trigger-Flowcards-Button-Pressed) | Starts when Homey reports that the button capability was pressed. |

## Related guides

- [BLL coding and expressions](BLL-Coding)
- [Examples](BLL-Examples)
- [Live Flow examples](Flow-Examples#live-bll-variables-devices-and-flow)
- [Formatting](Formatting)
- [Variables](Variables)

App cards reflect manifest version 4.2.3; capability-generated labels can vary by Homey language or version.
