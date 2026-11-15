# App settings

[Home](Home) · [Variables](Variables) · [Formatting](Formatting)

Open Better Logic Library's settings in Homey. The navigation groups related
features:

The following screenshots are from the
[BLL users topic, post 2](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/2).
They illustrate an earlier app version; the current layout may differ.

![Earlier BLL settings screen showing the Variables list and add/edit controls](https://us1.discourse-cdn.com/flex025/uploads/athom/optimized/3X/5/a/5a210d000681608a58fd1aebff2aaece8f168276_2_263x500.png)

*Historical screenshot: the Variables section and variable-list controls in an
earlier BLL layout; current labels may differ.*

| Section | Purpose |
| --- | --- |
| Variables | Add, inspect, edit, import, export and remove variables. See [Variables](Variables). |
| Coding | Learn and try BLL coding, built-in functions and modules. |
| Locale / Timezone | Configure the locale used for formatting; the page also shows formatting examples. |
| Formats | Configure shared date/time format definitions and custom formats. |
| Functions | Create and edit reusable JavaScript functions. See [BLL coding](BLL-Coding#custom-functions). |
| File Server | Configure temporary downloads for BLL and apps that use its file server. |
| Exports | Configure Excel date format, UTC inclusion, variable export filenames and an example Excel schema. |
| Options | Toggle live updates in the settings variable list, or export variables as Excel, CSV or JSON. |

Save changes where a **Save** button is shown. Shared functions and formats
can affect multiple Flows or supporting apps, so test changes before relying
on them.

The **Auto update** option only controls whether the open settings list follows
live variable-change events; it does not pause variables, Flows or other app
behavior. Turning it back on refreshes the list. The quick exports in this
menu are separate from the import/export controls in the Variables section.

The Coding page includes examples and an eye control for viewing the
format-code reference:

![Earlier BLL Coding settings screen with expression examples](https://us1.discourse-cdn.com/flex025/uploads/athom/optimized/3X/a/5/a5eaef999de43d08c376830a8a6628cef42af2ae_2_248x500.png)

*Historical screenshot: the Coding section and its example selector.*

![Earlier BLL Coding example reference expanded below the selector](https://us1.discourse-cdn.com/flex025/uploads/athom/optimized/3X/0/4/048321b08a47e9c6438718867efea27c0bc60f64_2_238x500.png)

*Historical screenshot: the reference panel shows an expression and its
expected use; verify the syntax in your installed app.*

![Earlier BLL Locale and TimeZone settings with a formatted date preview](https://us1.discourse-cdn.com/flex025/uploads/athom/optimized/3X/f/7/f79d65b8d5e0d74fd780e0a57763da47f4535b25_2_276x500.png)

*Historical screenshot: locale and time-zone selection with a live date
preview.*

![Earlier BLL Formats settings with shared date/time format fields](https://us1.discourse-cdn.com/flex025/uploads/athom/optimized/3X/6/0/6027e7b97f1f6d60b96d6c22ab97e71ba4e15b5d_2_250x500.png)

*Historical screenshot: shared format definitions can affect any app using
BLL formatting.*

## File server

The file server can provide temporary downloads on the local network or
through supported Homey download mechanisms. [Simple (Sys) LOG](https://homey.app/a/nl.nielsdeklerk.log/)
is an example consumer. Configure the port, automatic start, automatic
shutdown, and availability duration in seconds. In the current source, the
initial defaults are port `47330`, automatic start off, automatic shutdown on,
and 60 seconds availability. The auto-shutdown control is disabled when
auto-start is enabled.

Treat download URLs as sensitive: anyone who obtains one may be able to
download the file while it is available. Avoid exposing the server to the
internet and use an appropriate local network security policy. A link may
expire; generate a new one instead of expecting permanent storage.

## Exports and formatting JSON

The **Get all variables** action can produce variable data in multiple
formats. **Format JSON as CSV** and **Format JSON as Excel** transform JSON;
their output options and the Excel schema field are shown on the respective
cards. Use valid JSON as input. For Excel, settings includes a schema example
with column names, types and value functions. Excel format strings are not
BLL date format strings.

The 4.2.3 development source's CSV Base64 branch in **Format JSON as CSV**
uses a different result property from the one populated by the conversion.
Test that option on your installed version; ordinary CSV is a separate option.

Variable export filenames in settings support BLL coding. Consider what the
export contains before sharing it or a download link.
