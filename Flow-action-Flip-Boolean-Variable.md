# Flip boolean variable

[Home](Home) · [Flows](Flows) · [Actions](Flow-Actions)

## Purpose

Changes a selected yes/no value from true to false or false to true.

## Arguments

| Argument | What to enter |
| --- | --- |
| `variable` (Yes/No Variable) | Choose the BLL variable of the displayed type. Supported selectors may create a variable when the Flow is saved. |

## Outputs

This card does not provide output tokens.

## How it works

The current value is read and replaced by its opposite.

## Example

Prerequisite: Create or select the named BLL variable first. Select GuestMode and place the action after a button press. Each press alternates the value.

## Limitations and tips

If multiple Flows flip it at once, the final state depends on execution order.

## Related guides

- [Variables](Variables) · [Getting started](Getting-Started) · [Examples](BLL-Examples)
