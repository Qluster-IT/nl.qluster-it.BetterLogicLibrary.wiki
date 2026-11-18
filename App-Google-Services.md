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

[![Choose a supported Start saying field; Insert date("dddd d MMMM yyyy"); Select the voice and check date wording; The surrounding sentence is not translated](images/voice-date-locale.svg)](images/voice-date-locale.svg)

*Connection illustration: use the selected voice language. Follow the steps below for the exact fields and checks.*

The [BLL support announcement](https://community.homey.app/t/app-pro-google-services-app-for-translate-and-new-text-to-speech-for-any-device-with-url-input/43257/357)
shows an Afrikaans voice and a Dutch voice reading a date from the same
custom pattern:

```text
Hallo daar, vandaag is het {[ date("dddd d MMMM yyyy") ]}
```



The post explains that the date's locale follows the selected voice
language in these cards. The surrounding sentence remains the text you
entered: selecting a voice is not an instruction to translate that sentence.
Choose wording appropriate to the voice, and preview the result.

## Community example: speak the full datetime

[![Insert date("LONGDATETIME") in speech; Choose the desired voice; Shared format and locale shape the text; Listen; use HH:mm for a shorter message](images/voice-full-datetime.svg)](images/voice-full-datetime.svg)

*Connection illustration: speak a full date and time. Follow the steps below for the exact fields and checks.*

The third example in the same post uses:

```text
Hallo daar, vandaag is het {[ date("LONGDATETIME") ]}
```


The post reports a Dutch announcement containing the date, clock time and
Central European time-zone name. The exact output depends on the shared
format, locale, time zone and current date. For a shorter everyday message,
use `date("HH:mm")` rather than the full datetime.

## Adaptation: announce when an appliance will finish

[![Start with now in milliseconds; Add 90 * 60000 for 90 minutes; Format with date and HH:mm; Use the text in a supported speech field](images/spoken-finish-time.svg)](images/spoken-finish-time.svg)

*Connection illustration: speak an estimated finish time. Follow the steps below for the exact fields and checks.*

The [BLL 90-minute calculation](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/84)
can be embedded directly in a supported Google Services speech field:

```text
The washing should finish at {[ date("HH:mm", now + 90 * 60000) ]}.
```

Replace `90` with a trusted numeric duration tag when adapting the Flow.
This calculates a completion-time estimate when the card runs; it neither
starts a timer nor guarantees the appliance's actual finish time.

## Adaptation: vary a spoken greeting

[![Prepare a short list of greetings; Evaluate _.sample inside speech text; Select a voice and playback device; Check the speech; repeats are possible](images/spoken-greeting.svg)](images/spoken-greeting.svg)

*Connection illustration: choose one spoken greeting. Follow the steps below for the exact fields and checks.*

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
