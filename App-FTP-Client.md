# FTP Client

[Supported apps](Supported-Apps) · [Examples](BLL-Examples)

[FTP Client](https://homey.app/a/nl.qluster-it.FtpClient/) documents BLL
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

![Example image file saved with the custom timestamp](https://us1.discourse-cdn.com/flex025/uploads/athom/original/3X/8/8/889b0386b12e500698969d8146bc9afec2dae9d0.png)
