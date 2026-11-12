# Simple (Sys) LOG

[Supported apps](Supported-Apps) · [File server settings](App-Settings#file-server)

[Simple (Sys) LOG](https://homey.app/a/nl.nielsdeklerk.log/) is named in BLL's
settings as an app that can use BLL's file server to provide downloads.
This is a **file-server integration**, not proof that its text fields decode
BLL coding.

For example, when a supported log export offers a temporary download through
BLL, configure the BLL file server and download the generated file before the
availability period expires. The exact export action and availability depend
on the installed Simple (Sys) LOG version. Protect links and log contents:
they may contain private information.

See [file server settings](App-Settings#file-server) for the port, startup
and availability controls.

## Report several timer states

The [community timer-report Flow](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/237)
also uses BLL as a text accumulator: loop over Chronograph timer names,
append their running states to a BLL variable, then send that variable's
tag to Simple (Sys) LOG. See the
[step-by-step workflow](Flow-Examples#log-the-running-state-of-many-chronograph-timers).
This passes already-built text to the log; it does not depend on the log
app decoding BLL expressions.
