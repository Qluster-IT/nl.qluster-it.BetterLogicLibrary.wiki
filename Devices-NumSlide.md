# NumSlide

[Home](Home) · [Devices](Devices) · [NumSlide Flowcards](Devices-NumSlide-Flowcards)

A slider linked to one number variable. Pairing configures its minimum, maximum, and step; changes update the variable and vice versa.

## Before you add the device

Create a BLL variable of type **number** in [Variables settings](Variables), then choose **Better Logic Library** → **NumSlide** from Homey’s add-device screen. Pairing lists compatible existing variables. The device controls that variable; it does not hold a second copy.

## Setup and behavior

Enter a slider minimum, maximum, and step size, then choose a number variable. Defaults are 0, 100, and 0.5. The driver writes the dim value directly to the variable.

![NumSlide paired with the Wiki Example Count number variable](images/BLL-Wiki-NumSlide.png)

*Live example: NumSlide is paired with `Wiki Example Count`; its range is
0-10 with a step of 1. See the
[complete setup](Flow-Examples#live-bll-variables-devices-and-flow).*

## Flowcards
Homey supplies standard cards from the built-in `dim` capability. BLL has no custom per-device Flow card definitions in its manifest. See the [NumSlide Flowcards index](Devices-NumSlide-Flowcards); Homey can localize or adjust capability card labels.

## Practical limits

The driver does not clamp values written through other BLL cards or API calls. Keep external writes within the paired range and test any out-of-range value. Removing the linked variable or changing its type can break the paired device.

## Next steps

- [Create and manage variables](Variables)
- [General Flows index](Flows)
- [Getting started](Getting-Started)
