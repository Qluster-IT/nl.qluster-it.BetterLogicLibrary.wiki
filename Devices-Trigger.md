# Trigger

[Home](Home) · [Devices](Devices) · [Trigger Flowcards](Devices-Trigger-Flowcards)

A button tile linked to one trigger variable. Pressing it writes a timestamp, allowing a separate Flow to react.

## Before you add the device

Create a BLL variable of type **trigger** in [Variables settings](Variables), then choose **Better Logic Library** → **Trigger** from Homey’s add-device screen. Pairing lists compatible existing variables. The device controls that variable; it does not hold a second copy.

## Setup and behavior

Choose a trigger variable. Pressing the button writes a new timestamp, which can start Flows using A variable is set.

![Trigger device paired with the Wiki Example Event trigger variable](images/BLL-Wiki-Trigger.png)

*Live example: pressing this Trigger updates `Wiki Example Event` and starts
the [example Flow](Flow-Examples#live-bll-variables-devices-and-flow).*

## Flowcards
Homey supplies standard cards from the built-in `button` capability. BLL has no custom per-device Flow card definitions in its manifest. See the [Trigger Flowcards index](Devices-Trigger-Flowcards); Homey can localize or adjust capability card labels.

## Practical limits

The variable must remain a trigger type. A press carries no user-entered payload. Removing the linked variable or changing its type can break the paired device.

## Next steps

- [Create and manage variables](Variables)
- [General Flows index](Flows)
- [Getting started](Getting-Started)
