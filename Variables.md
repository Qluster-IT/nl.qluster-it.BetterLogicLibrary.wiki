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
illustrates adding a variable. This screenshot is from an earlier version:

![Earlier BLL variable form showing how to enter a name and choose its type](https://us1.discourse-cdn.com/flex025/uploads/athom/original/3X/3/e/3e26d589acbddfbbfeed9c8e1c600dd3925b173e.png)

*Historical screenshot from the community guide: use the current Variables
settings controls to add a name and choose its data type.*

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
