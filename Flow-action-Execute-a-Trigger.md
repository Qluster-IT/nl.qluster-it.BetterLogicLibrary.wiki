# Execute a trigger

[Home](Home) · [Flows](Flows) · [Actions](Flow-Actions)

## Purpose

Executes a selected trigger variable so its matching BLL trigger Flows can run.

## Arguments

| Argument | What to enter |
| --- | --- |
| `variable` (Trigger) | Choose the BLL variable of the displayed type. Supported selectors may create a variable when the Flow is saved. |

## Outputs

This card does not provide output tokens.

## How it works

The action writes a current timestamp to the trigger variable.

## Example

Prerequisite: Create or select the named BLL variable first. Create trigger Doorbell. In one Flow use A variable is set for Doorbell and a notification. In another Flow use this action on Doorbell.

## Limitations and tips

Choose a trigger-type variable. Use the Trigger device for a physical button tile.

## Related guides

- [Variables](Variables) · [Getting started](Getting-Started) · [Examples](BLL-Examples)
