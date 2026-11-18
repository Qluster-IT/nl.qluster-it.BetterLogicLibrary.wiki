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

## Use a shared format in the filename

[![Select a filename field with BLL support; date("shortdatetime") uses a shared format; Add .jpg only for JPEG image bytes; Use a safe explicit date pattern if needed](images/ftp-shared-format.svg)](images/ftp-shared-format.svg)

*Connection illustration: put a formatted date in a filename. Follow the steps below for the exact fields and checks.*

The [FTP announcement](https://community.homey.app/t/app-pro-ftp-client-control-ftp-servers-through-a-directory-based-ui-in-the-homey-app-or-web-app/70876/106)
uses `{[ date("shortdatetime") ]}.jpg`. Shared formats are
configurable in BLL, so the resulting filename depends on your settings.
For portable filenames, prefer an explicit, quoted pattern such as
`camera-{[ date("yyyy-MM-dd-HH-mm-ss") ]}.jpg`. This avoids slashes and
colons from locale-dependent display formats and uses a 24-hour clock.

## Archive a log as an Excel file

For larger archives, prefer FTP Client's dedicated **Save Simple (Sys)
Log export** card. It waits for the completed export and streams it to FTP,
without carrying the full log as an Advanced Flow token. Follow the
[streaming log archive guide](https://github.com/Qluster-IT/nl.qluster-it.FtpClient/wiki/App-Simple-Sys-Log).
The buffered Base64 alternative below is suitable only for small exports;
it can increase peak memory use substantially.

The [Base64-saving announcement](https://community.homey.app/t/app-pro-ftp-client-control-ftp-servers-through-a-directory-based-ui-in-the-homey-app-or-web-app/70876/110)
demonstrates Simple (Sys) LOG exporting its complete log as Excel Base64,
then FTP Client saving that content as a file:

![Simple Sys LOG Excel Base64 export connected to FTP Client's file-saving action](https://us1.discourse-cdn.com/flex025/uploads/athom/original/3X/8/9/89e19065f4d56af41d89bc6abf5feec3ba2008ea.png)

*Community Flow example: an Excel Base64 export is connected to FTP Client's
Base64-saving action.*

The screenshot saves `log.xlsx`. For the complete scheduled workflow,
format choices, and retaining daily copies, follow
[Simple (Sys) Log's FTP export walkthrough](https://github.com/Qluster-IT/nl.qluster-it.SimpleSysLog/wiki/Flow-Actions#archive-the-log-to-ftp).
Use FTP Client's **Save File from base64** to decode the export, not a
plain-text file action. See the current
[FTP save card reference](https://github.com/Qluster-IT/nl.qluster-it.FtpClient/wiki/Flow-Actions-Save-File-from-base64)
for destination fields and upload behavior.

## Archive BLL variables

[![Get all variables: Excel (base64); Variables tag goes to Save File from base64; Filename: a unique dated .xlsx name; Open the saved file and check its contents](images/variable-archive.svg)](images/variable-archive.svg)

*Connection illustration: save a dated variable report. Follow the steps below for the exact fields and checks.*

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
