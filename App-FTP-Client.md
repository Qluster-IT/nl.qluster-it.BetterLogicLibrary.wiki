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
