# BitFlip: Is on / is off

[Home](Home) · [Devices](Devices) · [BitFlip](Devices-BitFlip) · [BitFlip Flowcards](Devices-BitFlip-Flowcards)

## Purpose

Checks the current on/off value; Homey provides the inverse.

## Before you start

Pair a BitFlip with an existing yes/no variable first.

## How it works

Homey supplies this card from the built-in `onoff` capability. A switch-like control for one yes/no variable. Turning it on or off writes the matching value; BLL changes are reflected on the device.

## Example

Pair BitFlip with GuestMode. Add this device condition before a notification; test the positive and inverted state in the Flow editor.

## Limitations

Keep the linked variable and its type unchanged. If the card is unavailable or behaves differently, use the cards shown for the paired device in your Flow editor.

## Related

- [BitFlip setup](Devices-BitFlip)
- [BitFlip Flowcards](Devices-BitFlip-Flowcards)
- [Variables](Variables)
