# WhoisFreaks - Claude Code plugin marketplace

Official [Claude Code](https://docs.claude.com/en/docs/claude-code) plugin
marketplace for [WhoisFreaks](https://whoisfreaks.com): domain, DNS, IP, SSL and
threat-intelligence tools for Claude, via the hosted WhoisFreaks MCP server.

## Install (end users)

```bash
/plugin marketplace add WhoisFreaks/whoisfreaks-claude
```

```bash
/plugin install whoisfreaks@whoisfreaks
```

Then run `/mcp`, pick **whoisfreaks** and choose **Authenticate**. Your browser
opens the WhoisFreaks sign-in page. Sign in (or create a free account), click
**Allow**, and go back to Claude Code: **whoisfreaks** is connected with 28 tools.
There is no API key to copy or paste.

Don't have an account yet? Sign up at
[billing.whoisfreaks.com/signup](https://billing.whoisfreaks.com/signup).
Bulk tools and data feeds may need a plan of their own.

See [`plugins/whoisfreaks/README.md`](plugins/whoisfreaks/README.md) for the full
tool list, example prompts and data handling.

## Other Claude apps

In claude.ai, Claude Desktop and Cowork, add WhoisFreaks from the Connectors
directory, or add a custom connector with the URL
`https://mcp.whoisfreaks.com/oauth` and sign in with your WhoisFreaks account.

## Repo layout

```
.claude-plugin/marketplace.json     # marketplace manifest (lists the plugin)
plugins/whoisfreaks/                 # the plugin
  .claude-plugin/plugin.json         #   manifest + inline MCP server config
  .claude-plugin/icon.png            #   listing icon
  commands/domain-intel.md           #   /whoisfreaks:domain-intel slash command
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
[Privacy Policy](https://whoisfreaks.com/privacy-policy).
