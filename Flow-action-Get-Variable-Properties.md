# Get variable properties

[Home](Home) · [Flows](Flows) · [Actions](Flow-Actions)

## Purpose

Returns the variable’s last-set time as a formatted string and numeric timestamp tag.

## Arguments

| Argument | What to enter |
| --- | --- |
| `variable` (Variable) | Choose the BLL variable of the displayed type. Supported selectors may create a variable when the Flow is saved. |

## Outputs

| Token | Type | Meaning |
| --- | --- | --- |
| `lastChangedTick` | number | Last Changed (UTC tick) |
| `lastChanged` | string | Last Changed (datetime) |

## How it works

The numeric tag is milliseconds since the Unix epoch in current source.

## Example

Create `LastRoomUpdate` and place this action after the event whose freshness
you want to measure. In the next **Execute BLL-expression (as Tag)** card,
insert this action's **Last Changed (UTC tick)** token in the expression:

```javascript
Math.round((now - lastChangedToken) / 60000)
```

Replace the placeholder `lastChangedToken` by inserting the Flow token from
this action. Connect the expression's number result to a numeric condition
such as **Greater than**. To report the age, pass it through **Format number**
and connect that action's text result to a notification. This card order
evaluates the saved timestamp before calculating its age.

## Limitations and tips

Although the token title says UTC tick, source returns Date.getTime() milliseconds, not .NET ticks. It records the last set time, including same-value writes.

## Related guides

- [Variables](Variables) · [Getting started](Getting-Started) · [Examples](BLL-Examples)
