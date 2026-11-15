# Any variable changed

[Home](Home) · [Flows](Flows) · [Triggers](Flow-Triggers)

## Purpose

Starts on a BLL value change and provides the changed variable name, type, and typed value as trigger tokens.

## Arguments

This card has no arguments.

## Outputs

| Token | Type | Meaning |
| --- | --- | --- |
| `variableName` | string | Variable Name |
| `variableType` | string | Variable Type |
| `variableValueString` | string | Variable Value (String) |
| `variableValueNumber` | number | Variable Value (Number) |
| `variableValueBoolean` | boolean | Variable Value (Yes/No) |

## How it works

Tokens include the name and type, plus separate string, number, and yes/no value tokens. Use the token matching the variable type.

## Example

Prerequisite: Install Better Logic Library and create the Flow described below. Add this trigger and a notification. Insert Variable Name into the message. For number-only logic, check Variable Type is number before using Variable Value (Number).

## Limitations and tips

The typed value tokens have defaults for other variable types. The current source registers a false-returning listener, so test this card on your installed version.

## Related guides

- [Variables](Variables) · [Getting started](Getting-Started) · [Examples](BLL-Examples)
