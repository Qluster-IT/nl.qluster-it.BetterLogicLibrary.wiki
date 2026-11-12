# Flow triggers

[Home](Home) · [Flow cards](Flow-Cards) · [Conditions](Flow-Conditions) · [Actions](Flow-Actions)

Use a trigger in the **When** part of a Flow.

## Variable changes and sets

| Card | When it runs |
| --- | --- |
| A variable changed | The selected variable's value changes. |
| A variable is set | The selected variable is set, even when its value is unchanged. |
| A number variable changed | The selected number changes, increases or decreases by at least the specified amount. |
| One of these variables changed | One of the listed variables changes. Enter names separated by commas; tags do not work in this field. |

For example, with `Temperature` currently 20, a minimum increase of `2`
triggers when it is set to 22, but not when it is set to 21. A change from
20 to 18 is a decrease, not an increase. **A variable is set** is useful
when a repeated command matters even if the value stays the same.

**Any variable changed** provides name, type and typed value tokens; there is
also a debug card. In the 4.2.3 development source both listeners return false,
so Flows using them may not continue. Test your installed version; use a
selected-variable or comma-separated trigger as an alternative.

## Sustained values

The number, text and yes/no sustained-value cards wait until a condition has
held for the configured duration:

- Number: equal, not equal, greater/less than, or greater/less than or equal.
- Text: equal, not equal, or contains.
- Yes/no: equal or not equal.

Choose seconds, minutes, hours or days and **once** or **repeatedly**. For
example, select `Temperature`, **greater than** `25`, five minutes, and
**once** to notify after the condition has held for five minutes. Choose
**repeatedly** to trigger again at the interval while it remains true. If the
condition stops being true, the waiting period is reset.

The app describes these cards as continuing after a Homey or app restart.
Test important alerts with your actual device and Homey version.
