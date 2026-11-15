# NumSlide: Compare dim level

[Home](Home) · [Devices](Devices) · [NumSlide](Devices-NumSlide) · [NumSlide Flowcards](Devices-NumSlide-Flowcards)

## Purpose

Checks the slider’s current numeric level using Homey’s available capability conditions.

## Before you start

Pair a NumSlide with an existing number variable first.

## How it works

Homey supplies this card from the built-in `dim` capability. A slider linked to one number variable. Pairing configures its minimum, maximum, and step; changes update the variable and vice versa.

## Example

Pair NumSlide with TargetLevel. Add the available dim-level condition and test a value below and above its threshold.

## Limitations

Keep the value within the selected pairing range; the driver does not clamp external writes. If the card is unavailable or behaves differently, use the cards shown for the paired device in your Flow editor.

## Related

- [NumSlide setup](Devices-NumSlide)
- [NumSlide Flowcards](Devices-NumSlide-Flowcards)
- [Variables](Variables)
