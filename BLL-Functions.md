# Custom functions

[Method reference](BLL-Methods) · [Examples](BLL-Examples) · [App settings](App-Settings)

Save JavaScript functions in BLL settings and call them by name from BLL
expressions in supported apps. This lets several Flows reuse a calculation
or text transformation.

## Create and use a function

1. Open BLL app settings, select **Functions**, enter `double` and add it.
2. Edit the new entry.

![Live BLL Functions create-function controls, including Function name, Add function, and Delete All](images/BLL-Wiki-Functions.png)

*Live form captured in English on HP2023 with BLL v4.3.0 Development. **Delete
All** is destructive; this example does not change any function settings.*

Save this function under the `double` entry:

```javascript
(function (value) {
  return value * 2;
})
```

3. Use `double(4)` in **Execute BLL-expression (as Tag)**. Its number tag is
   `8`. Or use `Double: {[ double(4) ]}` in supported text.

The function name is configured in the settings list. The code defines the
parameters and return value. Deleting or changing it can affect every Flow
or app that calls it; check dependencies and test changes.

## More examples

Create each function under the name shown, then save its function definition.

### Convert Celsius to Fahrenheit

[![Save function toFahrenheit in Functions; Calculation: celsius * 9 / 5 + 32; toFahrenheit(20) returns 68; Format the result for a message if needed](images/function-temperature.svg)](images/function-temperature.svg)

*Connection illustration: reuse a temperature conversion. Follow the steps below for the exact fields and checks.*

Name: `toFahrenheit`

```javascript
(function (celsius) {
  return celsius * 9 / 5 + 32;
})
```

`toFahrenheit(20)` returns `68`. For a formatted message use
`Temperature: {[ number(toFahrenheit(20), 1) ]} F`.

### Join non-empty names

[![Input: Kitchen, an empty string, Garden; joinNames filters empty names; Join the remaining strings with a comma; Result text: Kitchen, Garden](images/function-names.svg)](images/function-names.svg)

*Connection illustration: join only populated names. Follow the steps below for the exact fields and checks.*

Name: `joinNames`

```javascript
(function (names) {
  return names.filter(name => name.trim() !== "").join(", ");
})
```

`joinNames(["Kitchen", "", "Garden"])` returns `Kitchen, Garden`.
This example expects an array of strings.

### Split text into parts

[![Input text: hello there friend; split3words splits on spaces; First part: hello there; second: friend; Use JSON.stringify for a JSON text tag](images/function-split.svg)](images/function-split.svg)

*Connection illustration: split a three-word message. Follow the steps below for the exact fields and checks.*

Name: `split3words`

```javascript
(function (s) {
  const words = s.split(" ");
  return { words: words, splits: [words[0] + " " + words[1], words[2]] };
})
```

`JSON.stringify(split3words("hello there friend"))` returns JSON containing
the first two words together and the third separately. This example expects
three space-separated words; validate inputs that may differ. It is adapted
from the [community example](https://community.homey.app/t/splitsen-tekstvelden/76504/4).

### Add to a list

[![Input array: apple, pear; appendItem adds plum to that array; The function returns JSON text; Parse JSON input before calling it](images/function-append.svg)](images/function-append.svg)

*Connection illustration: append one item. Follow the steps below for the exact fields and checks.*

Name: `appendItem`

```javascript
(function (items, value) {
  items.push(value);
  return JSON.stringify(items);
})
```

`appendItem(["apple", "pear"], "plum")` returns JSON text
`["apple","pear","plum"]`. If input is JSON text, parse it first and handle
invalid JSON. The [community discussion](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/35)
also illustrates an append function.

## Safety and debugging

Only save functions you trust. Do not construct code from untrusted input or
put secrets in shared Flow examples. If a function is not found, check its
saved name and spelling, and test it first in an expression-only card.
Check the result's type before using a corresponding tag.
