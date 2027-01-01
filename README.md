# Awesome-Web-URL-Filtering

## Top Web & URL Filtering Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Secure Web Gateways, DNS-Layer Filtering & Self-Hosted Content Controls*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Web & URL Filtering**. These tools control which websites users can reach—blocking malware domains, restricting distracting categories, and enforcing acceptable-use policies—by inspecting traffic at the DNS, network, or HTTP layer, either in the cloud or on self-hosted infrastructure.

**Examples** include Palo Alto Networks Advanced URL Filtering, Zscaler Internet Access, Cisco Umbrella, Cloudflare Gateway, Netskope, Fortinet FortiGuard, Forcepoint, Barracuda Web Security, Symantec Web Security, iboss, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the DNS-blocklist and proxy-filter layers**, though **AI-driven real-time URL categorization remains commercial**. **e2guardian** is a powerful open-source web content filter [citation:11]. **pfBlockerNG** on pfSense provides DNSBL filtering that intercepts queries before any connection is attempted—blocked domains resolve to a sinkhole IP and a block page is shown [citation:12]. **Privoxy** is a non-caching web proxy with advanced filtering capabilities for privacy and access control [citation:11]. **Squid** provides proxy-based filtering with browser configuration options [citation:13]. The gap versus SaaS is **real-time AI categorization of uncategorized URLs**—Zscaler analyzes uncategorized URLs in real time using AI/ML to assign categories [citation:2], while open-source tools rely on pre-built blocklists and manual allow/block rules.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Zscaler Internet Access (ZIA)](https://www.zscaler.com/)**  
  **AI/ML-powered URL categorization**—analyzes uncategorized URLs in real time based on dynamic content analysis and assigns categories, expanding coverage and accuracy beyond static lists [citation:2]. **Granular controls**: predefined categories (Business & Economy, AI/ML applications, Social Networking, Entertainment), custom categories based on URLs, IP addresses, keywords, IP ranges, and **top-level domains (TLDs)** [citation:2]. **Compliance**: aligns with CIPA regulations; identifies newly created and revived domains that pose higher security risk [citation:2]. **Response integration**: ZIA policies can be updated via Red Canary response actions—automated IOC blocking for URLs, domains, and IPs with bi-directional add/remove actions [citation:15]. **Best for**: enterprises needing real-time AI categorization with granular policy controls—accepting that it is a commercial SSE platform.

- **[Cloudflare Gateway](https://developers.cloudflare.com/cloudflare-one/traffic-policies/)**  
  **Secure Web Gateway built into Cloudflare One SASE**—inspects and filters traffic at **DNS, network (Layer 4), and HTTP (Layer 7)** layers [citation:1][citation:14]. **DNS policies**: block domains before connections are established—fastest and broadest policy type; use for blocking malicious domains and restricting content categories [citation:1]. **HTTP policies**: inspect full request content including URLs, headers, and files—requires installing a Cloudflare root certificate for HTTPS decryption; use for blocking specific URLs and catching threats hidden in allowed traffic [citation:1]. **Policy ordering**: Gateway evaluates DNS policies first, then network policies, then HTTP policies [citation:1]. **Best for**: teams wanting SWG integrated with Cloudflare's global network—accepting that HTTP inspection requires certificate deployment.

- **[Palo Alto Networks Advanced URL Filtering](https://www.paloaltonetworks.com/)**  
  **Cloud-based inline deep learning supplemented by ML models**—when Advanced URL Filtering receives suspicious HTTP response data from the firewall, it analyzes it through deep learning detectors for inline protection against evasive web attacks [citation:4]. **Detectors and analyzers**: automatically update as threat researchers improve detection logic—no administrator download required [citation:4]. **PAN-DB**: uses URL information from Unit 42, WildFire, passive DNS, telemetry, and Cyber Threat Alliance data; applies analyzers to determine category [citation:4]. **Caching**: firewall caches URL category info on management and data planes—management plane retains more URLs and communicates directly with PAN-DB; data plane receives info from management plane [citation:4]. **Category resolution priority**: custom URL categories → external dynamic lists (EDLs) → predefined URL categories [citation:4]. **Best for**: enterprises needing inline deep learning against evasive web attacks—accepting that full value requires PAN-DB cloud query and URL filtering license [citation:4].

- **[Netskope](https://www.netskope.com/)**  
  **SWG with granular URL list and custom category controls**—create URL lists via **exact match or regex**; create custom categories that include/exclude custom URL lists, predefined categories, or a mixture [citation:5]. **TLD filtering**: create a policy containing a category of URL lists to filter entire top-level domains (e.g., `.ru` or `.cn`) [citation:5]. **Best for**: organizations wanting regex-based URL filtering and custom category composition—accepting that it is an SSE platform.

- **[Fortinet FortiGuard Web Filtering](https://www.fortinet.com/)**  
  **Cloud-hosted web filtering database**—FortiGate queries FortiGuard cloud for URL category lookup; feature library is in the cloud, not local [citation:6]. **Default profiles**: `default` blocks adult and unsafe content while monitoring others; `monitor-all` monitors everything [citation:6]. **URL filter vs. WebFilter execution order**: if URL filter action is allow or monitor, WebFilter category filtering continues—if WebFilter denies, URL is still rejected; if URL filter action is deny, URL is rejected immediately; if URL filter action is exception, URL passes without WebFilter category filtering [citation:6]. **Best for**: Fortinet-centric organizations wanting cloud-based URL categorization—accepting that a license is required for FortiGuard feature library [citation:6].

- **[Forcepoint Web Security](https://www.forcepoint.com/)**  
  **SWG with inline DLP and real-time content inspection**—multiple content analysis engines scan full web page content, active scripts, web links, files, and executables in a single pass [citation:7]. **Advanced Classification Engine**: uses heuristic analysis, behavioral sandboxing, URL classification, and reputation analysis to detect novel malware [citation:7]. **Generative AI and cloud app controls**: policies down to URL directory level—allow code generation tools while blocking file upload functions, or restrict AI platforms entirely [citation:7]. **DLP integration**: inherits Forcepoint DLP policies across web and cloud app traffic with a single click [citation:7]. **Best for**: organizations needing inline DLP alongside URL filtering—accepting that full value requires Forcepoint Data Security Cloud.

- **[Barracuda Web Security](https://www.barracuda.com/)**  
  **URL filtering with local and cloud database options**—compares web traffic against a defined database and allows or denies access based on presence [citation:8]. **Actions**: blocked (site-by-site or category), allowed, attached to IT policies (logging), category-based allow/block [citation:8]. **Database location**: local for reduced latency on frequently visited sites, cloud for maintaining an updated catalog of all known sites, or both [citation:8]. **Automatic categorization**: uses machine learning and other techniques to categorize sites or flag for manual categorization [citation:8]. **Best for**: organizations wanting flexible local/cloud database deployment—accepting that it is a commercial web security platform.

- **[Symantec Web Security.cloud](https://www.symanteccloud.com/)**  
  **Cloud-delivered URL filtering with policy engine**—all web requests checked against URL categorization database and policy engine [citation:9]. **Policy dimensions**: category, content, user, time of day, URL, and file type [citation:9]. **Roaming user support**: extends protection and policy enforcement to employees accessing the internet from outside the corporate network [citation:9]. **Actions**: allow, allow and log, block, block and log [citation:9]. **Threat scanning**: web page requests retrieved by Symantec.cloud before delivery and scanned for known and emerging threats—Skeptic identifies new/converged malware; multiple signature engines identify known threats [citation:9]. **Best for**: organizations needing cloud-delivered URL filtering with roaming user coverage—accepting that it is a managed service.

- **[iboss](https://www.iboss.com/)**  
  **Resource policy types for granular URL control**—**Resource List** policies protect specific resources; **Category-Based** policies match destinations by category (leveraging iboss classification database of billions of websites); **URL-Based** policies match specific URLs or URL patterns including domains, subdomains, and URL paths [citation:10]. **Enterprise vs. non-enterprise owned**: category-based policies can only be created for non-enterprise owned resources; enterprise-owned resources require specific resource or URL policies [citation:10]. **Policy selection**: exactly one resource policy applies to any request—selected based on what is accessed and who requests access [citation:10]. **Best for**: organizations wanting granular policy types with enterprise/non-enterprise distinction—accepting that it is a commercial SASE platform.

## Open-Source GitHub Projects

- **[e2guardian](https://github.com/e2guardian/e2guardian)**  
  **Powerful open-source web content filter**—listed in curated privacy/security software collections as a powerful open-source web content filter [citation:11]. **Best for**: organizations wanting a self-hosted content filter with active development—accepting that it requires proxy configuration and maintenance.

- **[pfBlockerNG (pfSense package)](https://github.com/pfsense/pfSense-pkg-pfBlockerNG)**  
  **DNSBL filtering on pfSense**—intercepts DNS queries for blocked domains and returns a **sinkhole IP** (e.g., `10.10.10.1`) before any network connection is attempted—the browser tries the fake IP and gets a block page [citation:12]. **Why DNSBL is more powerful than firewall IP blocking**: stops the connection at the earliest possible point—the domain name lookup—before any traffic reaches the target [citation:12]. **Configuration**: set VIP address for sinkhole, port for internal web server, enable DNSBL whitelist to protect essential domains [citation:12]. **Update behavior**: adding a domain to the block list does not take effect immediately—requires CRON or "Force Update/Reload" [citation:12]. **Custom_List**: enter domains directly (e.g., `youtube.com`, `www.youtube.com`, `m.youtube.com`, `ytimg.com`, `googlevideo.com`, `youtu.be`) without needing a URL download [citation:12]. **Best for**: pfSense users wanting DNS-layer filtering before connections are established—accepting that it requires pfSense and manual list management.

- **[Privoxy](https://github.com/Privoxy/Privoxy)**  
  **Non-caching web proxy with advanced filtering capabilities**—enhances privacy, modifies web page data and HTTP headers, controls access, and removes ads and obnoxious internet junk [citation:11]. **Best for**: users wanting proxy-based filtering with privacy features—accepting that it is a proxy, not a full URL categorization engine.

- **[Squid](https://github.com/squid-cache/squid)**  
  **Web proxy cache with browser configuration support**—browsers can be configured manually, via PAC file, or via WPAD for automatic proxy detection [citation:13]. **Best for**: organizations wanting a mature proxy foundation for URL filtering—accepting that categorization rules must be supplied separately.

### Additional Strong Open-Source Options

- **DNSCrypt-proxy** — Flexible DNS proxy with support for DNSCrypt v2, DNS-over-HTTPS, and Anonymized DNSCrypt—allows advanced monitoring, filtering, caching, and client configuration [citation:11]. **Best for**: teams wanting encrypted DNS with filtering capabilities—accepting that it is a DNS proxy, not a full SWG.
- **AdGuard Home** — Open-source DNS provider specializing in blocking ads, trackers, and malicious domains—independently audited and does not keep logs [citation:11]. **Best for**: network-wide DNS filtering with privacy—accepting that it is DNS-layer only.
- **Unbound** — Validating, recursive, caching DNS resolver—fast and lean, incorporates modern features based on open standards [citation:11]. **Best for**: teams wanting a secure DNS foundation that can be combined with blocklists for filtering.
- **HaGeZi DNS Blocklists** — DNS blocklists blocking ads, trackers, telemetry, phishing, malware, scams, and unwanted domains—works for any region and with every common DNS server, ad blocker, or VPN [citation:11]. **Best for**: supplying blocklists to pfBlockerNG, AdGuard Home, or DNSCrypt-proxy.

**Frameworks for building custom systems**: For **DNS-layer filtering before connections are established**, **pfBlockerNG** on pfSense returns a sinkhole IP for blocked domains—stopping the connection at the earliest possible point [citation:12]. For **proxy-based content filtering**, **e2guardian** provides a powerful open-source web content filter [citation:11], while **Privoxy** adds privacy-focused header modification and ad removal [citation:11]. For **encrypted DNS with filtering**, **DNSCrypt-proxy** supports DNSCrypt v2, DoH, and Anonymized DNSCrypt [citation:11]. For **blocklist supply**, **HaGeZi DNS Blocklists** cover ads, trackers, malware, and phishing across any DNS server [citation:11]. **No open-source project matches Zscaler's AI/ML-powered real-time URL categorization** of uncategorized URLs [citation:2] or **Palo Alto's inline deep learning detectors** for evasive web attacks [citation:4]—those are commercial platform capabilities.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **DNS filtering vs. HTTP inspection are distinct layers**: **pfBlockerNG** and **AdGuard Home** filter at the **DNS layer**—blocking domains before connections are established [citation:12]. **Cloudflare Gateway** HTTP policies and **Forcepoint Web Security** inspect **full request content** including URLs, headers, and files—requiring TLS decryption for HTTPS [citation:1][citation:7]. **Zscaler** and **Palo Alto** add **AI/ML-based real-time categorization** of uncategorized URLs [citation:2][citation:4]. Choose based on whether you need fast domain blocking or deep content inspection.
- **Cloudflare Gateway policy ordering matters**: DNS policies are evaluated first, then network policies, then HTTP policies [citation:1]. For full threat protection, pair DNS policies (block known-bad domains) with HTTP policies (catch threats hidden in allowed traffic) [citation:1].
- **pfBlockerNG block list changes require a reload**: Adding a domain to the block list does not take effect immediately—requires CRON or "Force Update/Reload" [citation:12]. Entering a domain like `youtube.com` as a source URL causes pfBlockerNG to try to download HTML instead of a valid domain list—use Custom_List for direct domain entries [citation:12].
- **Fortinet URL filter vs. WebFilter execution order**: If URL filter action is allow or monitor, WebFilter category filtering continues—if WebFilter denies, URL is still rejected. If URL filter action is deny, URL is rejected immediately. If URL filter action is exception, URL passes without WebFilter category filtering [citation:6].
- **Palo Alto category resolution priority**: Custom URL categories → external dynamic lists (EDLs) → predefined URL categories [citation:4]. **PAN-DB queries require an active URL filtering license and internet connectivity**—without either, no PAN-DB queries are performed [citation:4].
- **Zscaler's AI/ML URL categorization runs in real time**: It analyzes uncategorized URLs based on dynamic content analysis—expanding coverage beyond static lists and identifying newly created or revived domains [citation:2]. **Compliance**: aligns with CIPA regulations for educational institutions [citation:2].

---

**Made for network security engineers, IT administrators, and platform teams evaluating web and URL filtering infrastructure.**  
Let's make URL filtering choices more open, layer-aware, and honestly scoped.
