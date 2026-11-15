# A variable is set

[Home](Home) · [Flows](Flows) · [Triggers](Flow-Triggers)

## Purpose

Starts whenever the selected BLL variable is written, even if its value stays the same.

## Arguments

| Argument | What to enter |
| --- | --- |
| `variable` (Variable) | Choose the BLL variable of the displayed type. Supported selectors may create a variable when the Flow is saved. |

## Outputs

This card does not provide output tokens.

## How it works

The selector accepts any variable type.

## Example

Prerequisite: Create or select the named BLL variable first. Create text variable HouseStatus. Use this trigger for HouseStatus, then add a notification. Run Set text variable twice with Away; both writes start the Flow.

## Limitations and tips

Use A variable changed when the value must actually differ.

## Related guides

- [Variables](Variables) · [Getting started](Getting-Started) · [Examples](BLL-Examples)
