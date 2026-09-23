 # DNS: Simple Explanation

DNS (Domain Name System) translates human-friendly domain names into IP addresses that computers use.

For example, when you visit `www.example.com`:

1. Your device checks its local DNS cache.
2. If the address is not cached, it asks a DNS resolver (usually provided by your ISP or network).
3. The resolver finds the correct DNS server for `example.com`.
4. The DNS server returns the website's IP address.
5. Your browser connects to that IP address and loads the website.

In short:

```text
Domain name → DNS lookup → IP address → Website
```

Common DNS records include:

- `A`: Maps a domain to an IPv4 address.
- `AAAA`: Maps a domain to an IPv6 address.
- `CNAME`: Creates an alias for another domain.
- `MX`: Specifies mail servers for a domain.
