# Better Logic Library with BLL coding

[Supported apps](Supported-Apps) · [Flow actions](Flow-Actions) · [Examples](BLL-Examples)

Other apps can also decode BLL expressions in their supported fields. For
example, see [Chronograph](App-Chronograph).

BLL supports its own coding in **Set text variable**, **Set a variable** and
**Execute Text (as Tag)**. In those supported text fields use `{[ ... ]}`:

```text
Today is {[ date("dddd") ]}.
The result is {[ math.round(3.14159, 2) ]}.
```

For an expression-only card such as **Execute BLL-expression (as Tag)**,
enter `math.round(3.14159, 2)` without the delimiters, and select the number
tag in the next card. Use **Execute Text (as Tag)** when you want ordinary
text and expressions combined, and select its text tag.

Try expressions in the Coding page of BLL's settings first. For syntax,
custom functions and more examples, see [BLL coding](BLL-Coding).

## Community example: generate a message without a variable

[![Execute Text with words and Flow tokens; Decode only the embedded expressions; Use the returned text tag directly; No shared status variable is needed](images/temporary-text.svg)](images/temporary-text.svg)

*Connection illustration: pass text without storing it. Follow the steps below for the exact fields and checks.*

In [post 250 of the users topic](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/250),
the author recommends **Execute Text (as Tag)** when you want to combine
ordinary text with Flow tokens. Enter the text directly, insert the tokens,
and connect the text result to the next card. You do not need to concatenate
the pieces with quotes or plus signs.

Use an embedded expression only for the part that needs processing:

```text
Report at {[ date("HH:mm") ]}: average {[ number(math.mean([18, 20, 22]), 1) ]}
```

This fixed-input message is an adaptation. The output is a temporary tag,
so no shared status variable is needed just to pass the message to a later
notification or logging card.

## Community example: check sensor age

[![Get the variable properties; Read Last Changed as epoch milliseconds; Subtract it from numeric now; Convert to minutes and compare a limit](images/sensor-age.svg)](images/sensor-age.svg)

*Connection illustration: check how old a reading is. Follow the steps below for the exact fields and checks.*

The [sensor-age example](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/64)
retrieves a variable's properties and subtracts its numeric timestamp from
`now`, then converts the millisecond difference to minutes. The current source
returns milliseconds since the Unix epoch for the token labeled **Last Changed
(UTC tick)**; despite its label, it is not a .NET tick value.
See the [complete freshness example](BLL-Time-Recipes#check-whether-a-sensor-value-is-stale)
for the Flow screenshot, numeric expression and threshold checks.

## Community example: store a list in a text variable

[![Create a text variable containing []; Parse the text into an array; Append one reading and limit its length; Stringify and save sequentially](images/stored-list.svg)](images/stored-list.svg)

*Connection illustration: store readings as json text. Follow the steps below for the exact fields and checks.*

The [array walkthrough](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/35)
initializes a text variable to `[]`, appends readings through a custom
function, and totals the result. See
[lists and rolling history](BLL-Lists-JSON) for bounded rainfall history,
selection and sum examples.

<a id="more-app-native-recipes"></a>
## More app-native examples

- [Random messages and text searches](BLL-Text-Recipes).
- [Timestamping events and measuring two-event intervals](BLL-Time-Recipes).
- [Math.js and Lodash calculations](BLL-Math-Lodash).
- [Variable exports and JSON-to-table formatting](App-Settings#exports-and-formatting-json).

## Related audio URL workflow

For a separate Homey speaker workflow, see Music URL Converter's
[first-sound walkthrough](https://github.com/Qluster-IT/nl.qluster-it.MusicUrlConverter/wiki/Getting-Started#play-your-first-sound),
[example using a URL from another app](https://github.com/Qluster-IT/nl.qluster-it.MusicUrlConverter/wiki/Examples#use-an-audio-url-from-another-app),
and [Play URL card](https://github.com/Qluster-IT/nl.qluster-it.MusicUrlConverter/wiki/Flow-Actions-Play-URL).
This is a related-app reference, not a claim that the converter decodes BLL
expressions. Check its [formats and limits](https://github.com/Qluster-IT/nl.qluster-it.MusicUrlConverter/wiki/Formats-and-Limits):
the speaker feature is required, audio `Content-Type` is checked exactly,
WAV is limited to 900,000 bytes, and the MP3 limit checks the advertised
`Content-Length` (15,000,000 bytes), not a hard cap on bytes downloaded.
Completion of a split-MP3 card does not mean the whole track has finished.

## Community discussions and current API notes

- The [user topic](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876)
  contains practical examples for BLL coding, settings, arrays, and time
  calculations. The [array walkthrough in post 35](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/35)
  is the source for the JSON-text list approach above.
- The [developer topic](https://community.homey.app/t/app-pro-better-logic-library-for-developers/71761)
  explains the BLL npm client, permission, and initialization. Check the
  package's current documentation before copying older integration snippets.
- A [2024 HomeyScript question](https://community.homey.app/t/homeyscript-new-api-and-better-logic-library/109804)
  shows an older `apiPut` call that fails with the current API. The examples
  in [API](API) use the current options-object methods and BLL's current routes.
