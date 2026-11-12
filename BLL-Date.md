# `date`: format dates and clock times

[Method reference](BLL-Methods) · [time](BLL-Time) · [number](BLL-Number) · [Examples](BLL-Examples)

`date` formats a calendar date or clock time. It returns **text**, using the
configured BLL locale and Homey's time zone unless the caller or expression
supplies overrides. In a supported text field:

```text
Today is {[ date("dddd") ]}.
```

In an expression-only card, enter `date("dddd")` without `{[ ]}`.

## Arguments

```javascript
date(format)
date(format, dateValue, locale, timeZone)
date(format, locale, timeZone)
```

The last form uses the current date and a recognized locale tag, for example
`date("dddd", "nl", "Europe/Amsterdam")`. The second form accepts a date
string with an offset, a `Date`, or a Unix timestamp in **milliseconds**.
Pass `null` as `dateValue` when you want the current time with explicit
locale and time zone in the four-argument form. Use an IANA time-zone name
such as `Europe/Amsterdam` or `UTC`.

For reliable results, prefer ISO 8601 strings with `Z` or an explicit offset.
Ambiguous local date strings can be interpreted differently. In the 4.2.3
source, a numeric zero date is treated as absent; do not rely on `date(..., 0)`
to format the Unix epoch. Explicit overrides and custom formats can also
interact; preview the result in your installed version.

## Format codes

The format argument accepts the built-in names and tokens below. Codes are
case-sensitive; the differently-cased aliases listed here are separate
supported codes. Locale and time zone can change the resulting text.

### Named date, time and date-time formats

These names select locale-aware `Intl` styles. Both the codes listed in
**App settings → Formats** and the aliases shown here are accepted:

| Output | Full | Long | Medium | Short |
| --- | --- | --- | --- | --- |
| Date and time | `DATETIMELONG`, `datetimelong`, `LONGDATETIME`, `longdatetime` | `DATETIME` | `datetime` | `datetimeshort`, `shortdatetime` |
| Date | `DATELONG`, `datelong`, `LONGDATE`, `longdate` | `DATE` | `date` | `dateshort`, `shortdate` |
| Time | `TIMELONG`, `timelong`, `LONGTIME`, `longtime` | `TIME` | `time` | `timeshort`, `shorttime` |

### Date and clock-time tokens

Use the longer tokens where one token starts with another, such as `MMMM`
before `MM` or `HH24` before `HH`.

| Tokens | Meaning |
| --- | --- |
| `yyyy`, `yy` | Four-digit or two-digit year |
| `MMMM`, `MMM`, `MM`, `M` | Full month name, abbreviated month name, two-digit month, numeric month |
| `dddd`, `ddd` | Full or abbreviated weekday name |
| `dd`, `d` | Two-digit or numeric day of month |
| `HH`, `H` | 24-hour clock, with leading zero or without |
| `HH24`, `H24` | 24-hour-cycle clock using the 1–24 cycle (midnight can be 24) |
| `hh`, `h` | 12-hour clock, with leading zero or without |
| `tt` | Locale-specific AM/PM marker |
| `mm`, `m` | Two-digit or numeric minute |
| `ss`, `s` | Two-digit or numeric second |
| `fff`, `ff`, `f` | Millisecond fraction with three, two or one digits |

### Additional date/time tokens

| Tokens | Meaning |
| --- | --- |
| `PERIOD`, `period` | Locale-specific day-period text, in long or short form (for example, morning or afternoon) |
| `ERA`, `era` | Locale-specific era name, in long or short form |
| `KK`, `kk` | Long or short localized time-zone name |
| `z`, `zz` | Numeric time-zone offset, with one- or two-character hour width |
| `Z`, `ZZ` | Numeric time-zone offset prefixed with `GMT`, with one- or two-character hour width |
| `ISO` | UTC ISO timestamp, for example `2026-11-12T13:08:09.123Z` |
| `ISOZ` | ISO-like date and time with the configured time-zone offset |

`PERIOD` and `period` are distinct from `tt`: the former return a localized
day-period phrase, while `tt` returns the locale's AM/PM marker. Day-period
and era text depend on locale and date. The numeric `z`, `zz`, `Z` and `ZZ`
forms are legacy offset formats; check their output in the settings preview,
especially for time zones whose offsets include minutes.

