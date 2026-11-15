# Simple (Sys) Log

[Supported apps](Supported-Apps) · [File server settings](App-Settings#file-server)

[Simple (Sys) Log](https://github.com/Qluster-IT/nl.qluster-it.SimpleSysLog/wiki)
supports BLL coding directly in selected Flow-card fields, as well as using
BLL's file server for downloads. Install BLL alongside the logging app to
evaluate expressions; ordinary text and Homey Flow tokens work without BLL.

## BLL coding in Flow cards

You can use `{[ ... ]}` expressions directly in:

- **Message** fields on the app's logging and Timeline actions.
- **App/group** fields on the grouped logging and Timeline-and-log actions.
- **Message** and **App/group** fields on the Syslog client device action.

For example, put this in a supported **Message** field:

```text
Door opened on {[date("dddd")]}.
```

BLL replaces the expression with the current weekday when the action runs.
You do not need a separate BLL action to prepare this message.

The Excel, CSV and JSON export filename fields in app settings also support
expressions. The **App/group** filter on the **A log is generated** trigger
does not. If BLL is unavailable, expressions remain as literal text.

See the logging app's [BLL coding guide](https://github.com/Qluster-IT/nl.qluster-it.SimpleSysLog/wiki/BLL-Coding)
for supported fields, examples and troubleshooting, and its
[Flow actions](https://github.com/Qluster-IT/nl.qluster-it.SimpleSysLog/wiki/Flow-Actions)
for the individual cards.

## Report several timer states

The [community timer-report Flow](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/237)
also uses BLL as a text accumulator: loop over Chronograph timer names,
append their running states to a BLL variable, then send that variable's
tag to Simple (Sys) Log. See the
[step-by-step workflow](Flow-Examples#log-the-running-state-of-many-chronograph-timers).
This passes already-built text to the log; it does not depend on the log
app decoding BLL expressions.

## Download a log through BLL's file server

The [current topic](https://community.homey.app/t/app-pro-simple-sys-log-use-this-app-for-simple-sys-logging/77533/1)
documents complete-log exports as Excel, CSV and JSON from the mobile app,
developer tools and Flows. The
[original file-server demonstration](https://community.homey.app/t/simple-log-app-former-main-topic-deprecated/146/164)
shows why BLL is involved: the logging app gives BLL file content and
receives a temporary download URL.

1. Install BLL and check its [file-server settings](App-Settings#file-server).
2. Open Simple (Sys) LOG and select the required export format.
3. Download using the offered link while it is available.
4. Open the saved file and verify its content.

See [file server settings](App-Settings#file-server) for the port, startup
and availability controls. Protect download links and log contents: they
may contain private information.

The historical demonstration mentions a 30-second link lifetime; do not
treat that as the current default. Your BLL availability setting and the
export/download mechanism determine the actual behavior. Do not open a
router port simply to reproduce an old screenshot.

## Archive the complete log to FTP

The [FTP example](https://community.homey.app/t/app-pro-ftp-client-control-ftp-servers-through-a-directory-based-ui-in-the-homey-app-or-web-app/70876/110)
uses the logging app's **Get complete log as Excel (Base64)** card and
passes the result to FTP Client's Base64-saving action:

![Simple Sys LOG exporting Excel Base64 for FTP Client to save](https://us1.discourse-cdn.com/flex025/uploads/athom/original/3X/8/9/89e19065f4d56af41d89bc6abf5feec3ba2008ea.png)

*Historical Flow screenshot: the complete log's Excel Base64 output is
passed to FTP Client.*

Add a daily schedule and a unique filename for a rotating archive.
See the [FTP walkthrough](App-FTP-Client#archive-a-log-as-an-excel-file).
Base64 is a transport encoding, not encryption.

## Log an already formatted BLL message

As an adaptation of the timer-report technique, use BLL's **Execute Text
(as Tag)** before the log action:

```text
Heating checked at {[ date("HH:mm") ]}: mean {[ number(math.mean([18, 20, 22]), 1) ]}
```

Pass the resulting **text tag** to Simple (Sys) Log. You can replace the
sample readings with sensor tags and use the log app's group/severity fields
to organize entries. This separate formatting step is optional for the
BLL-supported Message fields listed above: they can evaluate the expression
directly. Use the text-tag approach when you want to reuse the same formatted
message in several actions.
