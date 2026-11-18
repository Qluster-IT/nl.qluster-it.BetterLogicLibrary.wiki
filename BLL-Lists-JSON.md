# Lists, JSON and rolling history

[Examples](BLL-Examples) · [Custom functions](BLL-Functions) · [Workflows](Flow-Examples)

BLL variables do not have a separate array type. Store a list as JSON in a
**text variable**, then evaluate or parse it when you need its contents.
The [array walkthrough](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/35)
and [rainfall discussion](https://community.homey.app/t/keep-precipitation-for-10-days-in-an-array-or-fifo-queue-with-10-places-and-add-a-new-value-every-day/83472/4)
demonstrate this approach.

The expressions below are bare BLL JavaScript. Fixed arrays make them
directly testable; select actual Homey tags when adapting them. A variable
name typed into JavaScript does not automatically retrieve a BLL variable.

## Initialize, append and read

[![Initialize RainHistory as text []; appendItem([1,0], 2) returns JSON text; Save [1,0,2] into RainHistory; Parse before later list calculations](images/list-initialize.svg)](images/list-initialize.svg)

*Connection illustration: initialize and append a reading. Follow the steps below for the exact fields and checks.*

1. Create a text variable called `RainHistory` in settings.
2. Set its text to `[]` once to initialize an empty list.
3. Use a variable-setting BLL expression to append a reading.
4. Save the returned JSON text back into `RainHistory`.

Use the [appendItem function](BLL-Functions#add-to-a-list) for appending.
For example, `appendItem([1, 0], 2)` returns `[1,0,2]` as JSON text.
The original post calls its function `pushAsString`; the behavior is the
same. The illustration above follows these append-and-store steps.


If a controlled variable contains `[1,0,2]`, inserting its tag **unquoted**
in an expression makes that content a JavaScript array literal. The forum
uses this technique. Alternatively, `JSON.parse("[1,0,2]")` explicitly
converts JSON text into an array. Do not wrap arbitrary JSON-containing
tags in quotes: embedded quotes or backslashes can break the expression.
Use JSON-capable cards for data that cannot safely be inserted as code.

## Read, total and select readings

[![JSON text stores [1,0,2,4]; Read it as an array, not localized text; _.sum produces the number 7; Check completeness before decisions](images/list-total.svg)](images/list-total.svg)

*Connection illustration: select and total numeric readings. Follow the steps below for the exact fields and checks.*

These adaptations extend the forum's rainfall use case:

| Bare expression | Result | Purpose |
| --- | --- | --- |
| `[1, 0, 2, 4][0]` | `1` | First reading; indexes start at zero. |
| `_.last([1, 0, 2, 4])` | `4` | Most recent reading when appending at the end. |
| `[1, 0, 2, 4].length` | `4` | Number of stored readings. |
| `_.sum([1, 0, 2, 4])` | `7` | Total stored rainfall. |
| `_.sum(_.takeRight([1, 0, 2, 4], 3))` | `6` | Total of the latest three readings. |
| `JSON.stringify([1, 0, 2, 4].slice(-2))` | `[2,4]` | Keep the latest two as JSON text. |
| `JSON.stringify([1, 0, 2, 4].map((value, index) => index === 2 ? 7 : value))` | `[1,0,7,4]` | Replace the third reading. |

Store numeric readings, not localized strings such as `"1,5"`. A rolling
list represents days only if your Flow adds exactly one daily reading.
Missed runs, repeated runs and cumulative sensor readings need explicit
handling; do not treat a partial history as a complete rainfall record.

## Keep only the latest ten daily readings

[![Read the current numeric history; Append one new reading; Keep only the latest chosen count; Save sequentially to avoid lost updates](images/rolling-history.svg)](images/rolling-history.svg)

*Connection illustration: keep a bounded history. Follow the steps below for the exact fields and checks.*

The rainfall thread asks for a FIFO list with ten places. The following
**adaptation** implements a bounded history instead of allowing an array
to grow indefinitely. Save it as `rollingReadings`:

```javascript
(function (items, value, limit) {
  if (!Array.isArray(items) || !items.every(Number.isFinite) ||
      !Number.isFinite(value) || !Number.isInteger(limit) || limit < 1) {
    throw new Error("Expected numeric readings and a positive integer limit");
  }
  return JSON.stringify(items.concat(value).slice(-limit));
})
```

Example:

```javascript
rollingReadings([1, 0, 2], 4, 3)
```

This returns `[0,2,4]` as text. For a ten-day history, call the function with
limit `10`, the current history and that day's reading, then store the result.
Perform the append-and-save steps sequentially: simultaneous updates can
both read an old list and overwrite each other.

For watering decisions, check history completeness and sensor freshness
before comparing a recent total with your chosen threshold. See
[stale-sensor checks](BLL-Time-Recipes#check-whether-a-sensor-value-is-stale).

## Build JSON for another card

[![Build an object with named fields; Use JSON.stringify, not concatenation; Pass the JSON text to a reading card; Keep numbers numeric and yes/no boolean](images/json-output.svg)](images/json-output.svg)

*Connection illustration: preserve the types in json. Follow the steps below for the exact fields and checks.*

Use `JSON.stringify` instead of manually concatenating JSON strings:

```javascript
JSON.stringify({ room: "Kitchen", temperature: 21.5, online: true })
```

This adaptation produces valid JSON text and preserves number/boolean
types. A later JSON reader can select `room`, `temperature` or `online`.
Use BLL's JSON result tag when the receiving card supports it; otherwise
pass text in the shape that card expects.

Do not confuse JSON data with JavaScript source. `JSON.parse` requires
valid JSON, including double-quoted property names. Invalid JSON should
raise an error rather than silently becoming an empty list.

## Split records without losing the structure

The [pipe-splitting example](BLL-Text-Recipes#split-a-pipe-separated-message-into-fields)
shows why the function's returned property names and the JSON reader's
paths must agree. For MQTT sensor objects and looping over timer names,
see the [multi-app workflows](Flow-Examples).

For table output rather than individual values, use BLL's
[JSON-to-CSV and Excel actions](App-Settings#exports-and-formatting-json).
