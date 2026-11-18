# App settings

[Home](Home) · [Variables](Variables) · [Formatting](Formatting)

Open Better Logic Library's settings in Homey to manage its variables, coding,
formatting, functions, file server and exports.

Open Homey **Settings**, choose **Apps** > **Better Logic Library**, then
select **Configure** to open the app settings. The current example below was
captured in English on HP2023 with BLL v4.3.0 Development. It shows the
Variables section with live example data used in the
[variable and device Flow](Flow-Examples#live-bll-variables-devices-and-flow).

![Current Better Logic Library Variables settings panel listing the Wiki example variables, their types, and values](images/BLL-Wiki-Variables.png)

*Live example: after pressing the Trigger device once, `Wiki Example Count`
is `4` and `Wiki Example Status` is `The trigger button was pressed`. See
[Variables](Variables#live-example) for the setup and expected results.*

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

## Current settings examples

These live screenshots were captured in English on HP2023 with BLL v4.3.0
Development. They show only the BLL settings content; labels and controls may
vary in other versions.

### Coding

![BLL Coding settings with a live English expression example](images/BLL-Wiki-Coding.png)

*The panel shows BLL expression syntax and an example evaluated in English.*

### Locale / Timezone

![BLL Locale and Timezone settings panel with the locale set to English (en)](images/BLL-Wiki-Locale-Timezone.png)

*The selector is set to English (en); the section explains how locale and
timezone affect BLL coding.*

### Formats

![BLL Formats settings showing the Date and Time defaults and their English preview values](images/BLL-Wiki-Formats.png)

*The live previews show how the shared date-and-time formats render the same
moment. The full Formats page also lists separate Date and Time groups.*

Save changes where a **Save** button is shown. Shared functions and formats
can affect multiple Flows or supporting apps, so test changes before relying
on them.

The **Auto update** option only controls whether the open settings list follows
live variable-change events; it does not pause variables, Flows or other app
behavior. Turning it back on refreshes the list. The quick exports in this
menu are separate from the import/export controls in the Variables section.

Use the **Coding**, **Locale / Timezone**, and **Formats** sections in your
installed version. Their controls and labels can change between releases;
the reference pages for [coding](BLL-Coding) and [formatting](Formatting)
explain the behavior independently of a particular screen layout.

## File server

![Current English BLL File Server settings with port, automatic start and shutdown, and availability controls](images/BLL-Wiki-File-Server.png)

*HP2023 in Light mode: the internal port and availability options are
separate from the completed download link offered by an exporting app.*

[![Request a fresh export; Wait until file writing succeeds; Open the offered download link; Check the saved file before the link expires](images/temporary-download.svg)](images/temporary-download.svg)

*Connection illustration: wait for a complete download. Follow the steps below for the exact fields and checks.*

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

The internal file-server port receives uploads; it is not the address to
invent for a completed download. Use the actual link supplied by the app.
Local and cloud hosted downloads can use Homey's download proxy. A reserved
link is not ready until the file has finished writing.

## Exports and formatting JSON

[![Settings download: CSV, Excel or JSON; The file is written before it is offered; Flow token: use the card format selector; Protect exports and check their contents](images/export-format.svg)](images/export-format.svg)

*Connection illustration: choose the export route. Follow the steps below for the exact fields and checks.*

The **Get all variables** action can produce variable data in multiple
formats. **Format JSON as CSV** and **Format JSON as Excel** transform JSON;
their output options and the Excel schema field are shown on the respective
cards. Use valid JSON as input. For Excel, settings includes a schema example
with column names, types and value functions. Excel format strings are not
BLL date format strings.

Variable export filenames in settings support BLL coding. Consider what the
export contains before sharing it or a download link.

Settings exports write CSV, Excel and JSON as streams and offer the download
only after writing succeeds. An expired or failed link needs a fresh export.
If the browser cannot open the offered link automatically, use the displayed
manual link. Merely opening a browser tab does not prove a file was saved:
open the downloaded file and check its contents. Flow output tokens remain a
separate, buffered route; for larger archives prefer a download-link workflow
when the receiving app supports one.
