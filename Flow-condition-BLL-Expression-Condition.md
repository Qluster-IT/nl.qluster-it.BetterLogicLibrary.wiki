# BLL expression is true / is false

[Home](Home) · [Flows](Flows) · [Conditions](Flow-Conditions)

## Purpose

Evaluates a BLL expression as a yes/no Flow condition.

## Arguments

| Argument | What to enter |
| --- | --- |
| `expression` (BLL expression) | Expression in the syntax required by this card; see its example. |

## Outputs

This card does not provide output tokens.

## How it works

Enter an expression without {[ ]}. The result passes only when it evaluates to boolean true.

## Example

Prerequisite: Install Better Logic Library and create the Flow described below. Enter math.round(3.14159, 2) === 3.14 to test a calculation.

## Limitations and tips

Do not add {[ ]} to expression-only cards. Test errors in the Coding settings page.

## Related guides

- [Variables](Variables) · [Getting started](Getting-Started) · [Examples](BLL-Examples)
