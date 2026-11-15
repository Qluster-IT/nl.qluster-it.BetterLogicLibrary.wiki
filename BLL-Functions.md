# Custom functions

[Method reference](BLL-Methods) · [Examples](BLL-Examples) · [App settings](App-Settings)

Save JavaScript functions in BLL settings and call them by name from BLL
expressions in supported apps. This lets several Flows reuse a calculation
or text transformation.

## Create and use a function

1. Open BLL app settings, select **Functions**, enter `double` and add it.
2. Edit the new entry.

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

Name: `toFahrenheit`

```javascript
(function (celsius) {
  return celsius * 9 / 5 + 32;
})
```

`toFahrenheit(20)` returns `68`. For a formatted message use
`Temperature: {[ number(toFahrenheit(20), 1) ]} F`.

### Join non-empty names

Name: `joinNames`

```javascript
(function (names) {
  return names.filter(name => name.trim() !== "").join(", ");
})
```

`joinNames(["Kitchen", "", "Garden"])` returns `Kitchen, Garden`.
This example expects an array of strings.

### Split text into parts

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

The following settings screenshot is from the
[BLL users topic, post 2](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/2);
the layout may differ in newer versions:

![BLL functions settings, showing a list of custom functions](https://us1.discourse-cdn.com/flex025/uploads/athom/optimized/3X/d/6/d67b8b4b30447d457bb8f20b36746de0ac0bfdff_2_277x500.png)

*Historical settings screenshot: saved custom functions are listed in BLL.*

![BLL custom function editor](https://us1.discourse-cdn.com/flex025/uploads/athom/optimized/3X/1/d/1d3f91001145391914146164046bad969cecfc6d_2_250x500.jpeg)

*Historical settings screenshot: the editor shows a function's source.*
