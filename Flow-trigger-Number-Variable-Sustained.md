# When a number variable has been a certain value for a period

[Home](Home) · [Flows](Flows) · [Triggers](Flow-Triggers)

## Purpose

Starts after a number comparison remains true for the configured duration.

## Arguments

| Argument | What to enter |
| --- | --- |
| `variable` (Number Variable) | Choose the BLL variable of the displayed type. Supported selectors may create a variable when the Flow is saved. |
| `condition` (Condition) | Comparison applied to the variable. Choices: **Equal to**, **Not Equal to**, **Greater than**, **Greater than or Equal to**, **Less than**, **Less than or Equal to**. |
| `value` (Number) | Target number for the selected comparison. |
| `time` (Duration) | How long the comparison must stay true. |
| `unit` (Unit) | Time unit for the duration. Choices: **seconds**, **minutes**, **hours**, **days**. |
| `execute` (once or repeatedly) | Choose once or repeatedly. Choices: **once**, **repeatedly**. |

## Outputs

This card does not provide output tokens.

## How it works

Comparisons: equal, not equal, greater/greater-or-equal, or less/less-or-equal. Choose a duration, unit, and once/repeatedly mode.

## Example

Prerequisite: Create or select the named BLL variable first. Create Temperature. Choose greater than 25, 5 minutes, once. The Flow runs if it stays above 25 for five minutes; a value at or below 25 cancels the wait.

## Limitations and tips

Each write refreshes the variable timestamp and can restart a pending interval even if the value is unchanged.

## Related guides

- [Variables](Variables) · [Getting started](Getting-Started) · [Examples](BLL-Examples)
