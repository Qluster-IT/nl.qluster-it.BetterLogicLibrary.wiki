# Flow triggers

[Home](Home) · [Flows](Flows) · [Conditions](Flow-Conditions) · [Actions](Flow-Actions)

Use a trigger in the **When** part of a Flow.

| Card | Purpose |
| --- | --- |
| [A variable changed](Flow-trigger-Variable-Changed) | Starts when the selected BLL variable changes to a different value. |
| [A variable is set](Flow-trigger-Variable-Is-Set) | Starts whenever the selected BLL variable is written, even if its value stays the same. |
| [A number variable changed](Flow-trigger-Number-Variable-Changed) | Starts when a selected number changes by at least the threshold in the chosen direction. |
| [One of these variables changed](Flow-trigger-One-of-These-Variables-Changed) | Starts when any named variable in a comma-separated list changes. |
| [Any variable changed (DEBUG)](Flow-trigger-Any-Variable-Changed-Debug) | A diagnostic trigger entry exposed by the current manifest for variable changes. |
| [Any variable changed](Flow-trigger-Any-Variable-Changed) | Starts on a BLL value change and provides the changed variable name, type, and typed value as trigger tokens. |
| [When a number variable has been a certain value for a period](Flow-trigger-Number-Variable-Sustained) | Starts after a number comparison remains true for the configured duration. |
| [When a text variable has been a certain value for a period](Flow-trigger-Text-Variable-Sustained) | Starts after a text comparison remains true for the configured duration. |
| [When a yes/no variable has been a certain value for a period](Flow-trigger-Yes-No-Variable-Sustained) | Starts after a yes/no comparison remains true for the duration. |

## Variable changes and sets

A write and a change are different: **A variable is set** responds to every write, while **A variable changed** responds only when the stored value differs. Number changes can use a minimum threshold. **One of these variables changed** uses comma-separated exact variable names.

## Sustained values

The number, text, and yes/no sustained cards wait until their comparison remains true for the configured duration. Choose seconds, minutes, hours, or days and **once** or **repeatedly**. If the condition stops being true, the waiting period is reset. A write can restart the timer even if it repeats the same value.

## Troubleshooting

If a trigger does not run, check that the variable exists, the selected type matches, and the Flow is enabled. For number thresholds, compare old/new values and check direction and minimum amount. Sustained cards need a continuous match. The DEBUG trigger is not intended for ordinary automation; test global triggers on your installed version.
