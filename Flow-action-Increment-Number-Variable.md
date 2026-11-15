# Increment number variable

[Home](Home) · [Flows](Flows) · [Actions](Flow-Actions)

## Purpose

Adds the configured amount to a selected number variable.

## Arguments

| Argument | What to enter |
| --- | --- |
| `variable` (Number Variable) | Choose the BLL variable of the displayed type. Supported selectors may create a variable when the Flow is saved. |
| `value` (Number) | The amount to add to the selected number variable. |

## Outputs

This card does not provide output tokens.

## How it works

Fractional increments are supported.

## Example

Prerequisite: Create or select the named BLL variable first. Select DoorCount, enter 1, and place the action after a door-open trigger.

## Limitations and tips

No application-specific maximum is enforced; add a condition if needed.

## Related guides

- [Variables](Variables) · [Getting started](Getting-Started) · [Examples](BLL-Examples)
