# WhoisFreaks for Claude

Domain, DNS, IP, SSL and threat-intelligence lookups for Claude, powered by the
[WhoisFreaks API](https://whoisfreaks.com). The plugin adds 28 read-only tools
for ownership, DNS, IP, certificate and domain-risk questions. It connects to
the hosted WhoisFreaks MCP server, so there is nothing to build, run or host.

## Install in Claude Code

```bash
/plugin marketplace add WhoisFreaks/whoisfreaks-claude
/plugin install whoisfreaks@whoisfreaks
```

Then sign in once:

1. Run `/mcp`, pick **whoisfreaks** and choose **Authenticate**.
2. Your browser opens the WhoisFreaks sign-in page. Sign in, or create a free
   account at [billing.whoisfreaks.com/signup](https://billing.whoisfreaks.com/signup).
3. The page asks to connect WhoisFreaks to Claude Code. Click **Allow**.
4. Go back to Claude Code. **whoisfreaks** shows as connected with 28 tools.

There is no API key to copy or paste. Claude Code keeps you signed in and
renews access on its own. If you don't use it for 30 days, you sign in again.

A free account includes trial credits. Bulk tools and data feeds may need a plan
or a subscription of their own; add one at
[billing.whoisfreaks.com](https://billing.whoisfreaks.com).

## Other Claude apps

In claude.ai, Claude Desktop and Cowork, add WhoisFreaks from the Connectors
directory, or add a custom connector with the URL
`https://mcp.whoisfreaks.com/oauth` and sign in with your WhoisFreaks account.

## What you can ask

```
Who owns apple.com? Give me full WHOIS details.
Show the complete ownership history for whoisfreaks.com.
What are the MX and NS records for github.com?
Where is 1.1.1.1 located, and what ISP runs it?
Is 185.220.101.45 a Tor exit node or a VPN?
Is mycompany.io available to register? Suggest 5 alternatives.
List all known subdomains of tesla.com.
Find recent typosquats of "paypal".
Check the SSL certificate for github.com.
How many credits do I have left on my account?
```

## The 28 tools

**WHOIS:** `liveWhoisLookup`, `bulkWhoisLookup`, `whoisHistory`, `reverseWhoisLookup`
**IP and ASN WHOIS:** `ipWhoisLookup`, `asnWhoisLookup`
**DNS:** `dnsLookup`, `bulkDnsLookup`, `dnsHistory`, `reverseDnsLookup`
**IP intelligence:** `ipGeolocation`, `bulkIpGeolocation`, `ipSecurity`, `bulkIpSecurity`
**Domain:** `domainAvailability`, `bulkDomainAvailability`, `subdomainLookup`, `domainDiscovery`, `subdomainTyposquatting`, `domainReputation`
**Contact and fraud:** `contactDetails`, `signupFraudCheck`
**Domain feeds:** `newlyRegisteredDomains`, `droppedDomains`
**Database status:** `databaseFileStatus`, `snapshotStatus`
**SSL:** `sslLookup`
**Account:** `apiKeyUsage` (costs nothing)

Each tool sends one request to the WhoisFreaks API and returns the answer.
Tools are read-only: they never create, change or delete anything on your
account or anywhere else. Bulk and feed tools may cost credits or need a data
subscription; see [credit usage](https://whoisfreaks.com/documentation/credit-usage).

## What the plugin sends and stores

- Queries go to `mcp.whoisfreaks.com`, then to the WhoisFreaks API. The only
  data sent is the target you ask about (a domain, IP address, ASN or
  certificate host), a sign-in token for your account, and standard request
  metadata. Your API key stays on the WhoisFreaks side and is never stored on
  your machine.
- Lookups use your account's API key and credits, the same as calling the API
  yourself.
- No conversation content, prompts, files or chat history are sent.
- The MCP server is stateless and does not store your queries. Your WhoisFreaks
  account records API usage and credit consumption, as it does for any API call.
- WHOIS records can contain personal data. Values that the registry redacts are
  returned as they are, never filled in.

## Troubleshooting

- **No tools after adding the plugin:** run `/mcp`, pick **whoisfreaks** and
  choose **Authenticate**. If the browser didn't open, copy the link Claude Code
  shows into your browser.
- **Asked to sign in again:** this happens after 30 days without use, and after
  you change your WhoisFreaks password or sign out of all devices. Run `/mcp`
  and authenticate again.
- **Disconnect:** run `/mcp`, pick **whoisfreaks** and clear its authentication,
  or remove the plugin.
- **"key invalid" or "credits used up":** check the account and credits at
  [billing.whoisfreaks.com](https://billing.whoisfreaks.com).
- **"no data found":** the domain, IP or ASN has no record in the selected
  dataset. For domain availability, try the base domain without a subdomain.
- **Unexpected result for a bulk tool:** bulk tools accept a limited number of
  items per call. Split the list and try again.

## Connect without the plugin

You can also add the hosted server directly and sign in the same way:

```bash
claude mcp add --transport http whoisfreaks https://mcp.whoisfreaks.com/oauth
```

On a machine with no browser, such as a CI job or a remote server, use an API
key from [billing.whoisfreaks.com](https://billing.whoisfreaks.com) instead:

```bash
claude mcp add --transport http whoisfreaks https://mcp.whoisfreaks.com/mcp \
  --header "X-API-Key: YOUR_API_KEY"
```

## Privacy, terms and support

- Privacy policy: https://whoisfreaks.com/privacy-policy
- Terms of service: https://whoisfreaks.com/terms
- Documentation: https://whoisfreaks.com/integrations/third-party/mcp-server
- Support: support@whoisfreaks.com and https://whoisfreaks.com/contact
- Server source: https://github.com/WhoisFreaks/whoisfreaks-mcp-server
