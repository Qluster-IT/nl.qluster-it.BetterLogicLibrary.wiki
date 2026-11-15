# When a text variable has been a certain value for a period

[Home](Home) · [Flows](Flows) · [Triggers](Flow-Triggers)

## Purpose

Starts after a text comparison remains true for the configured duration.

## Arguments

| Argument | What to enter |
| --- | --- |
| `variable` (Text Variable) | Choose the BLL variable of the displayed type. Supported selectors may create a variable when the Flow is saved. |
| `condition` (Condition) | Comparison applied to the variable. Choices: **Equal to**, **Not Equal to**, **Contains**. |
| `value` (Text) | Target text for the selected comparison. |
| `time` (Duration) | How long the comparison must stay true. |
| `unit` (Unit) | Time unit for the duration. Choices: **seconds**, **minutes**, **hours**, **days**. |
| `execute` (once or repeatedly) | Choose once or repeatedly. Choices: **once**, **repeatedly**. |

## Outputs

This card does not provide output tokens.

## How it works

Choose equal, not equal, or contains, then set the duration, unit, and once/repeatedly mode.

## Example

Prerequisite: Create or select the named BLL variable first. Create HouseStatus. Choose equal to Away, 10 minutes, once. It triggers after the variable stays Away continuously for ten minutes.

## Limitations and tips

Comparison is case-sensitive in the current implementation. A write may restart the timer.

## Related guides

- [Variables](Variables) · [Getting started](Getting-Started) · [Examples](BLL-Examples)
