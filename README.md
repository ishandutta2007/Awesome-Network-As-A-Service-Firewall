# Awesome-Network-As-A-Service-Firewall

# Top Network-as-a-Service Firewall Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Cloud-Delivered NGFW, Egress Filtering & Self-Hosted Firewall Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Network-as-a-Service Firewalls**. These tools enforce network security policy from the cloud or from a self-hosted appliance—filtering egress traffic, inspecting encrypted sessions, and applying identity-aware rules without shipping dedicated hardware to every site.

**Examples** include Cloudflare Magic Firewall, Palo Alto Cloud NGFW, Zscaler Cloud Firewall, Cato Networks, Fortinet FortiGate Cloud, Check Point CloudGuard, Cisco Secure Firewall, AWS Network Firewall, Azure Firewall, Aviatrix, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the self-hosted firewall and egress-control layers**, though the tools solve different problems. **pfSense** and **OPNsense** are the established open-source firewall distributions—pfSense offers packet filtering, NAT, DPI, IDPS, and multi-WAN support. **neuwerk** is a cloud-native egress firewall that enforces DNS-based allow/deny policies at the network level without changing applications. **Aegis** takes an identity-based micro-segmentation approach—dynamically opening ephemeral network paths only after user authentication. **ModSecurity** and **Coraza** dominate open-source WAF, but those are application-layer tools, not network firewalls. The gap versus SaaS is **global PoP distribution and managed scale**—Cloudflare Magic Firewall runs on 330+ anycast edges, while self-hosted firewalls run on hardware you provision and maintain.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Magic Firewall](https://www.cloudflare.com/)**  
  Cloud-delivered network firewall running on Cloudflare's global anycast network—enforces egress and ingress policies at the edge without hardware. Integrated with Cloudflare One for SASE convergence.

- **[Palo Alto Cloud NGFW](https://www.paloaltonetworks.com/)**  
  Cloud-native next-generation firewall with threat prevention, URL filtering, and TLS inspection. Managed through Panorama or Strata Cloud Manager.

- **[Zscaler Cloud Firewall](https://www.zscaler.com/)**  
  Cloud firewall within Zscaler's Zero Trust Exchange—enforces policy for internet-bound traffic from users and branches without backhauling to a data center.

- **[Cato Networks](https://www.catonetworks.com/)**  
  Converged SASE platform with cloud firewall, SD-WAN, and ZTNA on a global private backbone. Single-pass inspection and one policy engine.

- **[Fortinet FortiGate Cloud](https://www.fortinet.com/)**  
  Cloud-managed FortiGate firewalls—centralized management, SD-WAN, and security services across branches and data centers.

- **[Check Point CloudGuard](https://www.checkpoint.com/)**  
  Cloud network security with firewall, threat prevention, and posture management across public clouds and hybrid environments.

- **[Cisco Secure Firewall](https://www.cisco.com/)**  
  Enterprise firewall portfolio with cloud-delivered management (Firepower Management Center), threat intelligence, and SD-WAN integration.

- **[AWS Network Firewall](https://aws.amazon.com/network-firewall/)**  
  Managed network firewall for VPCs—stateful inspection, intrusion prevention, and domain-based egress filtering. Integrated with AWS Firewall Manager for centralized policy.

- **[Azure Firewall](https://azure.microsoft.com/en-us/products/azure-firewall/)**  
  Cloud-native firewall for Azure VNets—threat intelligence filtering, TLS inspection, and centralized policy via Firewall Manager.

- **[Aviatrix](https://aviatrix.com/)**  
  Cloud networking platform with distributed firewall capabilities—enforces security policies across multi-cloud transit and egress.

## Open-Source GitHub Projects

- **[pfSense](https://github.com/pfsense/pfsense)**  
  **Free, open-source FreeBSD-based firewall and router distribution** managed through a web interface. **Features**: packet filtering, NAT mapping, DPI, IDPS, multi-WAN support with redundancy and load balancing. **Scale**: one of the two open-source tools in a 36-tool network firewall comparison. **Best for**: organizations wanting a full-featured, proven open-source firewall distribution with granular traffic control.

- **[OPNsense](https://github.com/opnsense/opfense)**  
  **Open-source FreeBSD-based firewall** with a modern web interface, frequent releases, and plugin ecosystem. **Zenarmor** is an NGFW extension plugin for OPNsense providing DPI, application control, and TLS inspection. **Best for**: teams wanting a pfSense alternative with a more active release cadence and NGFW plugin extensibility.

- **[neuwerk](https://github.com/neuwerk/neuwerk)**  
  **Cloud-native network egress firewall** (Go, v1.6.10)—runs as central infrastructure at the network level to provide strong isolation without changing existing applications. **Policy model**: dynamic, **DNS-based firewall** to allow/deny egress traffic—define hostnames (`github.com`, `dev.*.acme-inc.com`), CIDRs, or individual IPs with port and protocol rules. **Service discovery**: Kubernetes provider with namespace/pod label selectors; policies applied per entity. **Best for**: teams wanting egress control by hostname/DNS without application changes—accepting it is early-stage with a TODO roadmap.

- **[Aegis](https://github.com/pushkar-gr/Aegis)**  
  **Distributed Zero Trust firewall using eBPF/XDP**—enforces **identity-based micro-segmentation** with a "Default Drop" posture. **Architecture**: Go Control Plane (gRPC, SQLite, OIDC/OAuth2) + Rust Edge Agent (libbpf-rs, Tokio) + C eBPF XDP kernel hook. **How it works**: users authenticate via web portal, click to activate a service; Agent updates kernel eBPF maps to allow traffic **only from that user's IP to that service**; rules auto-revoke after **60 seconds of inactivity**. **Best for**: critical infrastructure micro-segmentation—databases, SSH jump hosts, internal dashboards—replacing static IP whitelists with ephemeral identity-based access.

- **[ModSecurity](https://github.com/owasp-modsecurity/ModSecurity)**  
  **Open-source WAF engine** (Apache 2.0) supporting Apache, Nginx, and IIS. **ModSecurity 3.0.17** released September 2026 with fixes for HTML entity decoding, XML body processing, and multipart filenames. **OWASP CRS**: community-maintained Core Rule Set covering SQLi, XSS, LFI, RCE, HTTP Request Smuggling, and SSRF. **Critical caveat**: Linux distribution packages lag upstream—Debian 12 ships 2.9.7 while upstream is 2.9.15. **Best for**: organizations wanting the most deployed open-source WAF with full rule customization—accepting operational overhead for updates and false-positive tuning.

- **[Coraza](https://github.com/corazawaf/coraza)**  
  **OWASP Go-based WAF library** (Apache 2.0, 2,356+ stars) compatible with ModSecurity SecLang rules. **Release cadence**: Coraza 3.8.0 and 3.8.1 released in October 2026—active maintenance. **Connectors**: Caddy middleware (`coraza-caddy`), HAProxy SPOE wrapper (`coraza-spoa`), and Go library integration. **Best for**: Go-centric teams wanting a ModSecurity-compatible WAF engine with faster release cadence than ModSecurity's distribution packages.

### Additional Strong Open-Source Options

- **BunkerWeb** — Open-source, cloud-native WAF based on Nginx (AGPL v3, 11,341+ stars)—secure by default with HTTPS enforcement, OWASP CRS, and anti-DDoS. **Best for**: teams wanting a WAF that works out of the box without extensive manual configuration.
- **SafeLine** — Self-hosted WAF and reverse proxy (Go, 14,516+ stars) protecting web apps from attacks and exploits. **Best for**: teams wanting a self-hosted WAF with a reverse proxy included.
- **NethSecurity** — Open-source network firewall for Linux and self-hosted systems—highest-placed free plan in a 36-tool comparison. **Best for**: organizations wanting a Linux-based firewall with a free plan.
- **IPFire** — Open-source Linux firewall with VPN support. **Best for**: small networks needing a simple Linux firewall with VPN.

**Frameworks for building custom systems**: For a **full-featured self-hosted NGFW with IDPS and multi-WAN**, **pfSense** or **OPNsense** provide packet filtering, NAT, DPI, and IDPS—with Zenarmor adding NGFW plugin capabilities. For **DNS-based egress control without application changes**, **neuwerk** enforces hostname policies at the network level. For **identity-based micro-segmentation with eBPF/XDP**, **Aegis** dynamically opens ephemeral paths only after authentication. For **application-layer WAF**, **ModSecurity** and **Coraza** enforce OWASP CRS rules—Coraza offers faster releases and Go integration. **No open-source project matches Cloudflare Magic Firewall's global anycast edge** or **Zscaler's cloud-delivered zero trust exchange**—those are commercial network infrastructure.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Network firewalls vs. WAF are distinct**: pfSense, OPNsense, neuwerk, and Aegis are **network firewalls**—they filter packets at the network layer . ModSecurity, Coraza, and BunkerWeb are **Web Application Firewalls**—they inspect HTTP requests at the application layer. These solve different problems and are often combined.
- **Open-source network firewalls run on your hardware**: pfSense and OPNsense are FreeBSD-based distributions you install on your own appliance or VM. neuwerk runs as central infrastructure on your network. Aegis runs a Control Plane and Edge Agents on your gateways. None provide Cloudflare's global anycast PoP network.
- **ModSecurity distribution packages lag upstream**: Debian 12 ships ModSecurity 2.9.7 while upstream is 2.9.15—several security updates behind. Verify your package source or build from upstream if you rely on ModSecurity.
- **neuwerk is early-stage**: Its README lists a substantial TODO roadmap including glob hostnames, BPF map reconstruction, config lifecycle management, and metrics. Evaluate maturity before production adoption.
- **Aegis auto-revokes rules after 60 seconds of inactivity**: This is a security feature—stale permissions are closed automatically—but it means active sessions must maintain activity or re-authenticate.

---

**Made for network security engineers, platform teams, and architects evaluating cloud-delivered and self-hosted firewall infrastructure.**  
Let's make firewall choices more open, layer-aware, and honestly scoped.
