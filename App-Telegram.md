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
