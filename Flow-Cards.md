# Flow cards

[Home](Home) · [Variables](Variables) · [BLL coding](BLL-Coding)

Card names below are in English. Availability and arguments depend on the
installed version.

## When: triggers

| Card | Use |
| --- | --- |
| A variable changed | React when the selected value actually changes. |
| A variable is set | React when it is set, even to the same value. |
| A number variable changed | React to a selected numeric change, increase or decrease and amount. |
| One of these variables changed | Enter names separated by commas; tags do not work in this field. |
| Any variable changed | Intended to react to a change and provide name, type and value tokens. See the limitation below. |
| When a number, text or yes/no variable has been a certain value for a period | Wait for a condition to remain true; choose once or repeatedly. The card is intended to keep working after Homey or the app restarts. |

Example: use the sustained number card for a temperature above a chosen
threshold for five minutes. Choose **once** for one notification, or
**repeatedly** to notify at the configured interval while the condition holds.

> In the 4.2.3 development source, the **Any variable changed** and debug
> trigger listeners return false, so Flows using them may not continue.
> Use a selected-variable or comma-separated trigger instead and test your
> installed version.

## And: conditions

Compare text with **contains**, **starts with** or **is exact**; compare a
number with **is exactly**, **greater than** or **less than**; or check whether
a boolean is true or false. Text comparisons are case-insensitive.

**Math.js expression** and **BLL expression** evaluate different languages.
Use them when a simple comparison is insufficient; see
[BLL coding](BLL-Coding#mathjs-flow-cards).

## Then: actions

| Group | Cards and use |
| --- | --- |
| Variables | Set text, number or boolean; increment/decrement a number; flip a boolean; execute a trigger. |
| General setting | **Set a variable** accepts text and BLL coding, then converts for the selected variable's type. For boolean values use `true` or `false`. |
| Expressions | Execute a BLL expression into a variable or return it as tags; execute text containing BLL coding as tags; execute a Math.js expression into a number variable. |
| Formatting | Format date/time, duration or number; format JSON as CSV or Excel. |
| Information | Get variable properties or get all variables in a selected format. |

Example: **Set text variable** with `Today is {[ date("dddd") ]}` evaluates
the embedded expression before storing the text. In contrast, enter
`math.round(3.14159, 2)` without delimiters in an **Execute BLL-expression**
card. See [Formatting](Formatting) for format examples.
