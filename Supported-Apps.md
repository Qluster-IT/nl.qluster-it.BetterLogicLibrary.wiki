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

Coding and expressions in its own cards: [examples and setup](App-Better-Logic-Library).

## Chronograph

BLL coding in Chronograph card names, supported duration fields and configured
split names: [examples and supported fields](App-Chronograph).

## Device Capabilities and Advanced Virtual Devices

Supported text, status, expression and reflection fields: [examples and setup](App-Device-Capabilities).

## FTP Client

BLL coding in supported text arguments: [examples and setup](App-FTP-Client).

## Google Services

BLL coding in supported text arguments, including speech: [examples and setup](App-Google-Services).

## Timey

BLL expressions that produce valid time values: [examples and setup](App-Timey).

## Telegram Notifications

BLL coding in message-related actions: [examples and setup](App-Telegram).

## Simple (Sys) Log

BLL coding in logging and Timeline message fields, grouped actions' App/group
fields, and the Syslog client action's Message and App/group fields. Export
filenames also support BLL expressions:
[supported fields and examples](App-Simple-Sys-Log).

## Other integrations: variables and files

[JSON Handler](App-JSON-Handler) can extract JSON values into BLL variables
and iterate over lists for reports. This token-based connection does not
imply native BLL coding in JSON Handler's fields.

- [Simple HTTP Connector for Flows](App-Simple-HTTP-Connector) documents
  Better Logic variable integration in older source.

Permission searches of public app source can suggest further candidates, but
do not establish which released versions or fields support coding.
