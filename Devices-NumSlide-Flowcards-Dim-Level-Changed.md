# NumSlide: Dim level changed

[Home](Home) · [Devices](Devices) · [NumSlide](Devices-NumSlide) · [NumSlide Flowcards](Devices-NumSlide-Flowcards)

## Purpose

Starts when the slider capability changes.

## Before you start

Pair a NumSlide with an existing number variable first.

## How it works

Homey supplies this card from the built-in `dim` capability. A slider linked to one number variable. Pairing configures its minimum, maximum, and step; changes update the variable and vice versa.

## Example

Pair NumSlide with TargetLevel (range 0–100, step 1), add this trigger, and move the slider. The Flow starts when its level changes.

## Limitations

Keep the value within the selected pairing range; the driver does not clamp external writes. If the card is unavailable or behaves differently, use the cards shown for the paired device in your Flow editor.

## Related

- [NumSlide setup](Devices-NumSlide)
- [NumSlide Flowcards](Devices-NumSlide-Flowcards)
- [Variables](Variables)
