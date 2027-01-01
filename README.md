<p align="center">
  <img src="assets/banner.svg" alt="Awesome Web &amp; URL Filtering — Secure Web Gateways, DNS Filtering &amp; Content Controls" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Web & URL Filtering

## 🌐 Top Web & URL Filtering, Secure Web Gateway (SWG) & DNS Filtering Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Secure Web Gateways, DNS-Layer Filtering & Self-Hosted Content Controls*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Web & URL Filtering**. These tools control which websites users can reach—blocking malware domains, restricting distracting categories, and enforcing acceptable-use policies—by inspecting traffic at the DNS, network, or HTTP layer, either in the cloud or on self-hosted infrastructure.

**Examples** include Palo Alto Networks Advanced URL Filtering, Zscaler Internet Access, Cisco Umbrella, Cloudflare Gateway, Netskope, Fortinet FortiGuard, Forcepoint, Barracuda Web Security, Symantec Web Security, iboss, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the DNS-blocklist and proxy-filter layers**, though **AI-driven real-time URL categorization remains commercial**. **e2guardian** is a powerful open-source web content filter [citation:11]. **pfBlockerNG** on pfSense provides DNSBL filtering that intercepts queries before any connection is attempted—blocked domains resolve to a sinkhole IP and a block page is shown [citation:12]. **Privoxy** is a non-caching web proxy with advanced filtering capabilities for privacy and access control [citation:11]. **Squid** provides proxy-based filtering with browser configuration options [citation:13]. The gap versus SaaS is **real-time AI categorization of uncategorized URLs**—Zscaler analyzes uncategorized URLs in real time using AI/ML to assign categories [citation:2], while open-source tools rely on pre-built blocklists and manual allow/block rules.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📋 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global web filtering and Secure Web Gateway (SWG) market is valued at roughly **$5.2B–$7.0B** for core web filtering (growing at **12%–15% CAGR**) and **$10B–$20B** for broader cloud SWG/SASE platforms (growing at **17%–23% CAGR**). The sector is **moderately fragmented at the enterprise tier**—led by large cybersecurity platforms like Palo Alto Networks, Fortinet, Zscaler, and Cloudflare—while **DNS-layer and proxy-based open-source tools** remain vibrant for self-hosted and privacy-focused deployments.

## ☁️ SaaS/Hosted Platforms

