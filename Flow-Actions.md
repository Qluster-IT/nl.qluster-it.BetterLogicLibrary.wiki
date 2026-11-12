# Flow actions

[Home](Home) · [Flow cards](Flow-Cards) · [Triggers](Flow-Triggers) · [Conditions](Flow-Conditions)

Use an action in the **Then** part of a Flow. Card names can differ between
app versions and languages.

## Set and change variables

| Card | Example |
| --- | --- |
| Set text variable | Set `HouseStatus` to `Away`. This text field supports BLL coding. |
| Set number variable | Set `DoorCount` to `0`. |
| Set boolean variable | Set `GuestMode` to yes or no. |
| Increment / decrement number variable | Increase `DoorCount` by `1` when a door opens. |
| Flip boolean variable | Toggle `GuestMode`. |
| Execute a trigger | Execute a trigger variable, for example from another Flow. |
| Set a variable | Set a text, number or boolean using a text value, including BLL coding. Boolean values are `true` or `false`. |

Existing variables must have an appropriate type. In compatible typed
selectors, select the option to create a new variable and save the Flow;
see [variable lifecycle](Variables#manual-and-automatic-variables).

## Evaluate expressions and text

| Card | Input | Result |
| --- | --- | --- |
| Execute BLL-expression | `2 + 3` | Sets the selected variable. |
| Execute BLL-expression (as Tag) | `2 + 3` | Provides text, number, yes/no and JSON result tags. |
| Execute Text (as Tag) | `Today is {[ date("dddd") ]}` | Provides tags for the decoded text. |
| Execute Math.js expression | `$DoorCount$ + 1` | Evaluates Math.js and sets a number variable. |

BLL expression cards take the expression **without** `{[ ]}`. Text cards
use those delimiters around each embedded expression. Result tags are
available to later cards; choose the appropriate type. Conversion of a result
to other tag types is not the same as checking its original type. See
[BLL coding](BLL-Coding) and [examples](BLL-Examples).

## Format and retrieve data

- **Format datetime**, **Format time** and **Format number** return a
  formatted result tag. See [Formatting](Formatting).
- **Format JSON as CSV** accepts JSON and offers array options; **Format JSON
  as Excel** accepts JSON, an optional schema and sheet settings. See
  [Exports](App-Settings#exports-and-formatting-json).
- **Get all variables** returns a variables tag in JSON, CSV or Base64
  variants, including Excel Base64.
- **Get variable properties** returns last-changed date/time and UTC tick
  tags for the selected variable.
