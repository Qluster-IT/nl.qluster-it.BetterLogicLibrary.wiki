# Text starts with / Text does not start with

[Home](Home) · [Flows](Flows) · [Conditions](Flow-Conditions)

## Purpose

Checks the start of a text variable against the supplied text; Homey also offers the inverted variant.

## Arguments

| Argument | What to enter |
| --- | --- |
| `variable` (Text Variable) | Choose the BLL variable of the displayed type. Supported selectors may create a variable when the Flow is saved. |
| `value` (Text) | The prefix to compare with the beginning of the selected variable. |

## Outputs

This card does not provide output tokens.

## How it works

Comparison ignores letter case. This argument is not decoded as BLL coding.

## Example

Prerequisite: Create or select the named BLL variable first. Set HouseStatus to Away for dinner. Choose Text starts with and enter away; the positive variant passes.

## Limitations and tips

Leading whitespace in the variable counts as a character.

## Related guides

- [Variables](Variables) · [Getting started](Getting-Started) · [Examples](BLL-Examples)
