# Set a variable

[Home](Home) · [Flows](Flows) · [Actions](Flow-Actions)

## Purpose

Sets a text, number, or yes/no variable from a text field, including decoded BLL coding.

## Arguments

| Argument | What to enter |
| --- | --- |
| `variable` (Variable) | Choose the BLL variable of the displayed type. Supported selectors may create a variable when the Flow is saved. |
| `value` (Value) | Text input parsed according to the selected variable type; BLL coding is decoded first. |

## Outputs

This card does not provide output tokens.

## How it works

Numbers are parsed from text; booleans must be exactly true or false; text is stored as text.

## Example

Prerequisite: Create or select the named BLL variable first. Select HouseStatus and enter Away. For a boolean, select GuestMode and enter true. Run the Flow and inspect Variables settings.

## Limitations and tips

Keep number input numeric and boolean input exactly true or false.

## Related guides

- [Variables](Variables) · [Getting started](Getting-Started) · [Examples](BLL-Examples)
