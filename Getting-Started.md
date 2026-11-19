# Getting started

[Home](Home) · [Variables](Variables) · [Flows](Flows)

## Create your first variable

[![Better Logic Library Flow card example: Create your first variable](images/first-variable-browser.png)](images/first-variable-browser.png)

*Actual Homey card examples, saved but disabled. They have not been run; follow this page for the full setup and connections.*

1. Install [Better Logic Library](https://homey.app/a/net.i-dev.betterlogic/).
2. Open its app settings in Homey and select **Variables**.
3. Choose **Add variable**, enter `DoorCount`, select **Number**, and add it.
4. Create a Flow with an event such as a door opening. Add BLL's
   **Increment number variable** action, select `DoorCount`, and enter `1`.
5. Save and run the Flow. Check the value in app settings.

The order is **door event → increment DoorCount by 1**. The action changes
the variable before the next card runs.

```mermaid
flowchart TD
  A[Door opens] --> B[Increment DoorCount by 1]
  B --> C[Check DoorCount in Variables settings]
```

To react to the count, create another Flow using **A variable changed** and
select `DoorCount`. Add a **Greater than** condition if you only want to act
above a threshold. A variable set to the same value does not count as changed;
use **A variable is set** when you need both cases.

You can also create a variable from a compatible typed Flow card: type its name
in the variable selector, select the create option, and save the Flow. These
automatically created variables have a different lifecycle from variables
created in settings. Read [Variables](Variables) before removing cards.

## Try dynamic text

[![Better Logic Library Flow card example: Text containing BLL coding](images/dynamic-text-browser.png)](images/dynamic-text-browser.png)

*Actual Homey card examples, saved but disabled. They have not been run; follow this page for the full setup and connections.*

In BLL's **Execute Text (as Tag)** action, enter:

```text
Hello, today is {[ date("dddd") ]}.
```

Use the action's resulting text tag in a later card. The weekday depends on the
configured locale. The same `{[ ... ]}` syntax works directly in text fields
that a [supporting app](Supported-Apps) explicitly decodes. It does not work
automatically in every Homey text field.

For a calculation without surrounding text, use **Execute BLL-expression
(as Tag)** with `2 + 3` and use the number tag. Do not include `{[ ]}` in an
expression-only card. See [BLL coding](BLL-Coding) for the differences.

## Next steps

- [Browse all current Flow cards](Flows).
- [Use a BitFlip, NumSlide, or Trigger device](Devices).
- [Try a text, date, or list example](BLL-Examples).
- [Check a problem by symptom](Troubleshooting).
