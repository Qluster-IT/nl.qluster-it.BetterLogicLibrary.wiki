# Google Services

[Supported apps](Supported-Apps) · [Examples](BLL-Examples)

[Google Services](https://homey.app/a/nl.qluster-it.GoogleServices/) documents
BLL coding in text arguments, including text-to-speech. Install BLL and
configure the Google Services voice and playback device first.

The [Google Services BLL guide](https://github.com/Qluster-IT/nl.qluster-it.GoogleServices/wiki/BLL-Coding)
lists the supported speech and translation fields. Its Translate condition
and YouTube search do not decode BLL expressions.

In a supported **Start saying** text field, try:

```text
Hello, today is {[ date("dddd") ]}.
```

Or use two expressions in one message:

```text
Today is {[ date("dddd") ]}, and the time is {[ date("HH:mm") ]}.
```

The [Google Services examples](https://community.homey.app/t/app-pro-google-services-app-for-translate-and-new-text-to-speech-for-any-device-with-url-input/43257/357)
show date output using the selected voice language. Test the voice and locale
you choose; the spoken result varies with language and time zone.

## Community example: speak the date in the voice's language

The [BLL support announcement](https://community.homey.app/t/app-pro-google-services-app-for-translate-and-new-text-to-speech-for-any-device-with-url-input/43257/357)
shows an Afrikaans voice and a Dutch voice reading a date from the same
custom pattern:

```text
Hallo daar, vandaag is het {[ date("dddd d MMMM yyyy") ]}
```

![Google Services Start Saying card with a BLL date and Afrikaans voice](https://us1.discourse-cdn.com/flex025/uploads/athom/original/3X/2/b/2bb2187b9603ef565beb52136f6b2339447d0415.png)

*Community screenshot: a BLL-formatted date is used with an Afrikaans voice.*

![Google Services Start Saying card with a BLL date and Dutch voice](https://us1.discourse-cdn.com/flex025/uploads/athom/original/3X/1/7/17e4682a52846d7f303cac3bdb41de1be093f01a.png)

*Community screenshot: the same pattern is used with a Dutch voice.*

The post explains that the date's locale follows the selected voice
language in these cards. The surrounding sentence remains the text you
entered: selecting a voice is not an instruction to translate that sentence.
Choose wording appropriate to the voice, and preview the result.

## Community example: speak the full datetime

The third example in the same post uses:

```text
Hallo daar, vandaag is het {[ date("LONGDATETIME") ]}
```

![Google Services speaking a BLL LONGDATETIME value](https://us1.discourse-cdn.com/flex025/uploads/athom/original/3X/1/5/152997838a13d319cd7c831ddc53dcba4e1ee5d3.png)

*Community screenshot: the full datetime pattern supplies the spoken date
and time.*

The post reports a Dutch announcement containing the date, clock time and
Central European time-zone name. The exact output depends on the shared
format, locale, time zone and current date. For a shorter everyday message,
use `date("HH:mm")` rather than the full datetime.

## Adaptation: announce when an appliance will finish

The [BLL 90-minute calculation](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/84)
can be embedded directly in a supported Google Services speech field:

```text
The washing should finish at {[ date("HH:mm", now + 90 * 60000) ]}.
```

Replace `90` with a trusted numeric duration tag when adapting the Flow.
This calculates a completion-time estimate when the card runs; it neither
starts a timer nor guarantees the appliance's actual finish time.

## Adaptation: vary a spoken greeting

The [community random-message example](https://community.homey.app/t/script-dat-willekeurig-een-tekst-selecteert-en-dit-schrijft-naar-variabele/82474/2)
also works inside a supported speech field:

```text
{[ _.sample(["Good morning!", "Hello there!", "Welcome home!"]) ]}
```

This is a wiki adaptation of the BLL example for Google Services, not a
separate reported Google Services Flow. Repeated selections are possible.
For inserting measurements, calculate first and format with
[number](BLL-Number); check whether the selected voice pronounces decimal
and unit text as intended.
