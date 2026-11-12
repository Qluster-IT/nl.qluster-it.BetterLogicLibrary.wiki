# Simple HTTP Connector for Flows

[Supported apps](Supported-Apps) · [Variables](Variables) · [API](API)

The public [Simple HTTP Connector for Flows source](https://github.com/irritanterik/homey-http-request-actions)
documents actions that extract JSONPath values from HTTP responses or JSON
tokens into Better Logic variables.

For example, given a JSON response `{"temperature":21}`, a documented
JSONPath-to-Better-Logic action can select `$.temperature` and store the
result in a suitable BLL number variable. Configure the HTTP request and
select the variable in the connector's card. Verify the response and path
before relying on the result.

The public source uses an older Homey SDK. Check whether a compatible version
is available for your Homey and whether its cards are still present. This is
a **variable integration**; a BLL permission or variable action does not
establish that `{[ ... ]}` is decoded in the connector's text fields.
