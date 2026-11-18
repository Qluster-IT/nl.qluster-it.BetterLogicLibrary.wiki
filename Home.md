# Better Logic Library manual

[![Store a named text, number or yes/no value; Change it from a Flow or linked device; Format values or build dynamic text; Pass the result to the next action](images/bll-overview.svg)](images/bll-overview.svg)

*Connection illustration: values, expressions and flows. Follow the steps below for the exact fields and checks.*

Better Logic Library (BLL) adds named variables, Flow cards, reusable expressions, formatting tools, and shared libraries to Homey. The app ID remains `net.i-dev.betterlogic`.

| I want to... | Start here |
| --- | --- |
| Install the app and make my first variable | [Getting started](Getting-Started) |
| Create, edit, export, or restore variables | [Variables](Variables) |
| Browse every current Flow card | [Flows](Flows) |
| See app trigger, condition, and action indexes | [Flow triggers](Flow-Triggers) · [Flow conditions](Flow-Conditions) · [Flow actions](Flow-Actions) |
| Pair a BitFlip, NumSlide, or Trigger device | [Devices](Devices) |
| Write a calculation or dynamic text | [BLL coding and expressions](BLL-Coding) |
| Find a reproducible example | [Example collections](BLL-Examples) |
| Format a date, duration, or number | [Formatting](Formatting) |
| Configure functions, exports, or the file server | [App settings](App-Settings) |
| Use BLL from another app or HomeyScript | [API](API) · [Developer guide](Developer-Guide) |
| Connect BLL with supported Homey apps | [Supported apps](Supported-Apps) |
| Diagnose a problem | [Troubleshooting](Troubleshooting) |

## What can I build?

- Count events with a number variable and react only when it changes.
- Keep a virtual switch, slider, or button connected to a BLL variable.
- Build a dynamically formatted date, message, or filename.
- Use Math.js, Lodash, and reusable custom functions in supported BLL fields.
- Export variables or pass JSON/CSV/Excel output to another Flow card.
- Share temporary downloads with supported apps through BLL’s file server.

## For Homey app developers

The `betterlogiclibrary` npm package connects another Homey app to BLL. Install it with `npm install betterlogiclibrary` and add the `homey:app:net.i-dev.betterlogic` permission. See the [npm package](https://www.npmjs.com/package/betterlogiclibrary), its [documentation and examples](https://bitbucket.org/QlusterIT/nl.qluster-it.betterlogiclibrarynpm#readme), and the [developer guide](Developer-Guide). The package is a client; the BLL app supplies shared functionality.

## Before you start

Install [Better Logic Library](https://homey.app/a/net.i-dev.betterlogic/) on Homey. The current manifest requires compatibility `>=5.0.0`; Flow labels can vary by language and installed app version. This manual follows the current app source.

For user help and current examples, see the [users community topic](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876). Developers can also read the [developer topic](https://community.homey.app/t/app-pro-better-logic-library-for-developers/71761).

## Troubleshooting

| Symptom | First check |
| --- | --- |
| A Flow cannot find a variable | Check its exact name, type, and whether the Flow was saved. See [Variables](Variables). |
| A Flow does not start | Check the trigger, selected value, Flow enabled state, and [card behavior](Flows). |
| An expression fails | Check whether the card expects Math.js, a BLL expression, or `{[ ... ]}` text coding. See [BLL coding](BLL-Coding). |
| A device no longer updates | Confirm its linked variable still exists and has the right type. See [Devices](Devices). |
| A file link has expired | Generate a fresh download. See [App settings](App-Settings#file-server). |

## Canonical links

- [Better Logic Library on Homey](https://homey.app/a/net.i-dev.betterlogic/)
- [Public source repository](https://github.com/Qluster-IT/nl.qluster-it.BetterLogicLibrary)
- [This Wiki](https://github.com/Qluster-IT/nl.qluster-it.BetterLogicLibrary/wiki)
- [Report an issue](https://github.com/Qluster-IT/nl.qluster-it.BetterLogicLibrary/issues)
