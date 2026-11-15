# Less than / Not less than

[Home](Home) · [Flows](Flows) · [Conditions](Flow-Conditions)

## Purpose

Checks whether a number variable is strictly less than the supplied number.

## Arguments

| Argument | What to enter |
| --- | --- |
| `variable` (Number Variable) | Choose the BLL variable of the displayed type. Supported selectors may create a variable when the Flow is saved. |
| `value` (Number) | Comparison threshold; the condition passes only when the variable is strictly less. |

## Outputs

This card does not provide output tokens.

## How it works

The boundary is exclusive.

## Example

Prerequisite: Create or select the named BLL variable first. Select Temperature and enter 10. The positive variant passes at 9.9 but not 10.

## Limitations and tips

Use a Math.js expression for an inclusive boundary, such as $Temperature$ <= 10.

## Related guides

- [Variables](Variables) · [Getting started](Getting-Started) · [Examples](BLL-Examples)
