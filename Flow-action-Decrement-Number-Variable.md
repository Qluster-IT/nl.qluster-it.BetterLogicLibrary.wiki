# Decrement number variable

[Home](Home) · [Flows](Flows) · [Actions](Flow-Actions)

## Purpose

Subtracts the configured amount from a selected number variable.

## Arguments

| Argument | What to enter |
| --- | --- |
| `variable` (Number Variable) | Choose the BLL variable of the displayed type. Supported selectors may create a variable when the Flow is saved. |
| `value` (Number) | The amount to subtract from the selected number variable. |

## Outputs

This card does not provide output tokens.

## How it works

The result can be negative.

## Example

Prerequisite: Create or select the named BLL variable first. Select DoorCount, enter 1, and place after a door-close event. Add a condition to prevent values below zero.

## Limitations and tips

The result is not clamped.

## Related guides

- [Variables](Variables) · [Getting started](Getting-Started) · [Examples](BLL-Examples)
