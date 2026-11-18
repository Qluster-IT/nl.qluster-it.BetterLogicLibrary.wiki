# HomeyScript integration

[![Get app net.i-dev.betterlogic; GET the encoded variable name; Check that the result is a variable object; Use its value; handle missing-variable errors](images/homeyscript-variable.svg)](images/homeyscript-variable.svg)

*Connection illustration: read a variable from a script. Follow the steps below for the exact fields and checks.*

[Home](Home) · [API](API)

HomeyScript can read or update BLL variables through Homey's app API. This is
optional; BLL's own cards and settings do not need HomeyScript.

## Set up and test

1. Install [HomeyScript](https://homey.app/a/com.athom.homeyscript/) and BLL.
2. Create a harmless test variable in [Variables](Variables).
3. Follow [Calling from HomeyScript](API#calling-from-homeyscript), starting
   with a read operation.
4. Check the returned variable, then try an update on that test variable only.

The script sends a path and, for writes, a body to BLL's API. Current
HomeyScript methods use options objects such as `get({ path })` and
`post({ path, body })`; older `apiGet` or `apiPut` examples are not interchangeable.
The [API reference](API) lists the current routes and methods.

Keep credentials and private values out of scripts you share. Read and
review any community script before allowing it to change variables or Flows.
