# Devices

[Home](Home) · [Flows](Flows) · [Variables](Variables)

Better Logic Library has three active device types. Each one controls an existing BLL variable; it does not create an independent value. Add the variable first, then pair the matching device.

| Device | Variable type | Use |
| --- | --- | --- |
| [BitFlip](Devices-BitFlip) · [Flowcards](Devices-BitFlip-Flowcards) | Yes/no | Switch-like device tile linked to a boolean variable. |
| [NumSlide](Devices-NumSlide) · [Flowcards](Devices-NumSlide-Flowcards) | Number | Slider linked to a number variable, with configurable range and step. |
| [Trigger](Devices-Trigger) · [Flowcards](Devices-Trigger-Flowcards) | Trigger | Button tile linked to a trigger variable. |

Homey adds standard Flow cards from each device capability. BLL does not declare custom per-device cards in its manifest; the device pages explain the available capability families and their practical limits.

## Before you add a device

Create a matching variable in [Variables settings](Variables). A variable removed or changed to another type can break its paired device. See each device page for setup and behavior.

## Live example

The English Homey setup below uses the [live BLL Flow example](Flow-Examples#live-bll-variables-devices-and-flow).
Its three devices are in the `Wiki` sub-zone beneath `Better Logic Library`:
BitFlip is linked to the Boolean variable `Wiki Example Enabled`, NumSlide
to the Number variable `Wiki Example Count`, and Trigger to the Trigger
variable `Wiki Example Event`. NumSlide is configured with a minimum of `0`,
a maximum of `10`, and a step of `1`.

![Three BLL example device tiles in the Wiki sub-zone: Wiki Example Count, Wiki Example Enabled shown on, and Wiki Example Event](images/BLL-Wiki-Devices.png)

*Live example devices: BitFlip is on; NumSlide and Trigger are paired with
their corresponding BLL variables. The text variable in the full example is
managed through BLL settings and Flow cards rather than a device.*
