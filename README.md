# WhoisFreaks - Claude Code plugin marketplace

Official [Claude Code](https://code.claude.com/docs/en/plugins) plugin
marketplace for [WhoisFreaks](https://whoisfreaks.com): domain, DNS, IP, SSL and
threat-intelligence tools for Claude, via the hosted WhoisFreaks MCP server.

## Getting started

Install WhoisFreaks from the Claude plugin directory, or add this repository as
a plugin marketplace in Claude Code. The plugin signs in with your WhoisFreaks
account, so there is no API key to copy or paste. A free account includes trial
credits. Bulk tools and data feeds may need a plan of their own.

Step-by-step setup for Claude Code, claude.ai, Claude Desktop and Cowork is in
the [WhoisFreaks guide for Claude](https://whoisfreaks.com/integrations/third-party/claude).

See [`plugins/whoisfreaks/README.md`](plugins/whoisfreaks/README.md) for the full
tool list, example prompts and data handling.

## Repo layout

```
.claude-plugin/marketplace.json     # marketplace manifest (lists the plugin)
plugins/whoisfreaks/                 # the plugin
  .claude-plugin/plugin.json         #   manifest + inline MCP server config
  commands/domain-intel.md           #   /whoisfreaks:domain-intel slash command
  icon.png                           #   listing icon
  README.md                          #   user docs
```

## License

Released under the [MIT License](LICENSE). You are free to use, copy, modify
and redistribute this marketplace manifest and its command definitions.

The MIT license covers only the files in this repository (the install manifest
and slash-command prompts). It does not grant access to the WhoisFreaks API
itself: each user needs their own WhoisFreaks account and API credits, and all
API usage is governed by the
[WhoisFreaks Terms of Service](https://whoisfreaks.com/terms) and
[Privacy Policy](https://whoisfreaks.com/connectors-privacy-policy).