For example, these expressions return the current localized day period in
long and short styles:

```text
{[ date("PERIOD") ]}
{[ date("period") ]}
```

### Literal text and customized formats

Text inside double quotes is copied literally into the result. For example:

```text
{[ date('yyyy-MM-dd "at" HH:mm') ]}
```

Use `""` inside a format to output a literal double quote. In **App settings →
Formats**, you can change built-in formats or add a named custom format, then
use that name as the `date` format argument. Preview custom formats before
using them; changing a built-in format can affect other apps that use it.

### Community screenshots

The following code-reference images are from the
[BLL users topic, post 3](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/3).
They show examples for the locale used at the time and may differ from
your app version and settings. Some codes in the historical screenshots
have changed; use the current code table above rather than assuming the
screenshots match your installed version.

![BLL date and time format examples, part one](https://us1.discourse-cdn.com/flex025/uploads/athom/optimized/3X/1/8/1823cdc0d4539b6ce854a796e1681d433a1d0afe_2_286x499.png)

![BLL date and time format examples, part two](https://us1.discourse-cdn.com/flex025/uploads/athom/original/3X/b/f/bfe95cd79f3f77af981a23673f9fba40d293c615.png)

![BLL date and time format examples, part three](https://us1.discourse-cdn.com/flex025/uploads/athom/original/3X/8/3/83214128c1cb757c725bcd99fb2bd4ea3f145a91.png)

## Examples with a fixed date

Each row is a **bare expression** for an expression card. Wrap it in
`{[ ... ]}` to use it inside supported text. Unless otherwise stated, the
fixed input below is 12 November 2026 at 13:08:09.123 UTC.

| Expression | Example output |
| --- | --- |
| `date("yyyy-MM-dd", "2026-11-12T13:08:09.123Z", "en-GB", "UTC")` | `2026-11-12` |
| `date("dd/MM/yyyy", "2026-11-12T13:08:09.123Z", "en-GB", "UTC")` | `12/11/2026` |
| `date("dddd, d MMMM yyyy", "2026-11-12T13:08:09.123Z", "en-GB", "UTC")` | `Thursday, 12 November 2026` |
| `date("HH:mm:ss", "2026-11-12T13:08:09.123Z", "en-GB", "UTC")` | `13:08:09` |
| `date("hh:mm tt", "2026-11-12T13:08:09.123Z", "en-US", "UTC")` | `01:08 PM` |
| `date("HH:mm", "2026-11-12T13:08:09.123Z", "en-GB", "Europe/Amsterdam")` | `14:08` |
| `date("HH:mm", "2026-11-12T13:08:09.123Z", "en-GB", "America/New_York")` | `08:08` |
| `date("ISO", "2026-11-12T13:08:09.123Z", "en-GB", "UTC")` | `2026-11-12T13:08:09.123Z` |

The same instant can have a different date in another time zone. Date and
language conventions may also change across Homey/runtime versions.

## Current time and timestamps

| Supported text | What it produces |
| --- | --- |
| `The time is {[ date("HH:mm") ]}` | Current local clock time. |
| `Tomorrow at this instant: {[ date("yyyy-MM-dd HH:mm", now + 86400000) ]}` | The instant 24 hours from now. |
| `In 90 minutes: {[ date("shorttime", now + 90 * 60000) ]}` | Clock time 90 minutes from now. |
| `Timestamp: {[ now ]}` | Current Unix time in milliseconds. |
| `Seconds: {[ Math.floor(now / 1000) ]}` | Current Unix time in seconds. |

`now` is set once per expression evaluation. A period of 24 hours is not
always the next local calendar day across daylight-saving transitions.

## Named and custom formats

In **App settings → Formats**, add a custom name such as `ReportDate` and
set its definition to `yyyy-MM-dd`. Save it, then use
`{[ date("ReportDate") ]}`. The settings page previews the output. Existing
default formats can also be changed, affecting other apps using BLL date
formats. Choose unique names and test before changing shared definitions.

Literal text in a format can be enclosed in double quotes, for example:

```text
{[ date('yyyy-MM-dd "at" HH:mm') ]}
```

The quotes around `at` are part of the format; the outer single quotes are
JavaScript string delimiters.
