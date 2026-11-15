# Execute BLL-expression (as Tag)

[Home](Home) · [Flows](Flows) · [Actions](Flow-Actions)

## Purpose

Evaluates a BLL expression and exposes text, number, yes/no, and JSON tags.

## Arguments

| Argument | What to enter |
| --- | --- |
| `expression` (BLL Expression) | Expression in the syntax required by this card; see its example. |

## Outputs

| Token | Type | Meaning |
| --- | --- | --- |
| `text` | string | Expression value (Text) |
| `number` | number | Expression value (Number) |
| `boolean` | boolean | Expression value (Yes/No) |
| `json` | string | JSON value |

## How it works

Enter the expression without {[ ]}. Connect the token that matches the result type.

## Example

Prerequisite: Install Better Logic Library and create the Flow described below. Enter math.round(3.14159, 2) and connect Expression value (Number) to a number argument; it produces 3.14.

## Limitations and tips

The tag is available later in the same Flow run, not as a persistent variable.

## Related guides

- [Variables](Variables) · [Getting started](Getting-Started) · [Examples](BLL-Examples)
