# Execute BLL-expression

[Home](Home) · [Flows](Flows) · [Actions](Flow-Actions)

## Purpose

Evaluates a BLL expression and stores the result in the selected variable.

## Arguments

| Argument | What to enter |
| --- | --- |
| `variable` (Variable) | Choose the BLL variable of the displayed type. Supported selectors may create a variable when the Flow is saved. |
| `expression` (BLL Expression) | Expression in the syntax required by this card; see its example. |

## Outputs

This card does not provide output tokens.

## How it works

Choose a target variable and enter an expression without {[ ]}.

## Example

Prerequisite: Create or select the named BLL variable first. Create number variable Result, select it, enter 2 + 3, run the Flow, and verify Result is 5.

## Limitations and tips

Use a result compatible with the target variable type. A variable typed into a supported selector may be created when the Flow is saved.

## Related guides

- [Variables](Variables) · [Getting started](Getting-Started) · [Examples](BLL-Examples)
