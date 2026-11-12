# Better Logic Library manual

Better Logic Library (BLL) adds variables, Flow cards, reusable expressions and
shared libraries to Homey. It was previously called Better Logic; its app ID
remains `net.i-dev.betterlogic`.

| I want to... | Start here |
| --- | --- |
| Create a variable and use it in a Flow | [Getting started](Getting-Started) |
| Manage variables, tags and backups | [Variables](Variables) |
| React to changes or sustained values | [Flow triggers](Flow-Triggers) |
| Compare values or evaluate a condition | [Flow conditions](Flow-Conditions) |
| Set variables, evaluate or format data | [Flow actions](Flow-Actions) |
| Calculate or insert dynamic text | [BLL coding and expressions](BLL-Coding) |
| Find examples for a BLL method | [Method reference](BLL-Methods) |
| Find practical community recipes | [Example collections](BLL-Examples#recipe-collections) |
| Format dates, durations and numbers | [Formatting](Formatting) |
| Set up functions, exports or the file server | [App settings](App-Settings) |
| Control variables from a device tile | [Devices](Devices) |
| Use BLL with other Homey apps | [Supported apps](Supported-Apps) |
| Use the API from HomeyScript or another client | [API](API) |
| Integrate BLL into a Homey app | [Developer guide](Developer-Guide) |

## What can I build?

- Count events with a number variable and react when it changes.
- Display a dynamically formatted date on an Advanced Virtual Device.
- Build a filename or spoken message using an expression.
- Export variable data or share a temporary download through the file server.

## For Homey app developers

The `betterlogiclibrary` npm package connects another Homey app to BLL.
Install it with `npm install betterlogiclibrary` and add the
`homey:app:net.i-dev.betterlogic` permission to your app. See the
[package on npm](https://www.npmjs.com/package/betterlogiclibrary),
its [documentation and examples](https://bitbucket.org/QlusterIT/nl.qluster-it.betterlogiclibrarynpm#readme),
and the [developer guide](Developer-Guide). The package is a client; the BLL
Homey app supplies the shared functionality.

## Before you start

Install [Better Logic Library](https://homey.app/a/net.i-dev.betterlogic/) on
your Homey Pro. Examples use English card names; names and availability can
differ by language and app version. This manual describes the development
source for app version 4.2.3; your installed version may differ.

For help, see the [users forum](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876),
the [developers forum](https://community.homey.app/t/app-pro-better-logic-library-for-developers/71761),
or the [older Better Logic topic](https://community.homey.app/t/app-pro-better-logic-library-just-some-better-logic-variable-and-library-management/5568).
