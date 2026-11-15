# Get all variables

[Home](Home) · [Flows](Flows) · [Actions](Flow-Actions)

## Purpose

Returns the BLL variable collection in the chosen export format as a tag.

## Arguments

| Argument | What to enter |
| --- | --- |
| `returnType` (Format) | Output format; Base64 is encoding, not encryption. Choices: **JSON**, **JSON (base64)**, **CSV**, **CSV (base64)**, **Excel (base64)**. |

## Outputs

| Token | Type | Meaning |
| --- | --- | --- |
| `variables` | string | Variables |

## How it works

Formats include JSON, JSON Base64, CSV, CSV Base64, and Excel Base64.

## Example

Prerequisite: Install Better Logic Library and create the Flow described below. Choose JSON and connect Variables to a text or JSON-processing action. Use a receiver that expects the selected format.

## Limitations and tips

Names and values may be sensitive. Base64 is encoding, not encryption.

## Related guides

- [Variables](Variables) · [Getting started](Getting-Started) · [Examples](BLL-Examples)
