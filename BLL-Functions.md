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

[![Better Logic Library Flow card example: Convert Celsius to Fahrenheit](images/function-temperature-browser.png)](images/function-temperature-browser.png)

*Actual Homey card examples, saved but disabled. They have not been run; follow this page for the full setup and connections.*

Name: `toFahrenheit`

```javascript
(function (celsius) {
  return celsius * 9 / 5 + 32;
})
```

`toFahrenheit(20)` returns `68`. For a formatted message use
`Temperature: {[ number(toFahrenheit(20), 1) ]} F`.

### Join non-empty names

[![Better Logic Library Flow card example: Join non-empty names](images/function-names-browser.png)](images/function-names-browser.png)

*Actual Homey card examples, saved but disabled. They have not been run; follow this page for the full setup and connections.*

Name: `joinNames`

```javascript
(function (names) {
  return names.filter(name => name.trim() !== "").join(", ");
})
```

`joinNames(["Kitchen", "", "Garden"])` returns `Kitchen, Garden`.
This example expects an array of strings.

### Split text into parts

[![Better Logic Library Flow card example: Split text into parts](images/function-split-browser.png)](images/function-split-browser.png)

*Actual Homey card examples, saved but disabled. They have not been run; follow this page for the full setup and connections.*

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

[![Better Logic Library Flow card example: Add to a list](images/function-append-browser.png)](images/function-append-browser.png)

*Actual Homey card examples, saved but disabled. They have not been run; follow this page for the full setup and connections.*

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
