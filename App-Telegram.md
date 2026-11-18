# Telegram Notifications

[Supported apps](Supported-Apps) · [Examples](BLL-Examples)

[Telegram Notifications](https://homey.app/a/com.spkes.telegramNotifications/)
uses BLL decoding in message-related actions. After configuring the app and
bot, enter a message such as this in a supported message field:

```text
Today is {[ date("dddd") ]}.
```

You can combine text with a calculation:

```text
The rounded result is {[ math.round(3.14159, 2) ]}.
```

The [community list](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/4)
also mentions escaping Markdown characters with BLL. Escaping depends on
Telegram's formatting mode, so test the final message in that mode. Never
include your bot token in a message, Flow example or shared screenshot.
See the [Telegram topic](https://community.homey.app/t/app-pro-telegram/66622).

## Send a timestamped status or calculation

[![Build text with a date or calculation; Use a supported Telegram message field; Choose the correct formatting mode; Send a harmless example and check the text](images/telegram-message.svg)](images/telegram-message.svg)

*Connection illustration: send the evaluated message. Follow the steps below for the exact fields and checks.*

The [BLL supported-app list](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/4)
names this Telegram app. The following are adaptations for a supported
message action, not separate forum screenshots:

```text
Report at {[ date("yyyy-MM-dd HH:mm") ]}
Average temperature: {[ number(math.mean([18, 20, 22]), 1) ]}
```

Replace the sample readings with your numeric tags. If the formatting mode
is MarkdownV2, characters such as the date's hyphens and a decimal point
need escaping. Use the plain-message mode if offered by your version, or
the appropriate escaping below.

To send a BLL variable without evaluating code, insert its tag in the
message. In the [same-name variable discussion](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/55),
the stale tag belonged to a deleted Homey Logic variable, not its BLL
replacement. Reselect the BLL tag rather than typing the variable's name.

## Escape plain text for MarkdownV2

[![Dynamic text: Sensor_A: 21.5 (OK)!; telegramPlain escapes MarkdownV2 marks; Send with MarkdownV2 mode; Check the literal text in Telegram](images/telegram-markdown.svg)](images/telegram-markdown.svg)

*Connection illustration: escape at the message boundary. Follow the steps below for the exact fields and checks.*

The [Telegram FAQ](https://community.homey.app/t/app-pro-telegram/66622/2)
recommends a BLL custom escaping function for parsing errors such as
`can't parse entities`. Its example escapes regular-expression characters;
that character set is not a complete MarkdownV2 text escaper.

This **adaptation** follows Telegram's
[MarkdownV2 plain-text rules](https://core.telegram.org/bots/api#markdownv2-style),
including underscore, tilde, hash, exclamation mark and backslash.
In BLL **Functions**, create `telegramPlain` and save:

```javascript
(function (text) {
  return String(text).replace(/[_*\[\]()~`>#+\-=|{}.!\\]/g, "\\$&");
})
```

In a supported message field, test:

```text
{[ telegramPlain("Sensor_A: 21.5 (OK)!") ]}
```

The function returns `Sensor\_A: 21\.5 \(OK\)\!`; Telegram displays
`Sensor_A: 21.5 (OK)!` as literal text. You can also format first:

```text
{[ telegramPlain("Report at " + date("yyyy-MM-dd HH:mm")) ]}
```

This helper is for ordinary text **outside** code blocks and link
destinations. Those contexts have different escaping rules. Escape once,
at the output boundary; escaping already escaped text adds extra backslashes.
To preserve intentional Markdown, escape only the dynamic plain-text
segments, not the complete markup.

## HTML alternative

[![Choose HTML message mode; Keep intentional tags as static markup; Escape dynamic ampersands and brackets; Send and check the displayed text](images/telegram-html.svg)](images/telegram-html.svg)

*Connection illustration: keep data separate from markup. Follow the steps below for the exact fields and checks.*

The FAQ also suggests selecting HTML mode. HTML still requires escaping
dynamic text containing `&`, `<` or `>`. An adaptation for a function
named `telegramHtml` is:

```javascript
(function (text) {
  return String(text).replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;");
})
```

For example:

```text
<b>Status:</b> {[ telegramHtml("Kitchen < 20 & window open") ]}
```

The static `<b>` tag supplies formatting, while the dynamic part remains
literal text. Do not use the MarkdownV2 helper in HTML mode, or this HTML
text helper for arbitrary HTML attributes.

## Vary a notification

[![Prepare a short list of greetings; Evaluate _.sample on the list; Reuse the text output for each recipient; Send without exposing bot credentials](images/random-greeting.svg)](images/random-greeting.svg)

*Connection illustration: choose a greeting once. Follow the steps below for the exact fields and checks.*

Adapt the [random greeting example](BLL-Text-Recipes#pick-a-random-greeting)
in a supported message field:

```text
{[ _.sample(["Good night", "Sleep well", "Sweet dreams"]) ]}
```

Evaluate once and reuse the result if several recipients should receive
the same selection. BLL decoding does not authorize Telegram users or
protect secrets: configure the app's bot registration controls separately.
