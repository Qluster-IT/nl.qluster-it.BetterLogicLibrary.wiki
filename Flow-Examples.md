<a id="multi-app-workflow-recipes"></a>
# Multi-app workflows

[Examples](BLL-Examples) · [Flow cards](Flow-Cards) · [Supported apps](Supported-Apps)

These community examples combine BLL variables with other apps. A companion
app's ability to send a tag to BLL does **not** mean all its text fields
support `{[ ... ]}` coding.

## Extract MQTT sensor readings into BLL variables

In [this MQTT walkthrough](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/47),
a JSON Handler card extracts several fields and BLL saves the numeric
result tags:

![JSON Handler extracting CO2, IAQ and GASres into three BLL number variables](https://us1.discourse-cdn.com/flex025/uploads/athom/original/3X/4/a/4a22abebe5259c67fb1d90f9ec1f9a20c9e8ec0b.png)

*Community Flow screenshot: selected JSON properties are saved into separate
BLL number variables.*

1. Trigger the Flow when your MQTT app receives the relevant message.
2. Pass the received JSON text to JSON Handler's reading action.
3. Configure numeric paths such as `$.CO2`, `$.IAQ` and `$.GASres`.
4. Set the corresponding BLL number variables from the resulting number tags.

The original screenshot starts with a sample tag rather than a live MQTT
trigger. For example, an adapted payload is:

```json
{"CO2":913,"IAQ":84.54,"GASres":1937}
```

The [follow-up correction](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/50)
is important: use a card that **reads/selects** JSON properties, not one
that sets properties inside a JSON document. The latter constructs JSON;
it does not extract sensor values.

Verify actual payload names and types, handle missing/invalid readings, and
test against a sample message first. Connect a receipt-timestamp action if
you also want [freshness checks](BLL-Time-Recipes#check-whether-a-sensor-value-is-stale).

## Log the running state of many Chronograph timers

[This timer-status example](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/237)
combines JSON Handler's loop, Chronograph's running-state condition,
a BLL text accumulator and Simple (Sys) LOG:

[![Looping over timer names and collecting running states in a BLL text variable](https://us1.discourse-cdn.com/flex025/uploads/athom/optimized/3X/2/5/252bce8f3b448f5c34cffed48056f40fd50e0e31_2_690x239.png)](https://us1.discourse-cdn.com/flex025/uploads/athom/original/3X/2/5/252bce8f3b448f5c34cffed48056f40fd50e0e31.png)

*Community Flow screenshot: timer names are iterated, tested, and appended
to one BLL text report.*

The steps are:

1. Clear a BLL text variable used for this report.
2. Start a **wait-until-complete** loop over a JSON array of timer names.
3. Within the loop, check whether the timer named by the current item is running.
4. Append its name and `true` or `false` to the report, followed by a line break.
5. After the loop completes, send the accumulated report to the log.

The original uses Shift+Enter to insert line breaks after the state text.
An adapted input list could be:

```json
["HallTimer","KitchenTimer","GardenTimer"]
```

Adding another name to the list does not require duplicating the check
cards. Use sequential iteration when updating a shared accumulator, and
prevent overlapping report runs from clearing or overwriting each other's
text. Decide how to report a missing timer rather than silently treating
an error as a valid stopped state.

## Keep a formatted decimal intact in an HTTP request

A [heating-controller question](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/112)
requires values such as `24.50`, including the trailing zero.
The [confirmed advice](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/113)
is to keep the formatted result as **text**, either in a text variable
or a temporary formatted tag.

1. Read the numeric input.
2. Format it with two decimals and the separators expected by the recipient.
3. Pass the **text** result to the HTTP card without converting it back
   to a number.

See [fixed decimals and spreadsheet separators](BLL-Number#fixed-decimals-for-http-and-spreadsheets)
for expressions and the No Grouping option. The transport app only needs
to accept the resulting text; it need not decode BLL coding.

Use a harmless test endpoint first and keep credentials out of shared
examples. For a JSON request, `"24.50"` and `24.50` have different types:
match the recipient's schema rather than forcing everything to text.
