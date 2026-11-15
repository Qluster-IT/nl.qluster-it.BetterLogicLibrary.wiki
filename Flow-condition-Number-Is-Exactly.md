# Number is exactly / Number is not exactly

[Home](Home) · [Flows](Flows) · [Conditions](Flow-Conditions)

## Purpose

Checks whether a number variable equals the supplied number; Homey also offers the inverted variant.

## Arguments

| Argument | What to enter |
| --- | --- |
| `variable` (Number Variable) | Choose the BLL variable of the displayed type. Supported selectors may create a variable when the Flow is saved. |
| `value` (Number) | The number to compare with the variable. |

## Outputs

This card does not provide output tokens.

## How it works

This is strict equality, not a range or tolerance comparison.

## Example

Prerequisite: Create or select the named BLL variable first. Select DoorCount, choose Number is exactly, and enter 3. Use greater/less-than cards for ranges.

## Limitations and tips

For floating-point readings, do not assume nearby decimals are equal.

## Related guides

- [Variables](Variables) · [Getting started](Getting-Started) · [Examples](BLL-Examples)
