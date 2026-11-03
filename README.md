# Graffalo for Pi

Create connected diagrams, edit the same saved document and export PNG or PDF
through Graffalo's hosted MCP service. This package contains six shared Agent
Skills and a native MCP configuration example. It contains no executable
extension, dependency, credential or model-provider configuration.

## Connect

Use a Pi version with native `pi mcp` commands. Extract this package into a
permanent directory, review it, then install its skills:

```sh
pi install /path/to/graffalo-pi
pi mcp add graffalo --url https://graffalo.io/mcp
pi mcp login graffalo
pi mcp list
```

Keep an existing Graffalo connection until you have identified it: `mcp add`
replaces a server with the same name. Installing skills does not automatically
install `mcp.json` or authorize access. Native OAuth opens Graffalo's consent
screen; choose the intended account and only the capabilities you need. No API
key or bearer token belongs in the package. Restart Pi or use `/reload`, then
run `/skill:graffalo-setup` and confirm the account and capabilities.

The six skills cover setup, source diagrams, repository architecture, database
schemas, sequence diagrams and review. Pi's native deferred/codemode discovery
avoids loading every Graffalo tool into a model's context at once. For models
that struggle with discovery, explicitly expose only the tools for the current
task; do not broaden the OAuth grant to solve a model limitation.

## Models and exports

Use your chosen Pi provider, including a local Ollama model. The
[Pi, OpenCode and Ollama guide](https://graffalo.io/docs/agents/local-harnesses.md)
explains provider setup and the difference between local inference and hosted
diagram processing. This package never selects a model or starts paid usage.

Ask for a synthetic Client → API → Database diagram, rename API, then request
PNG and PDF. The agent should read back the saved revision and inspect its
render. A text-only model cannot visually verify an image.

An export receipt or inline thumbnail is not an original file. Prefer native
MCP resource retrieval, or save exact `read_export` chunks programmatically and
verify the receipt's SHA-256. Never ask the model to transcribe base64. If the
client cannot save original bytes, return the private browser download link and
say that file saving was not verified. Do not create a public share as a workaround.

## Access and disconnect

Free accounts can create and edit five custom diagrams plus built-in demos,
with unlimited branded PNG/SVG/PDF and one clean export per rolling 24 hours.
The first saved demo edit uses one custom slot. Import and built-in chat require
trial/Pro. Model-provider charges and Graffalo access are separate.

`pi mcp logout graffalo` removes local credentials. Revoke this client's grant
in Graffalo → Account settings → Connected agents to terminate server access.
Removing skills does not revoke access. Private diagram links require sign-in.

[Support](https://graffalo.io/help.html) · [Terms](https://graffalo.io/terms) ·
[Privacy](https://graffalo.io/privacy). Package text is MIT-licensed; branding
permissions are in BRANDING.md. Native test results are recorded separately in
the client guide; a package is not a marketplace listing.
