# Chronograph

[![Install BLL alongside Chronograph; Use a supported Duration: {[25]}; Choose minutes on the timer action; Start a 25-minute timer; check the result](images/chronograph-expression.svg)](images/chronograph-expression.svg)

*Connection illustration: give a timer a dynamic duration. Follow the steps below for the exact fields and checks.*

[Supported apps](Supported-Apps) · [BLL coding](BLL-Coding)

[Chronograph](https://github.com/Qluster-IT/nl.qluster-it.Chronograph/wiki)
supports Better Logic Library coding in specific Flow-card fields and
configured split names. Install BLL alongside Chronograph and use `{[ ... ]}`
in the supported fields.

Chronograph decodes:

- Chronograph name text fields in Flow cards.
- Duration text fields in the newer Timer start, resume and adjust cards; the
  Stopwatch adjust card; and the Transition start, resume and adjust cards.
- Names of configured Timer and Stopwatch splits.

For example, enter an expression in a supported name field:

```text
Focus {[ date("HH:mm") ]}
```

In a supported Timer duration field, `{[ 25 ]}` evaluates to `25`; select
minutes as the duration unit to make a 25-minute timer. The expression result
is passed through Chronograph's normal duration and unit handling.

Support is field-specific. Other text inputs are not automatically evaluated;
check the card and your installed Chronograph version before relying on a
field.
