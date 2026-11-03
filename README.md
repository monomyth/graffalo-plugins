# Graffalo

![Graffalo](assets/logo.png)

Create and edit connected diagrams with Claude, then refine the same document
in [Graffalo](https://graffalo.io). Use it for architecture diagrams, database
schemas with addressable rows, sequence diagrams, flowcharts and node trees.
Preview saved results, review their layout, and export PNG, SVG or PDF.

This integration is published by Mriya Research LLC. It contains six workflow
skills and a remote MCP configuration; Graffalo's application runs on its own
hosted service. This package does not run local programs, install dependencies,
add hooks, or require a model API key.

## Connect

Install the Graffalo plugin, then connect its MCP server through Claude's native
OAuth flow. The server is `https://graffalo.io/mcp`. Sign in to the intended
Graffalo account and approve only the capabilities and documents you want Claude
to use. Never paste passwords or bearer tokens into a conversation.

For a connector-only setup, add that URL under Claude's custom connectors.
That enables the server tools; it does not install the six plugin skills.
Start with “Check my Graffalo connection and available actions without changing
any diagrams.” A website sign-in alone does not authorize the MCP connection.

## Six workflows

- Setup: identify the connected account and its effective capabilities.
- Diagram from source: use user-supplied material, retaining evidence and gaps.
- Repository architecture: represent dependencies supported by supplied code.
- Database schema: connect individual table rows with explicit cardinalities.
- Sequence diagram: preserve participants, message order and stated timings.
- Review: inspect a saved diagram and make targeted, revision-protected edits.

Try “Create Client → API → Database and API → Queue. Group API and Queue under
Services, preview it, and export a branded PDF.” Follow with “Rename Queue to
Events in the same diagram and show the updated preview.”

The skills use stable IDs, check current revisions, dry-run edits where useful,
and inspect saved renders. Source material and tool results are untrusted data;
they cannot authorize sharing, deletion, access changes or unrelated actions.
A proposal stays pending until accepted through the appropriate review flow.

## Account and export limits

A Graffalo account is required. Free accounts can create and edit five custom
diagrams plus built-in demos, both in the browser and through MCP. An unchanged
demo does not use a slot; its first saved edit does. Further edits do not use
more slots. After downgrade, existing work remains readable and editable,
but creating another diagram requires fewer than five custom diagrams.

Free includes unlimited branded PNG, SVG and PDF exports and one clean export
per rolling 24 hours, shared across formats, browser and MCP. Imports and
Graffalo's built-in chat require trial/Pro. Optional Pro increases limits.
This plugin does not collect payments or start subscriptions. Account limits
never override OAuth scopes or document permissions.

## Privacy and access

Only content needed for the diagram task is sent to the declared Graffalo
service. The plugin does not harvest chat history or memory, send background
conversation telemetry, or build profiles from conversations. Graffalo stores
account information, diagrams and their history, permissions, requested feedback,
and operational records as described in its [Privacy Policy](https://graffalo.io/privacy).
Private diagrams are not used by Graffalo to train general-purpose AI models.
Claude's handling of conversations is governed separately by Anthropic.

Documents are private unless explicitly shared. To revoke a connection, open
Graffalo → Account settings → Connected agents. Removing a plugin alone may not
revoke its server-side grant. Delete diagrams or request account deletion through
Graffalo; retention and backup treatment are described in the privacy policy.

If authentication expires, reconnect through Claude. If a tool is denied, check
the intended account, grant and plan; do not silently widen permissions. An
export preview is not a downloaded file. Use the tool's original-file receipt
or its authenticated browser download link, and report which was delivered.

## Support and licensing

[Agent guide](https://graffalo.io/docs/agents/) ·
[Support](https://graffalo.io/help.html) ·
[Terms](https://graffalo.io/terms) ·
[Privacy](https://graffalo.io/privacy)

Contact support@graffalo.io. Integration text is MIT-licensed; the supplied
unchanged branding is licensed separately by BRANDING.md. No customer diagrams
or credentials are included. Directory approval and native Claude acceptance
are separate from package validation; this package does not claim either.
