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

The [sensor-age example](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/64)
retrieves a variable's properties and subtracts its numeric timestamp from
`now`, then converts the millisecond difference to minutes. The current source
returns milliseconds since the Unix epoch for the token labeled **Last Changed
(UTC tick)**; despite its label, it is not a .NET tick value.
See the [complete freshness recipe](BLL-Time-Recipes#check-whether-a-sensor-value-is-stale)
for the Flow screenshot, numeric expression and threshold checks.

## Community example: store a list in a text variable

The [array walkthrough](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/35)
initializes a text variable to `[]`, appends readings through a custom
function, and totals the result. See
[lists and rolling history](BLL-Lists-JSON) for bounded rainfall history,
selection and sum examples.

## More app-native recipes

- [Random messages and text searches](BLL-Text-Recipes).
- [Timestamping an event and measuring two-event intervals](BLL-Time-Recipes).
- [Math.js and Lodash calculations](BLL-Math-Lodash).
- [Variable exports and JSON-to-table formatting](App-Settings#exports-and-formatting-json).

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
