# Trigger: Button pressed

[Home](Home) · [Devices](Devices) · [Trigger](Devices-Trigger) · [Trigger Flowcards](Devices-Trigger-Flowcards)

## Purpose

Starts when Homey reports that the button capability was pressed.

## Before you start

Pair a Trigger with an existing trigger variable first.

## How it works

Homey supplies this card from the built-in `button` capability. A button tile linked to one trigger variable. Pressing it writes a timestamp, allowing a separate Flow to react.

## Example

Pair Trigger with trigger variable Doorbell. Add Button pressed followed by a notification. Press the device tile; the Flow starts and the trigger variable is set.

## Limitations

The press has no extra payload; react to the trigger variable being set. If the card is unavailable or behaves differently, use the cards shown for the paired device in your Flow editor.

## Related

- [Trigger setup](Devices-Trigger)
- [Trigger Flowcards](Devices-Trigger-Flowcards)
- [Variables](Variables)
