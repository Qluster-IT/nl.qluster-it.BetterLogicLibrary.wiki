# Greater than / Not greater than

[Home](Home) · [Flows](Flows) · [Conditions](Flow-Conditions)

## Purpose

Checks whether a number variable is strictly greater than the supplied number.

## Arguments

| Argument | What to enter |
| --- | --- |
| `variable` (Number Variable) | Choose the BLL variable of the displayed type. Supported selectors may create a variable when the Flow is saved. |
| `value` (Number) | Comparison threshold; the condition passes only when the variable is strictly greater. |

## Outputs

This card does not provide output tokens.

## How it works

The boundary is exclusive: a value equal to the argument does not pass the positive variant.

## Example

Prerequisite: Create or select the named BLL variable first. Select Temperature and enter 25. The positive variant passes at 25.1 but not 25.

## Limitations and tips

Use a number variable; a missing variable causes a Flow error.

## Related guides

- [Variables](Variables) · [Getting started](Getting-Started) · [Examples](BLL-Examples)
