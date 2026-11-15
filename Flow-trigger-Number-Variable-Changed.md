# A number variable changed

[Home](Home) · [Flows](Flows) · [Triggers](Flow-Triggers)

## Purpose

Starts when a selected number changes by at least the threshold in the chosen direction.

## Arguments

| Argument | What to enter |
| --- | --- |
| `variable` (Nummer Variable) | Choose the BLL variable of the displayed type. Supported selectors may create a variable when the Flow is saved. |
| `action` (Action) | Choose changed, increased, or decreased. Choices: **min. changed by**, **min. increased with**, **min. decreased with**. |
| `amount` (number) | Minimum absolute or directional change required. |

## Outputs

This card does not provide output tokens.

## How it works

Choose changed, increased, or decreased. The minimum amount is inclusive.

## Example

Prerequisite: Create or select the named BLL variable first. Create Temperature as a number. Choose it, select min. increased with, and enter 2. A change from 20 to 22 triggers; a change from 20 to 21 does not.

## Limitations and tips

Number variables only. Enter 0 for any amount of change.

## Related guides

- [Variables](Variables) · [Getting started](Getting-Started) · [Examples](BLL-Examples)
