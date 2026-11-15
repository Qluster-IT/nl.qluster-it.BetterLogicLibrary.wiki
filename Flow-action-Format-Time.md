# Format time

[Home](Home) · [Flows](Flows) · [Actions](Flow-Actions)

## Purpose

Formats a duration and returns it as text.

## Arguments

| Argument | What to enter |
| --- | --- |
| `format` (Format) | Listed format or supported custom pattern. |
| `timeMs` (TimeMs) | Duration in milliseconds. |
| `timeSec` (TimeSec) | Duration in seconds. |

## Outputs

| Token | Type | Meaning |
| --- | --- | --- |
| `result` | string | Formatted result |

## How it works

Choose a duration format and provide milliseconds or seconds.

## Example

Prerequisite: Install Better Logic Library and create the Flow described below. Choose H:mm:ss and enter 125000 in TimeMs. The result represents 2 minutes and 5 seconds.

## Limitations and tips

This formats a duration, not a wall-clock time. Keep seconds and milliseconds distinct.

## Related guides

- [Variables](Variables) · [Getting started](Getting-Started) · [Examples](BLL-Examples)
