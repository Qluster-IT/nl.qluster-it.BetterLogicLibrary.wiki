# Text is exact / Text is not exactly

[Home](Home) · [Flows](Flows) · [Conditions](Flow-Conditions)

## Purpose

Checks whether a text variable equals the supplied text; Homey also offers the inverted variant.

## Arguments

| Argument | What to enter |
| --- | --- |
| `variable` (Text Variable) | Choose the BLL variable of the displayed type. Supported selectors may create a variable when the Flow is saved. |
| `value` (Text) | The text to compare with the selected variable. |

## Outputs

This card does not provide output tokens.

## How it works

Comparison ignores letter case but is otherwise exact.

## Example

Prerequisite: Create or select the named BLL variable first. Set HouseStatus to Away. Choose Text is exact and enter away; Away for dinner does not match.

## Limitations and tips

Extra spaces or characters make the positive variant false.

## Related guides

- [Variables](Variables) · [Getting started](Getting-Started) · [Examples](BLL-Examples)