| Platform | Key Capabilities | Best For | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[Symantec Web Security.cloud](https://www.symanteccloud.com/)** | Cloud-delivered URL filtering with policy engine (category, user, time, file type), roaming user support, and Skeptic threat scanning | Organizations needing cloud-delivered URL filtering with roaming user coverage | `~$4/user/mo` (billed annually) | Enterprise PoC via partner (no self-serve trial) | `$106.5B rev` (Broadcom) |
| **[Palo Alto Networks Advanced URL Filtering](https://www.paloaltonetworks.com/)** | Cloud-based inline deep learning + ML detectors, PAN-DB telemetry, custom/EDL/predefined category priority | Enterprises needing inline deep learning against evasive web attacks | `~$10/user/mo` (via Cloud NGFW/Prisma) | 30-day free trial (Cloud NGFW / VM-Series) | `$11.48B rev` |
| **[Fortinet FortiGuard Web Filtering](https://www.fortinet.com/)** | Cloud-hosted URL categorization database with `default` / `monitor-all` profiles and ordered URL/WebFilter execution | Fortinet-centric organizations wanting cloud-based URL categorization | `$8/user/mo` (FortiSASE) / appliance bundle | Free FortiGate-VM evaluation license | `$6.8B rev` |
| **[Zscaler Internet Access (ZIA)](https://www.zscaler.com/)** | AI/ML-powered real-time URL categorization, custom TLD/IP/keyword categories, CIPA compliance, Red Canary IOC response integration | Enterprises needing real-time AI categorization with granular SSE policy controls | `$8/user/mo` (billed annually) | Guided PoC via sales (no self-serve trial) | `$3.35B rev` |
| **[Cloudflare Gateway](https://developers.cloudflare.com/cloudflare-one/traffic-policies/)** | SASE SWG inspecting DNS, network (L4), and HTTP (L7) layers with ordered policy evaluation | Teams wanting SWG integrated with Cloudflare's global network | `$7/user/mo` | Free forever up to 50 users, 3 DNS locations, 24h logs | `$2.17B rev` |
| **[Netskope](https://www.netskope.com/)** | SWG with exact-match & regex URL lists, custom category composition, and TLD filtering | Organizations wanting regex-based URL filtering and custom category composition | `$4/user/mo` (base SWG+CASB, annual) | Guided PoC via sales / partner | `$709M rev` |
| **[Barracuda Web Security](https://www.barracuda.com/)** | Local and cloud URL database options, ML-assisted categorization, and site/category allow/block policies | Organizations wanting flexible local/cloud database deployment | `$2/user/mo` (volume-tiered) | 14–30 day free trial (virtual/cloud) | `$500M+ rev` |
| **[Forcepoint Web Security](https://www.forcepoint.com/)** | Single-pass SWG with inline DLP, Advanced Classification Engine, and URL-directory-level GenAI controls | Organizations needing inline DLP alongside URL filtering | `$4.50/user/mo` (billed annually) | Free trial & guided demo via request | `$400M–$680M est. rev` |
| **[iboss](https://www.iboss.com/)** | Resource List, Category-Based, and URL-Based policies with enterprise vs. non-enterprise resource distinction | Organizations wanting granular policy types with enterprise/non-enterprise distinction | `$10/user/mo` (billed annually) | 30-day PoC evaluation via sales | `$30M–$95M est. rev` |

## 🔓 Open-Source GitHub Projects

- **[Pi-hole](https://github.com/pi-hole/pi-hole)** [![GitHub stars](https://img.shields.io/github/stars/pi-hole/pi-hole?style=social&color=white)](https://github.com/pi-hole/pi-hole/stargazers)  
  **Network-wide DNS sinkhole**—blocks ads, trackers, and malicious domains at the DNS layer for every device on a network without client-side software. **Best for**: self-hosted network-wide DNS filtering with a mature web dashboard and community blocklist ecosystem.

- **[AdGuard Home](https://github.com/AdguardTeam/AdGuardHome)** [![GitHub stars](https://img.shields.io/github/stars/AdguardTeam/AdGuardHome?style=social&color=white)](https://github.com/AdguardTeam/AdGuardHome/stargazers)  
  **Open-source DNS provider specializing in blocking ads, trackers, and malicious domains**—independently audited and does not keep logs [citation:11]. **Best for**: network-wide DNS filtering with privacy and per-client parental/service controls—accepting that it is DNS-layer only.

- **[HaGeZi DNS Blocklists](https://github.com/hagezi/dns-blocklists)** [![GitHub stars](https://img.shields.io/github/stars/hagezi/dns-blocklists?style=social&color=white)](https://github.com/hagezi/dns-blocklists/stargazers)  
  **Curated DNS blocklists**—blocks ads, trackers, telemetry, phishing, malware, scams, and unwanted domains across any region and every common DNS server, ad blocker, or VPN [citation:11]. **Best for**: supplying high-signal blocklists to Pi-hole, pfBlockerNG, AdGuard Home, or DNSCrypt-proxy.

- **[DNSCrypt-proxy](https://github.com/DNSCrypt/dnscrypt-proxy)** [![GitHub stars](https://img.shields.io/github/stars/DNSCrypt/dnscrypt-proxy?style=social&color=white)](https://github.com/DNSCrypt/dnscrypt-proxy/stargazers)  
  **Flexible DNS proxy with support for DNSCrypt v2, DNS-over-HTTPS, and Anonymized DNSCrypt**—allows advanced monitoring, filtering, caching, and client configuration [citation:11]. **Best for**: teams wanting encrypted DNS with filtering capabilities—accepting that it is a DNS proxy, not a full SWG.

- **[Unbound](https://github.com/NLnetLabs/unbound)** [![GitHub stars](https://img.shields.io/github/stars/NLnetLabs/unbound?style=social&color=white)](https://github.com/NLnetLabs/unbound/stargazers)  
  **Validating, recursive, caching DNS resolver**—fast and lean, incorporates modern features based on open standards [citation:11]. **Best for**: teams wanting a secure DNS foundation that can be combined with blocklists for filtering.

- **[Squid](https://github.com/squid-cache/squid)** [![GitHub stars](https://img.shields.io/github/stars/squid-cache/squid?style=social&color=white)](https://github.com/squid-cache/squid/stargazers)  
  **Web proxy cache with browser configuration support**—browsers can be configured manually, via PAC file, or via WPAD for automatic proxy detection [citation:13]. **Best for**: organizations wanting a mature proxy foundation for URL filtering—accepting that categorization rules must be supplied separately.

- **[e2guardian](https://github.com/e2guardian/e2guardian)** [![GitHub stars](https://img.shields.io/github/stars/e2guardian/e2guardian?style=social&color=white)](https://github.com/e2guardian/e2guardian/stargazers)  
  **Powerful open-source web content filter**—listed in curated privacy/security software collections as a powerful open-source web content filter [citation:11]. **Best for**: organizations wanting a self-hosted content filter with active development—accepting that it requires proxy configuration and maintenance.

- **[pfBlockerNG (pfSense package)](https://github.com/pfsense/pfSense-pkg-pfBlockerNG)** [![GitHub stars](https://img.shields.io/github/stars/pfsense/pfSense-pkg-pfBlockerNG?style=social&color=white)](https://github.com/pfsense/pfSense-pkg-pfBlockerNG/stargazers)  
  **DNSBL filtering on pfSense**—intercepts DNS queries for blocked domains and returns a **sinkhole IP** (e.g., `10.10.10.1`) before any network connection is attempted [citation:12]. **Best for**: pfSense users wanting DNS-layer filtering before connections are established—accepting that it requires pfSense and manual list management.

- **[Privoxy](https://www.privoxy.org/)**  
  **Non-caching web proxy with advanced filtering capabilities**—enhances privacy, modifies web page data and HTTP headers, controls access, and removes ads and obnoxious internet junk [citation:11]. **Best for**: users wanting proxy-based filtering with privacy features—accepting that it is a proxy, not a full URL categorization engine.

**Frameworks for building custom systems**: For **DNS-layer filtering before connections are established**, **pfBlockerNG** on pfSense returns a sinkhole IP for blocked domains—stopping the connection at the earliest possible point [citation:12]. For **proxy-based content filtering**, **e2guardian** provides a powerful open-source web content filter [citation:11], while **Privoxy** adds privacy-focused header modification and ad removal [citation:11]. For **encrypted DNS with filtering**, **DNSCrypt-proxy** supports DNSCrypt v2, DoH, and Anonymized DNSCrypt [citation:11]. For **blocklist supply**, **HaGeZi DNS Blocklists** cover ads, trackers, malware, and phishing across any DNS server [citation:11]. **No open-source project matches Zscaler's AI/ML-powered real-time URL categorization** of uncategorized URLs [citation:2] or **Palo Alto's inline deep learning detectors** for evasive web attacks [citation:4]—those are commercial platform capabilities.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **DNS filtering vs. HTTP inspection are distinct layers**: **pfBlockerNG** and **AdGuard Home** filter at the **DNS layer**—blocking domains before connections are established [citation:12]. **Cloudflare Gateway** HTTP policies and **Forcepoint Web Security** inspect **full request content** including URLs, headers, and files—requiring TLS decryption for HTTPS [citation:1][citation:7]. **Zscaler** and **Palo Alto** add **AI/ML-based real-time categorization** of uncategorized URLs [citation:2][citation:4]. Choose based on whether you need fast domain blocking or deep content inspection.
- **Cloudflare Gateway policy ordering matters**: DNS policies are evaluated first, then network policies, then HTTP policies [citation:1]. For full threat protection, pair DNS policies (block known-bad domains) with HTTP policies (catch threats hidden in allowed traffic) [citation:1].
- **pfBlockerNG block list changes require a reload**: Adding a domain to the block list does not take effect immediately—requires CRON or "Force Update/Reload" [citation:12]. Entering a domain like `youtube.com` as a source URL causes pfBlockerNG to try to download HTML instead of a valid domain list—use Custom_List for direct domain entries [citation:12].
- **Fortinet URL filter vs. WebFilter execution order**: If URL filter action is allow or monitor, WebFilter category filtering continues—if WebFilter denies, URL is still rejected. If URL filter action is deny, URL is rejected immediately. If URL filter action is exception, URL passes without WebFilter category filtering [citation:6].
- **Palo Alto category resolution priority**: Custom URL categories → external dynamic lists (EDLs) → predefined URL categories [citation:4]. **PAN-DB queries require an active URL filtering license and internet connectivity**—without either, no PAN-DB queries are performed [citation:4].
- **Zscaler's AI/ML URL categorization runs in real time**: It analyzes uncategorized URLs based on dynamic content analysis—expanding coverage beyond static lists and identifying newly created or revived domains [citation:2]. **Compliance**: aligns with CIPA regulations for educational institutions [citation:2].

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Web-URL-Filtering&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Web-URL-Filtering&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Web & URL Filtering**! If this curated guide helped you evaluate Secure Web Gateways, DNS-layer filters, or self-hosted content controls, please **star, fork, and share** the repository with your team.

[![Buy Me A Coffee / Sponsor](https://img.shields.io/badge/Sponsor-ishandutta2007-ea4aaa?style=for-the-badge&logo=github-sponsors&logoColor=white)](https://github.com/sponsors/ishandutta2007)

---

**Made for network security engineers, IT administrators, and platform teams evaluating web and URL filtering infrastructure.**  
Let's make URL filtering choices more open, layer-aware, and honestly scoped.
