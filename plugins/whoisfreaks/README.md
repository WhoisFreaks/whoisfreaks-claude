# WhoisFreaks for Claude

Domain, DNS, IP, SSL and threat-intelligence lookups for Claude, powered by the
[WhoisFreaks API](https://whoisfreaks.com). The plugin adds 28 read-only tools
for ownership, DNS, IP, certificate and domain-risk questions, and a
domain-intel command that builds a one-shot report on a domain, IP address or
ASN. It connects to the hosted WhoisFreaks MCP server, so there is nothing to
build, run or host.

## Signing in

The plugin works with your WhoisFreaks account. There is no API key to copy or
paste.

After you install it, WhoisFreaks shows up as needing sign-in. In Claude Code,
open the list of MCP servers, choose **whoisfreaks** and authenticate. Your
browser opens the WhoisFreaks sign-in page, where you can also create a free
account. Allow the connection, go back to Claude, and the 28 tools are ready.

Claude keeps you signed in. You sign in again after 30 days without use, or
after you change your WhoisFreaks password or sign out of all devices.

A free account includes trial credits. Bulk tools and data feeds may need a paid
plan or a data subscription.

In claude.ai, Claude Desktop and Cowork, WhoisFreaks is also in the Connectors
directory, where you connect it and sign in the same way.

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
account or anywhere else. Bulk and feed tools may cost more credits or need a
data subscription; see [credit usage](https://whoisfreaks.com/documentation/credit-usage).

## What the plugin sends and stores

- Queries go to the hosted WhoisFreaks MCP server, then to the WhoisFreaks API.
  The only data sent is the target you ask about (a domain, IP address, ASN or
  certificate host), a sign-in token for your account, and standard request
  metadata. Your API key stays on the WhoisFreaks side and is never stored on
  your machine.
- Lookups use your account's credits, the same as calling the API yourself.
- No conversation content, prompts, files or chat history are sent.
- The MCP server is stateless and does not store your queries. Your WhoisFreaks
  account records API usage and credit consumption, as it does for any API call.
- WHOIS records can contain personal data. Values that the registry redacts are
  returned as they are, never filled in.

## Troubleshooting

- **No tools after installing:** WhoisFreaks still needs sign-in. Open the list
  of MCP servers in Claude Code, choose **whoisfreaks** and authenticate.
- **Asked to sign in again:** this happens after 30 days without use, and after
  you change your WhoisFreaks password or sign out of all devices.
- **Disconnect:** clear the WhoisFreaks sign-in in the list of MCP servers, or
  remove the plugin. Signing out of all devices in your WhoisFreaks account
  disconnects every app at once.
- **"credits used up":** ask Claude how many credits you have left (that check
  costs nothing), then top up or change your plan in your WhoisFreaks account.
- **"no data found":** the domain, IP or ASN has no record in the selected
  dataset. For domain availability, try the base domain without a subdomain.
- **Unexpected result for a bulk tool:** bulk tools accept a limited number of
  items per call. Split the list and try again.

## Privacy, terms and support

- Documentation: https://whoisfreaks.com/integrations/third-party/claude
- Privacy policy: https://whoisfreaks.com/connectors-privacy-policy
- Terms of service: https://whoisfreaks.com/terms
- Support: support@whoisfreaks.com and https://whoisfreaks.com/contact
- Server source: https://github.com/WhoisFreaks/whoisfreaks-mcp-server
