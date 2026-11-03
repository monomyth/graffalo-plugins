# Graffalo for OpenCode

Create connected diagrams, edit the same saved document and export PNG or PDF
through Graffalo's hosted MCP service. This is a configuration-and-skills bundle,
not an executable OpenCode JavaScript plugin. It has no runtime dependency,
install script, credential or model-provider configuration.

## Connect

Review the extracted package. Copy its six `.opencode/skills/graffalo-*`
directories into your project's `.opencode/skills/`, keeping unrelated skills.
Merge the `mcp.graffalo` entry from `opencode.json` into your existing project
configuration; do not replace the rest of that file. Its connection is:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "graffalo": {
      "type": "remote",
      "url": "https://graffalo.io/mcp",
      "enabled": true
    }
  }
}
```

From that project, run:

```sh
opencode mcp auth graffalo
opencode mcp list
```

Native OAuth opens Graffalo's consent screen. Choose the intended account and
only the needed capabilities. No API key or bearer token is needed. Restart
OpenCode, ask it to load `graffalo-setup`, and confirm the account and capabilities.
The other shared skills cover source diagrams, repository architecture, database
schemas, sequence diagrams and review. Tools and skills load separately.

## Models and exports

Use your chosen OpenCode provider, including Ollama. Follow the
[Pi, OpenCode and Ollama guide](https://graffalo.io/docs/agents/local-harnesses.md)
for local-model configuration. This bundle does not select a provider or model.
Start with a small synthetic diagram and a tool-capable model; expose only the
Graffalo tools needed for the task when model context is limited.

After editing, read back the saved revision and inspect its render. A model
without vision cannot visually verify it. Request PNG and PDF separately.
A receipt or thumbnail is not an original file: verify saved bytes against the
receipt's SHA-256. Use native resources or exact `read_export` tool bytes;
never transcribe base64 through generated text. If OpenCode cannot save them,
return the private browser download link and state that limitation. Do not make
the document public to deliver a file.

On OpenCode 2.x, Code Mode can pass the export receipt directly to
`tools.opencode.read_mcp_resource`, retaining the original file attachment.
Prefer that programmatic chain to asking a model to copy the opaque resource
URI. The local-harness guide includes the tested PDF recipe.

## Access and disconnect

Free accounts can create and edit five custom diagrams plus built-in demos,
with unlimited branded PNG/SVG/PDF and one clean export per rolling 24 hours.
The first saved demo edit uses a custom slot. Import and built-in chat require
trial/Pro. A local model does not move the hosted diagram service onto your machine.

`opencode mcp logout graffalo` removes local credentials. Also revoke the grant
in Graffalo → Account settings → Connected agents to terminate server access.
Removing configuration or skills alone is not server-side revocation.

[Support](https://graffalo.io/help.html) · [Terms](https://graffalo.io/terms) ·
[Privacy](https://graffalo.io/privacy). Package text is MIT-licensed; branding
permissions are in BRANDING.md. Check the client guide for actual native-test
evidence; configuration support does not imply a marketplace listing.
