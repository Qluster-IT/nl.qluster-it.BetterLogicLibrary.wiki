# Developer guide

[Home](Home) · [API](API) · [Supported apps](Supported-Apps)

Better Logic Library exposes shared functionality to Homey apps. The
[`betterlogiclibrary` npm package](https://www.npmjs.com/package/betterlogiclibrary)
is a client/loader; install the BLL Homey app as well. See the
[package documentation](https://bitbucket.org/QlusterIT/nl.qluster-it.betterlogiclibrarynpm#readme)
and [developer forum](https://community.homey.app/t/app-pro-better-logic-library-for-developers/71761).

## Install and initialize

[![Install the client and the Homey BLL app; Declare the BLL communication permission; Await BL.init before using the client; Decode supported text; handle unavailable BLL](images/client-initialization.svg)](images/client-initialization.svg)

*Connection illustration: add bll support to an app. Follow the steps below for the exact fields and checks.*

```sh
npm install betterlogiclibrary
```

Add the permission to your app manifest, preserving your other permissions:

```json
{
  "permissions": ["homey:app:net.i-dev.betterlogic"]
}
```

Initialize from your Homey app:

```javascript
const Homey = require('homey');
const { BL } = require('betterlogiclibrary');

class ExampleApp extends Homey.App {
  async onInit() {
    await BL.init({ homey: this.homey });
  }
}
```

To opt a text argument into BLL coding, decode it before using it:

```javascript
const decodedText = await BL.decode(args.text);
```

Document which fields you decode and whether BLL is required. In the current
client, `BL.decode` returns the input unchanged when BLL is not ready;
`BL.express` can throw when unavailable. Do not silently assume that an
unchanged value was evaluated successfully.

## Shared modules

Modules are opt-in. The package documentation demonstrates initializing with
`modules: ['_', 'math', 'datetime']` to load shared modules, then using
`BL._` and `BL.datetime`. The loader also exposes other modules such as
`number` and `json`. Consult the package documentation and test the version
you ship: availability depends on the BLL app and loader versions.

The client supports options including `silent`, `waitTime` and `required`;
do not assume that optional decoding and required module loading have the same
failure behavior. Handle missing or stopped BLL explicitly for your use case.
Only evaluate trusted expressions and be careful with input that will become
code. Tell users what happens if BLL is unavailable.

## Calling the app API

Homey apps can call BLL through Homey's app API with the permission above.
HomeyScript uses a different client interface. Examples and endpoint details
are in [API](API). The permission permits communication; it does not
automatically decode your app's Flow arguments.
