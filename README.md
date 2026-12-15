# SYN-IP-BlockList

IP addresses that we observed scanning our systems, collected from our own logs. Use it to block or flag scanner traffic at the firewall, WAF or proxy.

## File

`block.txt` has one entry per line, either a single IP or a CIDR range. Plain text, no comments, ready to import.

```
2.57.122.129
5.172.194.87
86.54.25.0/24
```

Currently 87 entries: 84 single IPs and 3 /24 ranges.

## Using the list

- **Firewall or ipset:** load `block.txt` as a deny set.
- **nginx / WAF:** convert entries to deny rules or an IP list.
- **Raw URL:** `https://raw.githubusercontent.com/sroel0fs/SYN-IP-BlockList/refs/heads/main/block.txt`

Example, load into ipset:

```
ipset create scanners hash:net -exist
curl -s https://raw.githubusercontent.com/sroel0fs/SYN-IP-BlockList/refs/heads/main/block.txt | xargs -n1 ipset add scanners -exist
```

Test in log-only mode before enforcing.

## Caveats

- The list reflects our traffic only. Absence from it does not mean an IP is safe.
- IPs get reassigned and shared (cloud, NAT, VPN). The /24 ranges can catch innocent neighbors. Review entries periodically and remove stale ones.
- Do not add legitimate monitoring or partner IPs. Keep a separate allowlist for those.

## Contributing

1. Open a pull request that adds the IP or range to `block.txt`, one per line, sorted numerically.
2. Say in the PR description where and when you saw it.
3. Do not include credentials, customer data or raw log lines.

To request removal of an entry, open an issue with the IP and the reason.

## License

[CC0 1.0 Universal](LICENSE). To the extent possible under law, the contributors have waived all copyright and related rights to this list.
