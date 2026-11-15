# Any variable changed (DEBUG)

[Home](Home) · [Flows](Flows) · [Triggers](Flow-Triggers)

## Purpose

A diagnostic trigger entry exposed by the current manifest for variable changes.

## Arguments

This card has no arguments.

## Outputs

This card does not provide output tokens.

## How it works

The source registers the card and the variable manager calls it after changed values, but its run listener returns false.

## Example

Prerequisite: Install Better Logic Library and create the Flow described below. If you are investigating an existing Flow, add this card temporarily and test it on your installed Homey version. Do not rely on it for an important automation.

## Limitations and tips

The card is labeled DEBUG. Prefer a selected-variable trigger or Any variable changed.

## Related guides

- [Variables](Variables) · [Getting started](Getting-Started) · [Examples](BLL-Examples)
