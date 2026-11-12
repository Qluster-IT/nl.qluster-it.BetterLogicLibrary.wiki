# Device Capabilities and Advanced Virtual Devices

[Supported apps](Supported-Apps) · [Examples](BLL-Examples)

[Device Capabilities](https://homey.app/a/nl.qluster-it.DeviceCapabilities/)
supports BLL coding in the **Set Text** and **Set Status** text arguments,
and offers **Set field to BLL Expression** and AVD Reflection. An Advanced
Virtual Device (AVD) is provided by Device Capabilities; it is not a
separate BLL app.

## Show a date on an AVD

1. Install BLL and Device Capabilities and create an AVD.
2. In a Flow, add the AVD's supported **Set Status** action.
3. Enter `Today: {[ date("dddd") ]}` in its status text and run the Flow.
4. The device tile can display the resulting weekday. Its language depends on
   the locale used for formatting.

Another supported text field can display `Last update: {[ date("HH:mm") ]}`.
The output is updated when the Flow runs, not continuously by itself.

## Expression fields and reflection

For an expression-only field use the expression itself, for example
`math.round(3.14159, 2)`, not `{[ math.round(3.14159, 2) ]}`. Reflection is
an AVD feature; check the field's instructions and use the syntax appropriate
to that field. Test the result and its expected type in your app version.

See the [BLL supported-app list](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/4),
[Device Capabilities topic](https://community.homey.app/t/app-pro-device-capabilities-enhance-the-capabilities-of-devices/43287)
and [AVD guide](https://community.homey.app/t/app-pro-advanced-virtual-device-device-capabilities-app-with-unique-text-status-indicator/68198).
