# Apps that use Better Logic Library

[Home](Home) · [BLL coding](BLL-Coding) · [Developer guide](Developer-Guide)

Install BLL alongside the other app. Support is **field-specific**: an app
must actively decode a field for `{[ ... ]}` to work there. A BLL permission
alone does not prove that an app supports BLL coding; it might only use
variables, a shared library or the file server. Check your installed app
version and its card descriptions.

The [community list](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/4)
is a useful starting point, not an exhaustive compatibility guarantee.

## Better Logic Library

BLL's own **Set text variable** and **Set a variable** cards support coding,
as does **Execute Text (as Tag)**. For example:

```text
Today is {[ date("dddd") ]}
```

Expression-only cards instead take `date("dddd")` without the delimiters.
See [Flow cards](Flow-Cards) and [BLL coding](BLL-Coding).

## Device Capabilities and Advanced Virtual Devices

[Device Capabilities](https://homey.app/a/nl.qluster-it.DeviceCapabilities/)
supports BLL coding in **Set Text** and **Set Status** text arguments, and
also offers **Set field to BLL Expression** and AVD Reflection. An Advanced
Virtual Device (AVD) is a device provided by Device Capabilities, not a
separate BLL app.

For example, create an AVD, then use its supported Set Status action with
`Today: {[ date("dddd") ]}` to display the weekday on its tile. A BLL
expression-only field needs the expression without `{[ ]}`. See the
[Device Capabilities topic](https://community.homey.app/t/app-pro-device-capabilities-enhance-the-capabilities-of-devices/43287)
and [AVD guide and examples](https://community.homey.app/t/app-pro-advanced-virtual-device-device-capabilities-app-with-unique-text-status-indicator/68198).

## FTP Client

[FTP Client](https://homey.app/a/nl.qluster-it.FtpClient/) documents BLL
coding in its text arguments. For example, in a supported filename field for
an image upload, use `snapshot-{[ date("yyyy-MM-dd") ]}.jpg` to include the
date. Configure the server and destination first; take care that repeated
uploads with the same filename may overwrite an existing file.
See the [FTP Client example](https://community.homey.app/t/app-pro-ftp-client-control-ftp-servers-through-a-directory-based-ui-in-the-homey-app-or-web-app/70876/106).

## Google Services

[Google Services](https://homey.app/a/nl.qluster-it.GoogleServices/) documents
BLL coding in text arguments, including text-to-speech. For example, use
`Hello, today is {[ date("dddd") ]}` in a supported **Start saying** field.
The [app's examples](https://community.homey.app/t/app-pro-google-services-app-for-translate-and-new-text-to-speech-for-any-device-with-url-input/43257/357)
show date output using the selected voice language. Check the selected voice
and locale when testing.

## Timey

[Timey](https://homey.app/a/no.kjeet90.timey/) accepts BLL coding to generate
a time. For example, `{[ 7 + 0.5 ]}` produces `7.5`, which Timey interprets
as 07:30. The result must be a valid Timey time, such as `H:mm`, decimal
hours or an hour; it is not an arbitrary timestamp string. See the
[Timey documentation](https://github.com/kjeet90/homey-timey#expressions).

## Telegram Notifications

[Telegram Notifications](https://homey.app/a/com.spkes.telegramNotifications/)
uses BLL decoding in message-related actions. For example, a supported
message text can include `Today is {[ date("dddd") ]}`. The
[community list](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/4)
also mentions using BLL to escape Markdown; escaping requirements depend on
the Telegram formatting mode, so test the final message in that mode.
See the [Telegram topic](https://community.homey.app/t/app-pro-telegram/66622).

## Other integrations: variables and files

- [Simple (Sys) LOG](https://homey.app/a/nl.nielsdeklerk.log/) is named in
  BLL's settings as a file server consumer. This does not by itself establish
  BLL coding support in its text fields.
- [Simple HTTP Connector for Flows](https://github.com/irritanterik/homey-http-request-actions)
  documents actions that extract JSONPath values into Better Logic variables.
  For example, retrieve a JSON response and store one selected value in a
  BLL variable. The public source uses an older Homey SDK, so check whether
  an appropriate version is available for your Homey. This is a variable
  integration, not evidence that the app decodes `{[ ... ]}`.

Permission searches of public app source can suggest further candidates, but
do not establish which released versions or fields support coding.
