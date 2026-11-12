# Timey

[Supported apps](Supported-Apps) · [Examples](BLL-Examples)

[Timey](https://homey.app/a/no.kjeet90.timey/) supports BLL expressions that
produce a valid time. Install BLL and use `{[ ... ]}` in a supported Timey
time field. For example:

```text
{[ 7 + 0.5 ]}
```

The result is `7.5`, which Timey interprets as 07:30. An expression returning
a string such as `{[ "06:45" ]}` produces `06:45`.

Timey accepts `H:mm`, decimal hours, and whole hours within its documented
range; it also documents wildcard formats. The evaluated result must conform
to Timey's rules: a Unix timestamp or an arbitrary BLL date string is not
automatically a valid Timey time. See
[Timey's expression and time-format documentation](https://github.com/kjeet90/homey-timey#expressions).
