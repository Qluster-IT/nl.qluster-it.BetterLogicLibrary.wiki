# BLL coding and expressions

[Home](Home) · [Flow cards](Flow-Cards) · [Formatting](Formatting) · [Supported apps](Supported-Apps)

For practical recipes, see [BLL coding examples](BLL-Examples). For syntax,
format codes and more examples by method, see the [method reference](BLL-Methods).

## Text containing BLL coding

In a text argument explicitly supported by BLL or another app, wrap each
JavaScript expression in `{[ ... ]}`. The app decodes it and substitutes its
result into the text. Multiple expressions may appear in one supported text
value. The Coding page in app settings includes live examples.

If an expression stays literal, verify that BLL is installed and running,
the specific field is decoded, and the syntax is valid. Some text-decoding
errors can leave the original text unchanged.

## Expression-only cards

**Execute BLL-expression**, **Execute BLL-expression (as Tag)** and the
**BLL expression** condition take the expression itself, without `{[ ]}`.

An action can save the result to a variable or expose result tags. A condition
should produce a boolean. **Execute Text (as Tag)** instead takes ordinary
text with embedded `{[ ... ]}`. Do not confuse these two forms.

The [method reference](BLL-Methods) describes the available formatting
functions, modules, constants and custom functions.

## Custom functions

Functions saved in app settings can be shared by BLL expressions. See
[custom functions](BLL-Functions) for setup, examples and precautions.

## Math.js Flow cards

The older **Math.js expression** action and condition are separate from
JavaScript BLL expressions. They substitute BLL variable names between dollar
signs before evaluating the Math.js expression. Do not assume that this
variable syntax works in BLL JavaScript expressions. See the
[legacy Math.js examples](BLL-Examples#legacy-mathjs-cards).
