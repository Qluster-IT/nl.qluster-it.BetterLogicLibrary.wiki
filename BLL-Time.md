# `time`: format durations

[Method reference](BLL-Methods) · [date](BLL-Date) · [number](BLL-Number) · [Examples](BLL-Examples)

`time` formats an **elapsed duration**, not a clock time or calendar date.
It returns text. Use `date` for a time of day.

## Arguments

```javascript
time(format, milliseconds)
time(format, null, seconds)
time(format, milliseconds, seconds)
```

When both inputs are supplied, seconds are added to milliseconds. The
supported text form is, for example, `{[ time("H:mm:ss", 90061000) ]}`;
an expression-only card takes `time("H:mm:ss", 90061000)` without `{[ ]}`.

## Format codes

With a duration of `90061023` milliseconds (1 day, 1 hour, 1 minute,
1 second and 23 milliseconds):

| Code | Meaning | Output |
| --- | --- | --- |
| `D`, `DD` | Total whole days, optionally padded | `1`, `01` |
| `H`, `HH` | Total whole hours | `25`, `25` |
| `h`, `hh` | Hour component modulo 24 | `1`, `01` |
| `M`, `MM` | Total whole minutes | `1501`, `1501` |
| `m`, `mm` | Minute component modulo 60 | `1`, `01` |
| `S`, `SS` | Total whole seconds | `90061`, `90061` |
| `s`, `ss` | Second component modulo 60 | `1`, `01` |
| `F`, `FFF` | Total milliseconds, padded to the requested minimum width | `90061023`, `90061023` |
| `f`, `ff`, `fff` | Millisecond component, padded to the requested minimum width | `23`, `23`, `023` |

Uppercase and lowercase matter: `M` is total minutes, `mm` is the remaining
minute component. Padding is a minimum width, not a maximum. More repeated
uppercase letters provide wider padding. Unlike date's `f` codes, duration
`f` codes pad the millisecond component rather than truncating it.

## Examples

These are bare expressions for an expression-only card. Wrap them in
`{[ ... ]}` inside supported text.

| Expression | Output | Why |
| --- | --- | --- |
| `time("D:hh:mm:ss.fff", 90061023)` | `1:01:01:01.023` | Day plus hour, minute, second and millisecond components. |
| `time("H:mm:ss", 90061000)` | `25:01:01` | Total hours include the day. |
| `time("hh:mm:ss", 90061000)` | `01:01:01` | Hour component excludes the day. |
| `time("M", 90061023)` | `1501` | Total whole minutes. |
| `time("S", 90061023)` | `90061` | Total whole seconds. |
| `time("H:mm:ss", null, 90)` | `0:01:30` | Input in seconds. |
| `time("H:mm:ss", 30000, 90)` | `0:02:00` | 30 seconds in milliseconds plus 90 seconds. |
| `time('D"d" hh"h" mm"m" ss"s"', 90061023)` | `1d 01h 01m 01s` | Quoted literal labels. |
| `time("D", 1000000000)` | `11` | Whole days in the app settings example. |

## From a date difference to a number tag

Enter this in **Execute BLL-expression (as Tag)**:

```javascript
time("M", new Date("2023-07-03T16:45:12+01:00") - new Date("2023-07-03T15:15:12+00:00"))
```

The number tag is `30`: the card converts the text result, so `parseInt` is
not needed. Use the text tag when you need the formatted string. This is
adapted from a [community example](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/70).

> In the 4.2.3 source the expression wrapper treats zero arguments as
> absent, and negative durations can produce unintuitive components.
> Test zero and negative inputs in your installed version. For countdowns,
> consider checking whether the difference is positive before formatting it.

For event timestamps, stale readings, time differences and the current-hour
fraction, see [time calculations](BLL-Time-Recipes). For live reflected
timer displays, see [Device Capabilities and AVD](App-Device-Capabilities).
