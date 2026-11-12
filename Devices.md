# Devices

[Home](Home) · [Variables](Variables) · [Flow cards](Flow-Cards)

BLL provides three device types for using variables from Homey's device
interface. Create the variable first in app settings, then add a device in
Homey and choose the matching BLL device type and variable.

## BitFlip

Select a boolean variable. The device provides an on/off control for the
variable, useful for a virtual switch whose state can also be used in Flows.
For example, make a `GuestMode` yes/no variable and use a Flow condition to
check it before running a routine.

## NumSlide

Select a number variable and configure the minimum, maximum and step during
pairing. The device exposes a slider. For example, choose a range appropriate
to a desired setpoint and use the number variable in a Flow.

The range configures the device control; do not assume it validates every
other way of changing the variable.

## Trigger

Select a trigger variable to create a button device. Pressing it executes the
trigger. Use a Flow with **A variable is set** for that trigger variable to
react to button presses, or execute the trigger from another Flow.

Deleting the selected variable can leave a device unable to work. A device
reference alone should not be relied on to keep an automatically created
variable alive; see [Variables](Variables).
