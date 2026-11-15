# Set text variable

[Home](Home) · [Flows](Flows) · [Actions](Flow-Actions)

## Purpose

Sets a selected text variable, decoding BLL coding in its text field.

## Arguments

| Argument | What to enter |
| --- | --- |
| `variable` (Text Variable) | Choose the BLL variable of the displayed type. Supported selectors may create a variable when the Flow is saved. |
| `value` (Text) | Text to store; supported BLL coding is decoded before saving. |

## Outputs

This card does not provide output tokens.

## How it works

Text may include {[ ... ]} expressions.

## Example

Prerequisite: Create or select the named BLL variable first. Select HouseStatus and enter Updated at {[ date("HH:mm") ]}. Run the Flow and check the stored text.

## Limitations and tips

Use a text variable; expression errors stop the Flow.

## Related guides

- [Variables](Variables) · [Getting started](Getting-Started) · [Examples](BLL-Examples)
