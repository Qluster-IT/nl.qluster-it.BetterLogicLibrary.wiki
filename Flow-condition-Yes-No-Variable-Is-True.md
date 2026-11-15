# Variable is true / Variable is false

[Home](Home) · [Flows](Flows) · [Conditions](Flow-Conditions)

## Purpose

Checks the selected yes/no variable; Homey offers its opposite as the inverted variant.

## Arguments

| Argument | What to enter |
| --- | --- |
| `variable` (Yes/No Variable) | Choose the BLL variable of the displayed type. Supported selectors may create a variable when the Flow is saved. |

## Outputs

This card does not provide output tokens.

## How it works

The positive variant passes only when the stored value is true.

## Example

Prerequisite: Create or select the named BLL variable first. Select boolean variable GuestMode and place this condition before an action that should run only while guest mode is on.

## Limitations and tips

Use a boolean variable, not text containing true or false.

## Related guides

- [Variables](Variables) · [Getting started](Getting-Started) · [Examples](BLL-Examples)
