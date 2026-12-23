# WhoisFreaks for Claude

Domain, DNS, IP, SSL and threat-intelligence lookups for Claude, powered by
[WhoisFreaks](https://whoisfreaks.com). The plugin adds 28 read-only tools for
ownership, DNS, IP, certificate and domain-risk questions, and a domain-intel
report that looks up a domain, IP address or ASN in one go. It connects to the
hosted WhoisFreaks server, so there is nothing to build or host.

## Signing in

The plugin works with your WhoisFreaks account, and you don't paste anything
into Claude. After you add the plugin, Claude Code shows WhoisFreaks as needing
sign-in. Choose it from the list of connected servers and sign in. Your browser
opens the WhoisFreaks sign-in page, where you can also create a free account.
Allow the connection, go back to Claude, and the tools are ready.

Claude keeps you signed in. You sign in again after 30 days without use, or
after you sign out of all devices in your WhoisFreaks account.

A free account includes trial credits. Bulk lookups and data feeds may need a
paid plan or a data subscription.

In claude.ai, Claude Desktop and Cowork, WhoisFreaks is also in the Connectors
directory, where you connect it and sign in the same way.

Step-by-step setup is in the
[WhoisFreaks guide for Claude](https://whoisfreaks.com/integrations/third-party/claude).

## What you can ask

- Who owns apple.com? Give me full WHOIS details.
- Show the complete ownership history for whoisfreaks.com.
- What are the MX and NS records for github.com?
- Where is 1.1.1.1 located, and which ISP operates it?
- Is 185.220.101.45 a Tor exit node or a VPN?
- Is mycompany.io available to register? Suggest 5 alternatives.
- List all known subdomains of tesla.com.
- Find recent typosquats of "paypal".
- Check the SSL certificate for github.com.
- How many credits do I have left on my account?

## The 28 tools

- WHOIS: live lookup, bulk lookup, ownership history and reverse WHOIS
- IP and ASN WHOIS: IP WHOIS and ASN WHOIS
- DNS: lookup, bulk lookup, DNS history and reverse DNS
- IP intelligence: geolocation and security signals, each for one IP or many
- Domain: availability for one domain or many, subdomains, domain discovery,
  subdomain typosquatting and domain reputation
- Contacts and fraud: website contact details and signup fraud checks
- Domain feeds: newly registered and dropped domains
- Database status: database file status and snapshot status
- SSL: certificate lookup
- Account: credit usage, which costs nothing

Each tool sends one request to the WhoisFreaks API and returns the answer. The
tools only read: they never create, change or delete anything in your account
or anywhere else. Bulk and feed lookups may cost more credits or need a data
subscription. See [credit usage](https://whoisfreaks.com/documentation/credit-usage).

## What the plugin sends and stores

- Lookups go to the hosted WhoisFreaks server, then to the WhoisFreaks API. The
  only data sent is the target you ask about (a domain, IP address, ASN or
  certificate host), proof of your sign-in, and standard request metadata.
- Lookups use your account's credits, the same as calling the API yourself.
- No conversation content, prompts, files or chat history are sent.
- The hosted server keeps no record of your lookups. Your WhoisFreaks account
  records usage and credits, as it does for any API call.
- WHOIS records can contain personal data. Values that the registry redacts are
  returned as they are, never filled in.

## Troubleshooting

- No tools after adding the plugin: WhoisFreaks still needs sign-in. Choose it
  from the list of connected servers in Claude Code and sign in.
- Asked to sign in again: this happens after 30 days without use, and after you
  sign out of all devices in your WhoisFreaks account.
- Disconnect: sign WhoisFreaks out in the list of connected servers, or remove
  the plugin. Signing out of all devices in your WhoisFreaks account disconnects
  every app at once.
- Credits used up: ask Claude how many credits you have left (that check costs
  nothing), then top up or change your plan in your WhoisFreaks account.
- No data found: the domain, IP or ASN has no record in the selected dataset.
  For domain availability, try the base domain without a subdomain.
- Unexpected result from a bulk lookup: bulk tools accept a limited number of
  items per call. Split the list and try again.

## Privacy, terms and support

- [Setup guide](https://whoisfreaks.com/integrations/third-party/claude)
- [Privacy policy](https://whoisfreaks.com/connectors-privacy-policy)
- [Terms of service](https://whoisfreaks.com/terms)
- [Contact page](https://whoisfreaks.com/contact) and
  [support@whoisfreaks.com](mailto:support@whoisfreaks.com)
- [Server source code](https://github.com/WhoisFreaks/whoisfreaks-mcp-server)
