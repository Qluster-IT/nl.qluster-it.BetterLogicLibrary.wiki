# Execute Math.js expression

[Home](Home) · [Flows](Flows) · [Actions](Flow-Actions)

## Purpose

Evaluates a Math.js expression and writes the numeric result to a selected number variable.

## Arguments

| Argument | What to enter |
| --- | --- |
| `variable` (Variable) | Choose the BLL variable of the displayed type. Supported selectors may create a variable when the Flow is saved. |
| `expression` (Math.js Expression) | Expression in the syntax required by this card; see its example. |

## Outputs

This card does not provide output tokens.

## How it works

Use Math.js syntax and $VariableName$ references.

## Example

Prerequisite: Create or select the named BLL variable first. Select DoorCount as target and enter $DoorCount$ + 1. Run the Flow; the value increases by one.

## Limitations and tips

This legacy Math.js action is different from the BLL-expression cards.

## Related guides

- [Variables](Variables) · [Getting started](Getting-Started) · [Examples](BLL-Examples)
