# Set boolean variable

[Home](Home) · [Flows](Flows) · [Actions](Flow-Actions)

## Purpose

Sets a selected yes/no variable to the checkbox value.

## Arguments

| Argument | What to enter |
| --- | --- |
| `variable` (Yes/No Variable) | Choose the BLL variable of the displayed type. Supported selectors may create a variable when the Flow is saved. |
| `value` (Yes/No) | The true/false value to store. |

## Outputs

This card does not provide output tokens.

## How it works

The current card uses a true/false checkbox input.

## Example

Prerequisite: Create or select the named BLL variable first. Select GuestMode, tick Yes, and run the Flow to enable it. Untick to set false.

## Limitations and tips

The card writes the variable immediately. Use **A variable is set** if a Flow
must run for writes where the value is unchanged.

## Related guides

- [Variables](Variables) · [Getting started](Getting-Started) · [Examples](BLL-Examples)
