# Flow actions

[Home](Home) · [Flows](Flows) · [Triggers](Flow-Triggers) · [Conditions](Flow-Conditions)

Use an action in the **Then** part of a Flow. Card names can differ between app versions and languages.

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

## Set and change variables

Use typed setters for common values. Use **Set a variable** when one text field must set different types, and validate booleans as exactly `true` or `false`. Use **Execute Text (as Tag)** for a temporary message and **Execute BLL-expression** when the result should be stored.

## Evaluate expressions and text

BLL expression cards take the expression without `{[ ]}`. Text fields use those delimiters around each embedded expression. Result tags are available to later cards; connect the token matching the result type. See [BLL coding](BLL-Coding) and [examples](BLL-Examples).

## Format and retrieve data

Formatting and export cards return tags; they do not automatically send a notification or save a file. Connect each result token to a card that accepts the corresponding type. CSV Base64 has an implementation issue in the 4.2.3 development source; see its card page.
