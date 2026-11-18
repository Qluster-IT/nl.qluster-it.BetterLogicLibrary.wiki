# Device Capabilities and Advanced Virtual Devices

[Supported apps](Supported-Apps) · [Examples](BLL-Examples)

[Device Capabilities](https://homey.app/a/nl.qluster-it.DeviceCapabilities/)
supports BLL coding in the **Set Text** and **Set List from text** arguments,
and offers **Set Expression with Better Logic Library** and AVD Reflection. An Advanced
Virtual Device (AVD) is provided by Device Capabilities; it is not a
separate BLL app.

See the [Device Capabilities BLL guide](https://github.com/Qluster-IT/nl.qluster-it.DeviceCapabilities/wiki/BLL-Coding)
for supported fields, expression formats and a first test.

## Choose the right input

| Where you enter code | Syntax |
| --- | --- |
| Set Text / Set List from text argument | Text containing `{[ ... ]}`. |
| Set Expression with Better Logic Library | A bare expression, without `{[ ]}`. |
| Reflection's BLL expression | A bare expression using the reflected context. |
| Calculation BLL expression for several reflected devices | A bare expression using `$values`. |

Reflection can update a field when its selected source changes, instead of
requiring a separate Flow for every update. Configure the AVD through its
maintenance/repair screen; labels depend on the app version.

## Contents

- [Choose the right input](#choose-the-right-input)
- [Show a date](#show-a-date-on-an-avd)
- [Show shutter position](#show-a-shutters-position-as-a-percentage)
- [Show lock status](#display-a-lock-state-as-readable-text)
- [Show a countdown or stopwatch](#show-a-chronograph-countdown-or-stopwatch)
- [Show seconds and formatted text](#show-stopwatch-seconds-and-formatted-text-side-by-side)
- [Show days, hours and minutes](#show-days-hours-and-minutes)
- [Reflect values and running state](#reflect-a-variable-or-a-chronographs-running-state)
- [Link a slider to BLL](#make-a-slider-for-a-bll-variable)
- [Simulate power readings](#simulate-power-values-while-testing-flows)
- [Combine pickers for Timey](#combine-hour-and-minute-pickers-for-timey)
- [More reflection expressions](#adaptations-round-a-value-or-show-a-variables-last-set-time)

The examples below link to their original community posts. Light-mode
illustrations trace the connections; the remaining community screenshots
show the source versions and languages.
Code explicitly marked **adaptation** is a wiki example, not a quotation from
the post.

## Show a date on an AVD

[![Create an AVD Text field; Set Text: Today: {[ date("dddd") ]}; Run the saved Flow; The text changes when the Flow runs](images/avd-date.svg)](images/avd-date.svg)

*Connection illustration: show a weekday on a device. Follow the steps below for the exact fields and checks.*

1. Install BLL and Device Capabilities, create an AVD and save a Text field.
2. In a Flow, add the AVD's **Set Text** action and select that field.
3. Enter `Today: {[ date("dddd") ]}` in Text and run the Flow.
4. The field should display the resulting weekday. Its language depends on
   the locale used for formatting.

Another supported text field can display `Last update: {[ date("HH:mm") ]}`.
The output is updated when the Flow runs, not continuously by itself.

## Show a shutter's position as a percentage

In [this Shelly example](https://community.homey.app/t/anzeigen-shelly-2-5/82708/9),
the reflected position ranges from 0 (closed) to 1 (open). The AVD presents
it as a percentage:

1. Add a status indicator field.
2. Set **Reflect** to **Devices**, select the Shelly and its **Position**
   number property.
3. Enter `$value * 100` in **BLL expression**.
4. Choose zero decimals and set the percentage unit.
5. Select this field as the device's status indicator.

For example, `0.35` becomes `35`. In a **BLL expression (Unit)** field,
use the JavaScript string expression `"%"`, including the quotes. A literal
percent sign alone is not a valid JavaScript expression. The post mentions
the percent unit, but the screenshot leaves that field unfilled.

[![Shelly position reflection with the expression $value * 100](https://us1.discourse-cdn.com/flex025/uploads/athom/optimized/3X/5/1/512d5de9f47eba80e4365d5d246fcefe1eec9c34_2_231x500.jpeg)](https://us1.discourse-cdn.com/flex025/uploads/athom/original/3X/5/1/512d5de9f47eba80e4365d5d246fcefe1eec9c34.jpeg)

*Community screenshot: a reflected Shelly position is multiplied by 100 for
display as a percentage.*

The post also explains adding push buttons and Flows to control the shutter.
Displaying the position and controlling the shutter are separate steps.

## Display a lock state as readable text

[![Reflect the actual source yes/no value; true maps to Locked in this example; false maps to Unlocked; Verify what true means on your device](images/avd-lock-state.svg)](images/avd-lock-state.svg)

*Connection illustration: turn a state into readable text. Follow the steps below for the exact fields and checks.*

[This dashboard example](https://community.homey.app/t/homey-dashboards-megathread/116963/1271)
uses a reflected boolean to select between locked and unlocked status text.
The demonstration uses a contact sensor to simulate the state.

An ASCII adaptation of the post's expression is:

```javascript
$value === true ? "Locked" : "Unlocked"
```

The original uses icons as well as text. Reflect the appropriate source
capability and place the expression in the status field's **BLL expression**.
Check the meaning of `true` for your actual device; a contact alarm does not
necessarily mean that a physical lock is secured.


[![Reflection configuration for the lock status example](https://us1.discourse-cdn.com/flex025/uploads/athom/optimized/3X/b/2/b2b6f4fdbb28930544db0228875c87685c6ec906_2_306x500.jpeg)](https://us1.discourse-cdn.com/flex025/uploads/athom/original/3X/b/2/b2b6f4fdbb28930544db0228875c87685c6ec906.jpeg)

*Community screenshot: reflection and expression settings for the lock-status
example.*

The post reports increased resource use with many such reflected statuses
and shows a Flow-based alternative. Treat this as a reported experience, not a
fixed limit on how many expressions you can use.

## Show a Chronograph countdown or stopwatch

[This Chronograph example](https://community.homey.app/t/app-pro-chronograph-adds-precise-timer-stopwatch-and-transition-functionality-to-homey/18214/872)
shows an AVD text field reflecting **Chronograph → Remaining duration**.
Install Chronograph and BLL, select your chronograph, and use:

```javascript
time("M:ss")
```

This displays total minutes and the remaining seconds component. For an
hours/minutes/seconds display, use `time("H:mm:ss")`.

[![AVD text field reflecting Chronograph remaining duration with time('M:ss')](https://us1.discourse-cdn.com/flex025/uploads/athom/optimized/3X/f/5/f5bfacf1e79470ff450a9c94bda2182d16d6f6c1_2_230x500.jpeg)](https://us1.discourse-cdn.com/flex025/uploads/athom/original/3X/f/5/f5bfacf1e79470ff450a9c94bda2182d16d6f6c1.jpeg)

*Community screenshot: the reflected remaining duration is formatted as
minutes and seconds.*

Here Device Capabilities supplies the reflected duration to BLL, so the
expression can omit the duration argument. In an ordinary BLL expression
card there is no reflected duration: supply it explicitly, for example
`time("H:mm:ss", 3723000)`, which produces `1:02:03`.
To show elapsed time, select the corresponding Chronograph property.
See [time](BLL-Time) for total-versus-component format codes and zero-value
caveats.

## Show stopwatch seconds and formatted text side by side

[![Reflect the same Chronograph stopwatch; Number field: elapsed seconds; Text field: time("H:mm:ss"); BLL formats text; reflection supplies time](images/avd-stopwatch-fields.svg)](images/avd-stopwatch-fields.svg)

*Connection illustration: one duration, two displays. Follow the steps below for the exact fields and checks.*

The [stopwatch reflection walkthrough](https://community.homey.app/t/app-pro-advanced-virtual-device-device-capabilities-app-with-unique-text-status-indicator/68198/259)
demonstrates two AVD fields reflecting the same Chronograph stopwatch:

- A **number field** reflects its elapsed duration without a BLL expression.
  Device Capabilities converts the duration to seconds. The example uses zero
  decimals and the unit `seconds`.
- A **text field** uses a BLL expression to format the elapsed duration as
  readable time, rather than a plain number of seconds.

![Stopwatch example: numeric elapsed-time field configuration](https://us1.discourse-cdn.com/flex025/uploads/athom/original/3X/e/b/eb70f18248fd1aac9706166a7c27b51eda06569b.png)

*Community screenshot: Device Capabilities reflects the stopwatch duration
as seconds in a number field.*

![Stopwatch example: text field using BLL to format the same stopwatch](https://us1.discourse-cdn.com/flex025/uploads/athom/original/3X/7/0/705c9a6b3940196acb8e2237a26ab1a83e1fdbce.png)

*Community screenshot: the companion text field uses BLL to format the same
duration.*


The post demonstrates updates after pausing or resuming without an extra
Flow. Numeric duration display is a Device Capabilities feature; BLL adds
the formatting for the text field.

## Show days, hours and minutes

[![Reflect duration in milliseconds; Use time("DD:hh:mm", $value); 90061000 becomes 01:01:01; Total days, then hour and minute parts](images/avd-duration-days.svg)](images/avd-duration-days.svg)

*Connection illustration: read a long elapsed duration. Follow the steps below for the exact fields and checks.*

[This AVD forum answer](https://community.homey.app/t/app-pro-advanced-virtual-device-device-capabilities-app-with-unique-text-status-indicator/68198/397)
gives this expression for a reflected duration:

```javascript
time("DD:hh:mm", $value)
```

For `90061000` milliseconds, the result is `01:01:01`: one day, one hour
and one minute. Uppercase `DD` is total days; lowercase `hh` and `mm`
are the hour and minute components. This is useful for longer running
activities where a total-seconds display is difficult to read.

## Reflect a variable or a chronograph's running state

The [original reflection announcement](https://community.homey.app/t/app-pro-advanced-virtual-device-device-capabilities-app-with-unique-text-status-indicator/68198/253)
shows both BLL variable reflection and a button reflecting a Chronograph's
running state.

Select **Better Logic Library** as the source, then the variable and
property. You can mirror the value directly; a BLL expression is only needed
when you want to transform or format it:

![Selecting a Better Logic Library variable for AVD reflection](https://us1.discourse-cdn.com/flex025/uploads/athom/original/3X/e/1/e15a639aa5364d077669b4852180d6851a22f534.png)

*Community screenshot: choose Better Logic Library as the reflection source,
then select a variable and property.*

For a running-state indicator, select Chronograph and its **Running**
property. The announcement shows a reflected button:

![AVD button reflecting the running state of a Chronograph](https://us1.discourse-cdn.com/flex025/uploads/athom/original/3X/9/3/931a649fd3505ddc07fd4e4978541ba0f9179348.png)

*Community screenshot: an AVD button reflects Chronograph's running state.*

This state reflection does not itself require a formatting expression.
Use BLL when transforming the value or formatting a duration; do not assume
every reflection feature requires custom code.

## Make a slider for a BLL variable

[![Create Number variable FanMinutes; Reflect its Value into an AVD slider; Slider changed: save its number in BLL; Check updates from each side](images/avd-variable-slider.svg)](images/avd-variable-slider.svg)

*Connection illustration: link a slider in both directions. Follow the steps below for the exact fields and checks.*

The [BLL users discussion](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/120)
recommends an AVD number field when a percentage slider is inconvenient
for entering a duration. You can choose a meaningful minimum, maximum, step
and title instead.

1. Create a BLL number variable, for example `FanMinutes`.
2. Create an AVD number field displayed as a slider, with a suitable range
   and step.
3. Reflect the BLL variable's **Value** into the field.
4. Add a Flow: when this AVD number field changes, set the BLL variable to
   the card's numeric value tag.

Reflection handles variable-to-AVD updates; the Flow handles slider-to-variable
updates. The name `FanMinutes` is an adaptation for this guide. Test changes
from both sides, and use a change trigger rather than repeatedly writing the
same value through a set trigger.

## Simulate power values while testing Flows

[![AVD slider reflects test_power_value; Choose a safe test range and step; Field changed: send its Value tag; Update only the test BLL variable](images/avd-test-power.svg)](images/avd-test-power.svg)

*Connection illustration: keep test readings separate. Follow the steps below for the exact fields and checks.*

[This virtual power example](https://community.homey.app/t/virtual-power-meter-and-other-devices-for-flow-testing/128839/2)
uses a BLL number variable called `test_power_value` and an AVD slider.
The field reflects that variable and provides a convenient test input.

The screenshot configures a range of `-500` to `3500` with step `5`;
choose values appropriate to your own test. It enables a real field and
Flow cards, and creates a tag.

[![AVD test-power slider reflecting a BLL number variable](https://us1.discourse-cdn.com/flex025/uploads/athom/optimized/3X/8/1/8167725da1961f362d8019a3bd5b08ed93b6eb01_2_190x375.jpeg)](https://us1.discourse-cdn.com/flex025/uploads/athom/original/3X/8/1/8167725da1961f362d8019a3bd5b08ed93b6eb01.jpeg)

*Community screenshot: an AVD slider is used to change a test-only BLL number
variable.*

The linked forum Flow also sends a notification containing the changed
slider value to check the test output.


To also write slider changes back into BLL, add the variable-setting Flow
described above. Keep these simulated values separate from real power
measurements, especially if your Flows control equipment or calculate costs.

## Combine hour and minute pickers for Timey

[![Reflect hours, then padded minutes; $values.join(":") joins 22 and 10; Use the resulting text tag in Timey; Choose it as the tile status if useful](images/timey-pickers.svg)](images/timey-pickers.svg)

*Connection illustration: build one time from two pickers. Follow the steps below for the exact fields and checks.*

In [this picker example](https://community.homey.app/t/request-custom-picker-for-advanced-virtual-devices-from-the-device-capabilities-app/79440/121),
an AVD text field combines two reflected picker values using
**Calculation BLL expression**:

```javascript
$values.join(":")
```

Select the hour and minute sources in that order. The post demonstrates
`22` and `10` producing `22:10`; the resulting AVD text tag is then used
in a Timey trigger, and the post reports the Flow triggering at 22:10.



The same text can be selected as the tile's status indicator.


Ensure minute picker values have two digits, including `00` through `09`.
Joining `7` and `5` would produce `7:5`, not the required `7:05`. See
[Timey](App-Timey) for accepted time formats.

## Adaptations: round a value or show a variable's last-set time

These are additional examples based on the reflection inputs supported by
Device Capabilities, rather than quotations from a forum post:

| Reflection setup | Bare BLL expression | Purpose |
| --- | --- | --- |
| Reflect a numeric device capability | `math.round($value, 1)` | Keep a numeric result rounded to one decimal. |
| Reflect a numeric capability into a text field | `number($value, 1, "en-US")` | Display localized text with one decimal. |
| Reflect a BLL variable into a text field | `date("HH:mm", $variable.lastChanged)` | Show its last-set time, using the configured time zone. |
| Calculate from multiple numeric device properties | `math.mean($values)` | Calculate an average. |

`$value` is the reflected value; `$values` contains selected device values
for a multi-source calculation. BLL variable reflection also supplies
`$variable`, while Chronograph reflection supplies `$chronograph`.
These names are provided by Device Capabilities: they are not automatically
available in an ordinary BLL expression card. Match the result to the target
field's type; `number(...)` and `date(...)` return text.

## More help

See the [BLL supported-app list](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/4),
[Device Capabilities topic](https://community.homey.app/t/app-pro-device-capabilities-enhance-the-capabilities-of-devices/43287)
and [AVD guide](https://community.homey.app/t/app-pro-advanced-virtual-device-device-capabilities-app-with-unique-text-status-indicator/68198).
