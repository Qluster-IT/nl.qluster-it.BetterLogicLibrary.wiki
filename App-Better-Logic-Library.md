# Better Logic Library with BLL coding

[Supported apps](Supported-Apps) · [Flow actions](Flow-Actions) · [Examples](BLL-Examples)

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
