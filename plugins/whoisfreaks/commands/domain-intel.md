---
description: Build a WhoisFreaks intelligence report on a domain, IP address, or ASN
---

Build a short intelligence report with the WhoisFreaks tools on the target the
user gave. The target is at the end of this prompt. Call only the tools that fit
what the target is.

- Domain: liveWhoisLookup for ownership, registrar, dates and name servers;
  dnsLookup with all record types (A, AAAA, MX, NS, TXT, SOA); sslLookup for the
  certificate issuer and expiry; domainReputation for a risk verdict; and
  subdomainLookup when attack surface matters.
- IP address: ipWhoisLookup, ipGeolocation, ipSecurity for VPN, proxy, Tor and
  bot signals, and reverseDnsLookup.
- ASN, such as AS15169: asnWhoisLookup.
- Brand protection: domainDiscovery and subdomainTyposquatting for lookalike
  domains.

Then summarize who owns it, the infrastructure behind it, security and trust
signals, and anything notable or suspicious. If it is unclear whether the target
is a domain, an IP address or an ASN, ask before any lookup, because each lookup
uses WhoisFreaks credits.
