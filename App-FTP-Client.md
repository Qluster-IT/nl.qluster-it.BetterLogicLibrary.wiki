# FTP Client

[Supported apps](Supported-Apps) · [Examples](BLL-Examples)

[FTP Client](https://github.com/Qluster-IT/nl.qluster-it.FtpClient/wiki) documents BLL
coding in text arguments. Configure a server and destination in FTP Client,
then use a supported filename field, such as in the image-saving Flow:

```text
snapshot-{[ date("yyyy-MM-dd") ]}.jpg
```

For a date such as 2026-11-12, this produces `snapshot-2026-11-12.jpg`.
For more frequent uploads, add the time:

```text
snapshot-{[ date("yyyy-MM-dd-HH-mm-ss") ]}.jpg
```

The expressions are evaluated when the card runs. Two uploads producing the
same path can overwrite a file, depending on server behavior. Avoid secrets
in filenames. See the [FTP Client BLL examples](https://community.homey.app/t/app-pro-ftp-client-control-ftp-servers-through-a-directory-based-ui-in-the-homey-app-or-web-app/70876/106).

## Community example

The original [BLL users topic](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/1)
shows a Save Image Token Flow and the resulting file. The card displays
`Micro Web Server - _Test` as the selected destination. These screenshots
illustrate an earlier version of the apps; use the current format codes
documented above when adapting the example.

![Save Image Token Flow card with a BLL timestamp and a Micro Web Server destination](https://us1.discourse-cdn.com/flex025/uploads/athom/original/3X/c/b/cbdf7a46238eb6597776874ea66ce83adf3b2e2f.png)

*Historical Flow screenshot: a BLL date expression is used in the destination
filename.*

![Example image file saved with the custom timestamp](https://us1.discourse-cdn.com/flex025/uploads/athom/original/3X/8/8/889b0386b12e500698969d8146bc9afec2dae9d0.png)

*Community result: the saved image uses the timestamped filename.*

## Two filename styles from the FTP topic

The [FTP announcement](https://community.homey.app/t/app-pro-ftp-client-control-ftp-servers-through-a-directory-based-ui-in-the-homey-app-or-web-app/70876/106)
shows both a custom date pattern and a shared named format:

![FTP image-saving card with a custom BLL date pattern](https://us1.discourse-cdn.com/flex025/uploads/athom/original/3X/2/d/2d7337e8e00e43abf5680ccfddb6793ae6b4653e.png)

*Historical Flow screenshot: an explicit date pattern is embedded in the
image filename.*

![FTP image-saving card using the shared shortdatetime format](https://us1.discourse-cdn.com/flex025/uploads/athom/original/3X/5/5/55c681dd5549d5f3e28c71e1ebcf580d0e94e35c.png)

*Historical Flow screenshot: the filename uses BLL's shared
`shortdatetime` format.*

The second screenshot uses `{[ date("shortdatetime") ]}.jpg`. Shared formats
are configurable in BLL, so the resulting filename depends on your settings.
For portable filenames, prefer an explicit pattern such as
`camera-{[ date("yyyy-MM-dd-HH-mm-ss") ]}.jpg`. This is an adaptation:
it avoids slashes and colons that a locale-dependent display format might
produce. Date codes in older screenshots can differ from current examples.

## Archive a log as an Excel file

The [Base64-saving announcement](https://community.homey.app/t/app-pro-ftp-client-control-ftp-servers-through-a-directory-based-ui-in-the-homey-app-or-web-app/70876/110)
demonstrates Simple (Sys) LOG exporting its complete log as Excel Base64,
then FTP Client saving that content as a file:

![Simple Sys LOG Excel Base64 export connected to FTP Client's file-saving action](https://us1.discourse-cdn.com/flex025/uploads/athom/original/3X/8/9/89e19065f4d56af41d89bc6abf5feec3ba2008ea.png)

*Historical Flow screenshot: an Excel Base64 export is connected to FTP
Client's Base64-saving action.*

The screenshot saves `log.xlsx`. For the complete scheduled workflow,
format choices, and retaining daily copies, follow
[Simple (Sys) Log's FTP export walkthrough](https://github.com/Qluster-IT/nl.qluster-it.SimpleSysLog/wiki/Flow-Actions#archive-the-log-to-ftp).
Use FTP Client's **Save File from base64** to decode the export, not a
plain-text file action. See the current
[FTP save card reference](https://github.com/Qluster-IT/nl.qluster-it.FtpClient/wiki/Flow-Actions-Save-File-from-base64)
for destination fields and upload behavior.

## Archive BLL variables

The same announcement explicitly mentions BLL variables as another source.
Use **Get all variables**, select **Excel (base64)** as its format, and pass
the **Variables** output token to FTP Client's **Save File from base64**:

```text
bll-variables-{[ date("yyyy-MM-dd-HH-mm-ss") ]}.xlsx
```

This is an adaptation of the documented export-to-file workflow, not a
separate forum screenshot. See [BLL exports](App-Settings#exports-and-formatting-json)
for available formats. Use settings' variable export/import when you need
the app's corresponding data-transfer workflow; an Excel report is not a
complete Homey backup.

Verify the saved file can be opened, set a retention policy on the server,
and protect exported values and camera images. Use an appropriately secured
server connection supported by your installed FTP Client version.
