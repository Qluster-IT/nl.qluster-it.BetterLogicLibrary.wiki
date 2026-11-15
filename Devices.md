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
