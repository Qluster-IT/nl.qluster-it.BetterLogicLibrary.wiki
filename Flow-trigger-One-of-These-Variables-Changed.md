# One of these variables changed

[Home](Home) · [Flows](Flows) · [Triggers](Flow-Triggers)

## Purpose

Starts when any named variable in a comma-separated list changes.

## Arguments

| Argument | What to enter |
| --- | --- |
| `variable` (Variables) | Choose the BLL variable of the displayed type. Supported selectors may create a variable when the Flow is saved. |

## Outputs

This card does not provide output tokens.

## How it works

Enter exact names separated by commas; spaces around commas are ignored. This is plain text, not autocomplete.

## Example

Prerequisite: Create or select the named BLL variable first. Create IndoorTemp and OutdoorTemp. Enter IndoorTemp, OutdoorTemp and add a notification. Changing either selected value starts the Flow; changing another variable does not.

## Limitations and tips

Keep names exact, including capitalization. Update the list after renaming or deleting variables.

## Related guides

- [Variables](Variables) · [Getting started](Getting-Started) · [Examples](BLL-Examples)
