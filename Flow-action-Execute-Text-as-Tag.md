# Execute Text (as Tag)

[Home](Home) · [Flows](Flows) · [Actions](Flow-Actions)

## Purpose

Decodes a text field with embedded BLL coding and exposes the result as tags.

## Arguments

| Argument | What to enter |
| --- | --- |
| `text` (Text) | Text input; embedded BLL coding is supported only when noted. |

## Outputs

| Token | Type | Meaning |
| --- | --- | --- |
| `text` | string | Expression value (Text) |
| `number` | number | Expression value (Number) |
| `boolean` | boolean | Expression value (Yes/No) |
| `json` | string | JSON value |

## How it works

Put {[ ... ]} around each embedded expression. Use the text output for ordinary messages.

## Example

Prerequisite: Install Better Logic Library and create the Flow described below. Enter Hello, today is {[ date("dddd") ]}. and connect Expression value (Text) to a notification.

## Limitations and tips

BLL coding only runs in supported fields; it is not evaluated automatically in every Homey text field.

## Related guides

- [Variables](Variables) · [Getting started](Getting-Started) · [Examples](BLL-Examples)
