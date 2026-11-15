# When a yes/no variable has been a certain value for a period

[Home](Home) · [Flows](Flows) · [Triggers](Flow-Triggers)

## Purpose

Starts after a yes/no comparison remains true for the duration.

## Arguments

| Argument | What to enter |
| --- | --- |
| `variable` (Yes/No Variable) | Choose the BLL variable of the displayed type. Supported selectors may create a variable when the Flow is saved. |
| `condition` (Condition) | Comparison applied to the variable. Choices: **Equal to**, **Not Equal to**. |
| `value` (Yes/No) | Target yes/no value for the sustained comparison. |
| `time` (Duration) | How long the comparison must stay true. |
| `unit` (Unit) | Time unit for the duration. Choices: **seconds**, **minutes**, **hours**, **days**. |
| `execute` (once or repeatedly) | Choose once or repeatedly. Choices: **once**, **repeatedly**. |

## Outputs

This card does not provide output tokens.

## How it works

Choose the boolean value, duration, unit, and once/repeatedly mode.

## Example

Prerequisite: Create or select the named BLL variable first. Create GuestMode. Choose equal to Yes, 15 minutes, once. It triggers after GuestMode stays on for fifteen minutes.

## Limitations and tips

A repeated write can restart a pending timer. Repeated mode can run again at each interval.

## Related guides

- [Variables](Variables) · [Getting started](Getting-Started) · [Examples](BLL-Examples)
