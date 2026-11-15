# Text contains / Text does not contain

[Home](Home) · [Flows](Flows) · [Conditions](Flow-Conditions)

## Purpose

Checks whether a text variable contains the supplied text; Homey also offers the inverted variant.

## Arguments

| Argument | What to enter |
| --- | --- |
| `variable` (Text Variable) | Choose the BLL variable of the displayed type. Supported selectors may create a variable when the Flow is saved. |
| `value` (Text) | Text to find within the selected variable. |

## Outputs

This card does not provide output tokens.

## How it works

Comparison ignores letter case. The supplied text is decoded as BLL coding before matching.

## Example

Prerequisite: Create or select the named BLL variable first. Set HouseStatus to Away for dinner. Choose Text contains and enter away. The positive variant passes; the inverted variant does not.

## Limitations and tips

Use a text variable. Missing variables cause a Flow error.

## Related guides

- [Variables](Variables) · [Getting started](Getting-Started) · [Examples](BLL-Examples)
