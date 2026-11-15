# A variable changed

[Home](Home) · [Flows](Flows) · [Triggers](Flow-Triggers)

## Purpose

Starts when the selected BLL variable changes to a different value.

## Arguments

| Argument | What to enter |
| --- | --- |
| `variable` (Variable) | Choose the BLL variable of the displayed type. Supported selectors may create a variable when the Flow is saved. |

## Outputs

This card does not provide output tokens.

## How it works

A write that leaves the value unchanged does not count as a change.

## Example

Prerequisite: Create or select the named BLL variable first. Create number variable DoorCount. In one Flow, use a door event followed by Increment number variable for DoorCount. In a second Flow, choose this trigger and DoorCount, then add a notification. Opening the door changes the count and starts the second Flow.

## Limitations and tips

If same-value writes matter, use A variable is set.

## Related guides

- [Variables](Variables) · [Getting started](Getting-Started) · [Examples](BLL-Examples)
