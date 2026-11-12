# Flow conditions

[Home](Home) · [Flow cards](Flow-Cards) · [Triggers](Flow-Triggers) · [Actions](Flow-Actions)

Use a condition in the **And** part of a Flow to decide whether it continues.
Homey offers the positive and negative variants shown on the card.

| Type | Conditions |
| --- | --- |
| Text | Contains, starts with, or is exactly the supplied text. |
| Number | Is exactly, greater than, or less than the supplied number. |
| Yes/no | Variable is true or false. |
| Expressions | Math.js expression or BLL expression is true or false. |

Text comparisons are case-insensitive. For example, a text variable
`HouseStatus` containing `Away` matches **Text is exact** with `away`. With a
number variable `DoorCount`, **Greater than 10** does not match exactly 10.

## Expression conditions

Use a **Math.js expression** condition to compare a BLL number variable:

```text
$DoorCount$ > 10
```

In a **BLL expression** condition, enter JavaScript without `{[ ]}`, for
example `math.round(3.14159, 2) === 3.14`. The two card types use different
expression syntaxes. See [BLL coding](BLL-Coding#mathjs-flow-cards) and the
[examples](BLL-Examples). Test expressions and make sure conditions return
true or false.
