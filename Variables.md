# Variables

[Home](Home) · [Getting started](Getting-Started) · [Flow cards](Flow-Cards)

BLL stores named values that can be used in Flow cards and, for supported
types, as Homey tags.

| Type | Use |
| --- | --- |
| String / text | Store text, such as a status. |
| Number | Store a count or measurement. |
| Boolean / yes-no | Store a true/false state. |
| Trigger | Represent an event that can be executed from a Flow or device. |

In app settings, **Variables** lets you add, search, inspect, edit and delete
variables. The list includes the name, value, type, last-set time and whether
the variable was automatically created. Number variables can have Insights.

The [community settings guide](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/2)
also covers creating variables. Use the current Variables settings controls
in your installed version; the live example below shows the current English
list.

## Live example

The current English BLL settings list below shows the four variables used in
the [live Flow example](Flow-Examples#live-bll-variables-devices-and-flow).
The number, Boolean and trigger variables are connected to their matching
BLL devices; the string is updated through settings and Flow cards. See
[Devices](Devices).

![Current Better Logic Library Variables settings panel showing Wiki Example Status, Wiki Example Count, Wiki Example Enabled, and Wiki Example Event with their current values](images/BLL-Wiki-Variables.png)

*Live example after one Trigger press: `Wiki Example Count` is `4`;
`Wiki Example Status` is `The trigger button was pressed`; and
`Wiki Example Enabled` remains `true`. The trigger's last-set time is
refreshed by the event.*

To reproduce it, create `Wiki Example Status` as a String with
`Watering complete`, `Wiki Example Count` as a Number with `3`,
`Wiki Example Enabled` as a Boolean with `true`, and `Wiki Example Event`
as a Trigger. The example Flow increments the count and changes the status
when the Trigger device is pressed. For the device pairing and exact Flow
cards, see the [complete walkthrough](Flow-Examples#live-bll-variables-devices-and-flow).

## Manual and automatic variables

A variable created in settings is managed manually. In compatible typed Flow
cards you can type a new name, select the create option and save the Flow; BLL
creates it automatically. Save the Flow before looking for its tag.

Automatically created variables may be removed when no longer referenced by
the relevant BLL Flow cards. A reference typed into an expression, an external
app, or a device is not a substitute for a saved variable selector. For data
that must persist independently, create the variable in settings.

> Deleting a variable can break Flows and integrations that use it. Check
> dependencies and make an export before deleting variables or using
> **Delete All**.

## Export and import

Use **Export** and **Import** in Variables settings to copy variable data.
Keep exports somewhere private: names and values may contain sensitive
information. Test your recovery procedure before making destructive changes.
Import can affect the existing variable collection; do not assume it is a
safe merge. Export first and check your Flows and values afterwards.
The **Get all variables** Flow action also supports export formats; see
[App settings](App-Settings).

## Names and types

Choose meaningful, distinct names and use the correct variable type for each
card. When an existing variable is selected, keep its name and type consistent
across Flows, devices and API calls. Changing or removing a variable does not
automatically repair those references.

For lists, store JSON in a text variable rather than trying to create an
array variable type; see [lists and rolling history](BLL-Lists-JSON).
Use [timestamp and freshness examples](BLL-Time-Recipes) when deciding
whether a stored sensor reading is still suitable for a calculation.
