# Google Services

[Supported apps](Supported-Apps) · [Examples](BLL-Examples)

[Google Services](https://homey.app/a/nl.qluster-it.GoogleServices/) documents
BLL coding in text arguments, including text-to-speech. Install BLL and
configure the Google Services voice and playback device first.

In a supported **Start saying** text field, try:

```text
Hello, today is {[ date("dddd") ]}.
```

Or use two expressions in one message:

```text
Today is {[ date("dddd") ]}, and the time is {[ date("HH:mm") ]}.
```

The [Google Services examples](https://community.homey.app/t/app-pro-google-services-app-for-translate-and-new-text-to-speech-for-any-device-with-url-input/43257/357)
show date output using the selected voice language. Test the voice and locale
you choose; the spoken result varies with language and time zone.
