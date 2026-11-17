# BitFlip

[Home](Home) · [Devices](Devices) · [BitFlip Flowcards](Devices-BitFlip-Flowcards)

A switch-like control for one yes/no variable. Turning it on or off writes the matching value; BLL changes are reflected on the device.

## Before you add the device

Create a BLL variable of type **yes/no** in [Variables settings](Variables), then choose **Better Logic Library** → **BitFlip** from Homey’s add-device screen. Pairing lists compatible existing variables. The device controls that variable; it does not hold a second copy.

## Setup and behavior

Choose a boolean variable. Turning the tile on writes true; turning it off writes false. If the variable changes through a Flow or BLL API, the driver updates the tile.

![BitFlip paired with Wiki Example Enabled and shown on](images/BLL-Wiki-BitFlip.png)

*Live example: the BitFlip tile is linked to `Wiki Example Enabled`, whose
current value is `true`. See the
[complete setup](Flow-Examples#live-bll-variables-devices-and-flow).*

## Flowcards
Homey supplies standard cards from the built-in `onoff` capability. BLL has no custom per-device Flow card definitions in its manifest. See the [BitFlip Flowcards index](Devices-BitFlip-Flowcards); Homey can localize or adjust capability card labels.

## Practical limits

The linked variable must continue to exist and remain boolean. The tile is not a text or number editor. Removing the linked variable or changing its type can break the paired device.

## Next steps

- [Create and manage variables](Variables)
- [General Flows index](Flows)
- [Getting started](Getting-Started)
