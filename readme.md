#### Blocked IP Addresses: 385775
#### Blocked IP Ranges: 2117

# IP Blocklists

This repository contains curated IP blocklists designed to help block known malicious actors while minimizing disruption to normal internet use.

The goal is to block harmful traffic without interfering with privacy tools such as VPNs and Tor. The blocklists also incorporate IPs detected by a local IPS and honeypot setup.

Lists are regularly updated, aiming to be simple, reliable, and avoid overblocking.

The IP addresses are split into [lists](https://github.com/gazpitchy92/ip-blocklist/tree/main/list) and [ranges](https://github.com/gazpitchy92/ip-blocklist/tree/main/range) for easy use.

A list formatted for Adguard/UBlock is also available [here](https://github.com/gazpitchy92/ip-blocklist/blob/main/list/ublock_adguard_blacklist.txt). 

# IPtables

A bash script for automating the blocklists into IPtables, using ipset, is available [here](https://github.com/gazpitchy92/ip-blocklist/blob/main/iptables.sh).

This script downloads the current list and range from this repo, splits them into ipset groups of 20000, and adds them as DROP rules for iptables.

### Dependencies

- iptables
- ipset

**Arch:**

```bash
sudo pacman -S iptables ipset
```

**Debian/Ubuntu:**

```bash
sudo apt install iptables ipset
```

## Blocklist Sources

| Source Name | URL |
|---|---|
| DShield | https://raw.githubusercontent.com/firehol/blocklist-ipsets/refs/heads/master/dshield.netset |
| Emerging Threats - Known | https://opendbl.net/lists/etknown.list |
| Emerging Threats - Brute Force | https://opendbl.net/lists/bruteforce.list |
| Blocklist.de - All | https://opendbl.net/lists/blocklistde-all.list |
| Ipsum Threat List | https://opendbl.net/lists/ipsum.list |
| CI Army | https://raw.githubusercontent.com/firehol/blocklist-ipsets/refs/heads/master/ciarmy.ipset |
| Malc0de | https://raw.githubusercontent.com/firehol/blocklist-ipsets/refs/heads/master/iblocklist_malc0de.netset |
| FireHOL Level 2 | https://raw.githubusercontent.com/firehol/blocklist-ipsets/refs/heads/master/firehol_level2.netset |
| FireHOL Level 3 | https://raw.githubusercontent.com/firehol/blocklist-ipsets/refs/heads/master/firehol_level3.netset |
| BotScout | https://raw.githubusercontent.com/firehol/blocklist-ipsets/refs/heads/master/botscout.ipset |
| CINS Bad Guys | https://cinsscore.com/list/ci-badguys.txt |
| Romain Marcoux 40k | https://raw.githubusercontent.com/romainmarcoux/malicious-outgoing-ip/refs/heads/main/full-outgoing-ip-40k.txt |
| AlienVault Reputation | http://reputation.alienvault.com/reputation.data |
| BBcan177 Gist | https://gist.githubusercontent.com/BBcan177/bf29d47ea04391cb3eb0/raw/ |
| Hancitor IPs | https://raw.githubusercontent.com/LinuxTracker/Blocklists/master/HancitorIPs.txt |
| ShadowWhisperer - Scanners | https://raw.githubusercontent.com/ShadowWhisperer/IPs/refs/heads/master/Lists/Scanners |
| ShadowWhisperer - Threats | https://raw.githubusercontent.com/ShadowWhisperer/IPs/refs/heads/master/Lists/Threats |
| ShadowWhisperer - Probes | https://raw.githubusercontent.com/ShadowWhisperer/IPs/refs/heads/master/Lists/Probes |
| Ipsum Level 3 | https://raw.githubusercontent.com/stamparm/ipsum/refs/heads/master/levels/3.txt |
| Binary Defense | https://www.binarydefense.com/banlist.txt |
| BruteforceBlocker | https://raw.githubusercontent.com/firehol/blocklist-ipsets/refs/heads/master/bruteforceblocker.ipset |
| Cruzit Web Attacks | https://raw.githubusercontent.com/firehol/blocklist-ipsets/refs/heads/master/iblocklist_cruzit_web_attacks.netset |
| Rulez Bruteforce | https://danger.rulez.sk/projects/bruteforceblocker/blist.php |
| Emerging Threats - Compromised IPs | https://rules.emergingthreats.net/blockrules/compromised-ips.txt |
| GreenSnow | https://blocklist.greensnow.co/greensnow.txt |
| FireHOL Cybercrime | https://iplists.firehol.org/files/cybercrime.ipset |
| Feodo Tracker | https://feodotracker.abuse.ch/downloads/ipblocklist_aggressive.txt |
| Botvrij | http://www.botvrij.eu/data/ioclist.ip-dst.raw |
| Naunter BT Blocklist | https://raw.githubusercontent.com/Naunter/BT_BlockLists/refs/heads/master/list_1.txt |
| Spamhaus DROP | https://www.spamhaus.org/drop/drop.txt |
| Interserver | https://sigs.interserver.net/ip.txt |
| Emerging Threats - FW Rules | https://rules.emergingthreats.net/fwrules/emerging-Block-IPs.txt |
| VXVault | https://iplists.firehol.org/files/vxvault.ipset |
| FireHOL Webclient | https://iplists.firehol.org/files/firehol_webclient.netset |
| CleanTalk (7d) | https://iplists.firehol.org/files/cleantalk_7d.ipset |
| FireHOL MyIP | https://iplists.firehol.org/files/myip.ipset |
| CrowdSec SSH Brute Force | https://raw.githubusercontent.com/Y3ll0w/CrowdSec-CAPI-Decisions/refs/heads/main/ssh-bf.json.txt |
| Avidan Sternberg Abusive IPs | https://raw.githubusercontent.com/avidansternberg/project-blocklist/refs/heads/master/ip_lists/abusive-ips.v4.csv |
| Project Honeypot | http://www.projecthoneypot.org/list_of_ips.php?rss=1 |
| Ipsum Level 4 | https://raw.githubusercontent.com/stamparm/ipsum/refs/heads/master/levels/4.txt |
| Pallebone StrictBlock | https://raw.githubusercontent.com/pallebone/StrictBlockPAllebone/master/BlockIP.txt |
| Neblink Known Scanners | https://www.neblink.net/blocklist/KnownScanners.txt |
| Blocklist.de - Last 12 Hours | https://api.blocklist.de/getlast.php?time=43200 |
| SANS ISC Blocklist | https://isc.sans.edu/block.txt |
| MattyRoberts.io Threatlist | https://www.mattyroberts.io/api/threatlist/latest |
| ShadowServer - Scanning Addresses | https://raw.githubusercontent.com/NoahVail/BadIPs/refs/heads/main/shadowserver.txt |
| ShadowServer - Network Ranges | https://raw.githubusercontent.com/NoahVail/BadIPs/refs/heads/main/ShadowServer24s |
| Q-Feeds | The latest 50k IP addresses from the community API. |
| Shodan | DNS-resolved IP addresses from Shodan domains, including census, scanners, API and infrastructure endpoints. |
| Censys | Static CIDR blocks: `162.142.125.0/24`, `167.94.138.0/24`, `167.94.145.0/24`, `167.94.146.0/24`, `167.248.133.0/24`, `199.45.154.0/24`, `199.45.155.0/24`, `206.168.34.0/24` |

## Whitelist Sources

| Source Name | URL |
|---|---|
| Tor Exit Nodes | https://raw.githubusercontent.com/pomerium/torbulkexitlist/refs/heads/main/torbulkexitlist.json |
| AirVPN | https://raw.githubusercontent.com/Zomboided/service.vpn.manager.providers/refs/heads/master/AirVPN/LOCATIONS%20IP%20Addresses.txt |
| IANA Multicast Addresses | https://www.iana.org/assignments/multicast-addresses/multicast-addresses.txt |
| Cloudflare | https://www.cloudflare.com/ips-v4/ |
| Cloudflare CDN Ranges | https://kaeferjaeger.gay/cdn-ranges/cloudflare.txt |
| Fastly | https://api.fastly.com/public-ip-list |
| Fastly CDN Ranges | https://kaeferjaeger.gay/cdn-ranges/fastly.txt |
| VPN Database | https://ipapi.is/data/VPN-Database-Sample.csv |
| Google | https://raw.githubusercontent.com/AnTheMaker/GoodBots/main/iplists/googlebot.ips |
| Googlebot IP Ranges | https://raw.githubusercontent.com/lord-alfred/ipranges/main/googlebot/ipv4.txt |
| Amazon AWS | https://raw.githubusercontent.com/lord-alfred/ipranges/main/amazon/ipv4.txt |
| CloudFront CDN Ranges | https://kaeferjaeger.gay/cdn-ranges/cloudfront.txt |
| ShadowWhisperer - VPN | https://raw.githubusercontent.com/ShadowWhisperer/IPs/refs/heads/master/Other/Tunnel |
| Tor Filter | https://raw.githubusercontent.com/7c/torfilter/refs/heads/main/lists/txt/torfilter-12h-flat.txt |
| FireHOL Onion Routers | https://iplists.firehol.org/files/iblocklist_onion_router.netset |
| FireHOL Tor Exit Nodes | https://iplists.firehol.org/files/tor_exits_30d.ipset |
| Check Point Tor Nodes | https://secureupdates.checkpoint.com/IP-list/TOR.txt |
| Syncthing Relays | https://relays.syncthing.net/endpoint |
| Mozilla Top 500 | https://moz.com/top-500/download/?table=top500Domains |
| Quad9 Top 500 | https://raw.githubusercontent.com/Quad9DNS/quad9-domains-top500/refs/heads/main/top500-latest.json |
| Goodness Pi-hole Whitelist | https://raw.githubusercontent.com/GoodnessJSON/PiHole-Whitelist/master/lists/whitelist.txt |
| Arch Linux Mirrors | https://archlinux.org/mirrorlist/ |
| Google DNS | DNS-resolved Google services and Googlebot IP ranges. |
| Steam / Valve | DNS-resolved Valve and Steam domains. |
| Bitwarden | DNS-resolved Bitwarden services and domains. |
| Ente | DNS-resolved Ente services and domains. |
| Ubuntu | DNS-resolved Ubuntu services and domains. |
| Arch Linux / CachyOS | DNS-resolved Arch Linux, AUR, CachyOS and Flathub services and mirrors. |
| Claude / Anthropic | DNS-resolved Claude and Anthropic services, including associated infrastructure. |
| Shodan / Censys / LeakIX | DNS-resolved scanner service domains. |
| ShadowServer | DNS-resolved ShadowServer domains. |
| BitTorrent Trackers | DNS-resolved public BitTorrent tracker domains. |
| Lutris | Lutris-related GitHub Pages IP ranges. |

