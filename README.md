![Awesome B2B & B2C Secure Connectivity Banner](assets/banner.svg)

# Awesome B2B & B2C Secure Connectivity

<p>
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

## Top Zero-Trust Network Access (ZTNA), SASE & Identity-Aware Proxy Ecosystem

**Curated List of Enterprise SaaS Platforms & Open-Source GitHub Projects**  
*Focused on Zero-Trust Network Access (ZTNA), Clientless B2B Partner & B2C Customer Application Access, Identity-Aware Proxies (IAP), and Federated WireGuard Overlay Networks*  
**Last updated: January 2027**

This repository tracks the leading **SaaS platforms** and **open-source projects** for **B2B and B2C Secure Connectivity**. Modern engineering and security teams use these solutions to replace legacy site-to-site VPNs, DMZ bastions, and exposed firewalls with Zero-Trust Network Access (ZTNA), identity-aware reverse proxies, clientless browser-based partner portals, and encrypted mesh overlays—enabling third-party contractors, B2B supply-chain partners, and B2C customers to securely access private applications without network-level lateral exposure.



**Examples** include Zscaler B2B/B2C Secure Connectivity, Cloudflare Zero Trust, Tailscale, Twingate, Palo Alto Prisma Access, Okta, Auth0, Cato Networks, Netskope, and Akamai Enterprise Application Access (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, identity-aware proxies (IAP), zero-trust mesh overlays, WireGuard-based partner networks, and clientless web bastions — ideal for network security architects, IAM engineers, DevSecOps teams, and platform builders.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)



## 📊 Sector Overview & Market Dynamics

The global Zero-Trust Network Access (ZTNA) and Secure Access Service Edge (SASE) market for B2B/B2C secure connectivity is valued at approximately **$15B–$20B+ annually** and growing rapidly as enterprises replace legacy VPNs. The sector is **moderately fragmented**, with large enterprise SASE/IAM incumbents (Palo Alto Networks, Zscaler, Okta, Cloudflare) competing alongside agile, developer-focused mesh and ZTNA specialists (Tailscale, Twingate) and a thriving open-source ecosystem.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Palo Alto Networks Prisma Access](https://paloaltonetworks.com)** | Cloud-delivered SASE and ZTNA 2.0 platform providing continuous trust verification, clientless B2B partner access, and deep Layer-7 threat inspection. | Starts at ~$110/user/yr (quote-based) | 30-day evaluation via partner/cloud marketplace promos | $11.48B annual revenue (FY26) |
| **[Akamai Enterprise Application Access (EAA)](https://akamai.com)** | Cloud-based identity-aware proxy and ZTNA solution granting external partners and users least-privilege browser access to internal applications without network exposure. | Quote-based enterprise licensing | Limited-duration vetted evaluation trial via sales | $4.45B est. annual revenue (FY26) |
| **[Zscaler B2B/B2C Secure Connectivity](https://zscaler.com)** | Cloud-native Zero-Trust Exchange delivering agentless, browser-based B2B partner and B2C customer access to private applications with micro-segmentation and zero attack-surface exposure. | Starts at ~$140/user/yr (50-user min) | Guided PoC / sandbox evaluation via sales | $3.35B annual revenue (FY26) |
| **[Okta (Workforce Identity Cloud)](https://okta.com)** | Enterprise identity platform providing B2B multi-tenant organization federation, B2C Customer Identity (CIAM), Adaptive MFA, and centralized SSO across external portals. | Starts at $6/user/mo ($1,500/yr min) | 30-day free trial (10 MAU on Integrator Free Plan) | $2.92B annual revenue (FY26) |
| **[Auth0 (Okta Customer Identity)](https://auth0.com)** | Developer-centric B2C and B2B identity platform offering branded Universal Login, B2B Organizations, enterprise SAML/OIDC federation, and fine-grained authorization. | Starts at $35/mo (B2C) or $150/mo (B2B) | Up to 25,000 MAUs free forever, 5 Organizations, 1 Enterprise Connection | $2.92B annual revenue (Okta parent, FY26) |
| **[Cloudflare Zero Trust](https://cloudflare.com)** | Global edge ZTNA and identity-aware proxy platform securing B2B contractor and B2C user access to internal web, SSH, RDP, and SaaS applications without inbound firewall ports. | Starts at $7/user/mo (Pay-as-you-go) | Up to 50 users free forever, 3 locations, 24h logs | $2.73B TTM revenue (2026) |
| **[Netskope Private Access (NPA)](https://netskope.com)** | Cloud-native ZTNA service delivering zero-trust application-level connectivity for remote employees, B2B contractors, and third-party partners with inline DLP. | Quote-based per user/yr | 14-day guided hands-on lab trial via sales | $709M annual revenue (FY26) |
| **[Cato Networks (Cato SASE Cloud)](https://catonetworks.com)** | Converged SASE platform offering both client-based and clientless browser-based ZTNA for third-party B2B vendors alongside global backbone optimization. | Quote-based per user & site bandwidth | Guided SASE/ZTNA free trial environment via sales | $350M+ ARR ($4.8B valuation) |
| **[Tailscale](https://tailscale.com)** | WireGuard-based zero-config mesh VPN and ZTNA platform enabling cross-organization B2B node sharing, granular ACLs, Tailscale Funnel, and SSO-enforced private access. | Starts at $8/user/mo (Standard) | Up to 6 users (non-commercial), 50 tagged resources, 3 ACL groups | $80M est. ARR ($1.5B valuation) |
| **[Twingate](https://twingate.com)** | Modern cloud ZTNA solution replacing corporate and partner VPNs with identity-first, split-tunnel access to private cloud and on-premises resources. | Starts at $5/user/mo (Teams, billed annually) | Up to 5 users free forever (Starter), limited connectors | $27M est. ARR ($135M–$190M valuation) |



## 🔓 Open-Source GitHub Projects

- **[frp (Fast Reverse Proxy)](https://github.com/fatedier/frp)** [![GitHub stars](https://img.shields.io/github/stars/fatedier/frp?style=social&color=white)](https://github.com/fatedier/frp/stargazers)  
  High-performance open-source reverse proxy supporting TCP, UDP, HTTP, HTTPS, and STCP secret-peer-to-peer tunneling to securely expose internal services behind NAT/firewalls.

- **[Headscale](https://github.com/juanfont/headscale)** [![GitHub stars](https://img.shields.io/github/stars/juanfont/headscale?style=social&color=white)](https://github.com/juanfont/headscale/stargazers)  
  Self-hosted, open-source implementation of the Tailscale control server enabling organizations to run private multi-user and multi-namespace WireGuard mesh networks.

- **[Tailscale (OSS Client)](https://github.com/tailscale/tailscale)** [![GitHub stars](https://img.shields.io/github/stars/tailscale/tailscale?style=social&color=white)](https://github.com/tailscale/tailscale/stargazers)  
  Open-source WireGuard-based mesh VPN client and node agent powering zero-config peer-to-peer encrypted connectivity and cross-organization node sharing.

- **[Keycloak](https://github.com/keycloak/keycloak)** [![GitHub stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)  
  CNCF open-source Identity and Access Management (IAM) server supporting B2B multi-realm/organization SAML/OIDC identity brokering, B2C social login, and Passkeys/WebAuthn.

- **[NetBird](https://github.com/netbirdio/netbird)** [![GitHub stars](https://img.shields.io/github/stars/netbirdio/netbird?style=social&color=white)](https://github.com/netbirdio/netbird/stargazers)  
  Open-source WireGuard-based zero-trust overlay network combining automated NAT traversal, SSO/IdP integration, granular peer ACLs, and cross-organization access management.

- **[Authelia](https://github.com/authelia/authelia)** [![GitHub stars](https://img.shields.io/github/stars/authelia/authelia?style=social&color=white)](https://github.com/authelia/authelia/stargazers)  
  Lightweight, self-hosted authentication and authorization server providing OpenID Connect 1.0, WebAuthn/2FA, and granular forward-auth access rules for Traefik, Nginx, and Caddy.

- **[authentik](https://github.com/goauthentik/authentik)** [![GitHub stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social&color=white)](https://github.com/goauthentik/authentik/stargazers)  
  Open-source Identity Provider (IdP) and reverse-proxy outpost supporting SAML, OAuth2/OIDC, LDAP, and SCIM for unified B2B/B2C application access.

- **[Pangolin](https://github.com/fosrl/pangolin)** [![GitHub stars](https://img.shields.io/github/stars/fosrl/pangolin?style=social&color=white)](https://github.com/fosrl/pangolin/stargazers)  
  Self-hosted tunneled reverse proxy and identity-aware gateway (built on WireGuard and Traefik) providing Cloudflare Tunnel-like secure external access to private applications.

- **[Teleport](https://github.com/gravitational/teleport)** [![GitHub stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers)  
  Open-source infrastructure identity and zero-trust access platform providing certificate-based SSH, Kubernetes, database, and internal web app access for internal and B2B partner engineers.

- **[Nebula (Defined Networking)](https://github.com/slackhq/nebula)** [![GitHub stars](https://img.shields.io/github/stars/slackhq/nebula?style=social&color=white)](https://github.com/slackhq/nebula/stargazers)  
  Scalable open-source overlay networking tool built at Slack using Noise Protocol cryptography and mutual certificate authentication for encrypted cross-site connectivity.

- **[Cloudflare `cloudflared` (Argo Tunnel Client)](https://github.com/cloudflare/cloudflared)** [![GitHub stars](https://img.shields.io/github/stars/cloudflare/cloudflared?style=social&color=white)](https://github.com/cloudflare/cloudflared/stargazers)  
  Open-source tunneling daemon establishing outbound-only encrypted connections from private infrastructure to edge proxies without exposing public IP addresses.

- **[rathole](https://github.com/rapiz1/rathole)** [![GitHub stars](https://img.shields.io/github/stars/rapiz1/rathole?style=social&color=white)](https://github.com/rapiz1/rathole/stargazers)  
  Lightweight, high-throughput, Noise-encrypted open-source reverse proxy written in Rust for securely exposing local/private services across NAT boundaries.

- **[Firezone](https://github.com/firezone/firezone)** [![GitHub stars](https://img.shields.io/github/stars/firezone/firezone?style=social&color=white)](https://github.com/firezone/firezone/stargazers)  
  Open-source, WireGuard-based zero-trust access platform offering policy-driven resource routing, OIDC/SAML SSO integration, and split-tunnel client connectivity.

- **[Innernet](https://github.com/tonarino/innernet)** [![GitHub stars](https://img.shields.io/github/stars/tonarino/innernet?style=social&color=white)](https://github.com/tonarino/innernet/stargazers)  
  Private, self-hosted network system built on WireGuard featuring CIDR-based access control lists and clean peer management for distributed teams and partners.

- **[Pomerium](https://github.com/pomerium/pomerium)** [![GitHub stars](https://img.shields.io/github/stars/pomerium/pomerium?style=social&color=white)](https://github.com/pomerium/pomerium/stargazers)  
  Open-source identity-aware access proxy enforcing continuous OIDC authentication, device posture checks, and context-aware authorization for clientless B2B/B2C web and TCP access.

- **[OpenZiti](https://github.com/openziti/ziti)** [![GitHub stars](https://img.shields.io/github/stars/openziti/ziti?style=social&color=white)](https://github.com/openziti/ziti/stargazers)  
  Programmable open-source zero-trust networking platform embedding identity-first routing, mTLS, and micro-segmentation directly into applications and edge routers with zero open inbound ports.

- **[Ory Oathkeeper](https://github.com/ory/oathkeeper)** [![GitHub stars](https://img.shields.io/github/stars/ory/oathkeeper?style=social&color=white)](https://github.com/ory/oathkeeper/stargazers)  
  Cloud-native open-source Identity and Access Proxy (IAP) that authenticates, authorizes, and translates external B2B/B2C requests into signed internal JWTs.

- **[Apache Guacamole](https://github.com/apache/guacamole-client)** [![GitHub stars](https://img.shields.io/github/stars/apache/guacamole-client?style=social&color=white)](https://github.com/apache/guacamole-client/stargazers)  
  Clientless open-source remote desktop gateway supporting RDP, VNC, and SSH directly over HTML5 browsers—ideal for isolated B2B vendor and contractor access.

### 🛠️ Additional Strong Open-Source Options

- **[Traefik Proxy](https://github.com/traefik/traefik)** [![GitHub stars](https://img.shields.io/github/stars/traefik/traefik?style=social&color=white)](https://github.com/traefik/traefik/stargazers) for a cloud-native edge router supporting automatic mTLS, Let's Encrypt, and ForwardAuth middleware integration.
- **[ZITADEL](https://github.com/zitadel/zitadel)** [![GitHub stars](https://img.shields.io/github/stars/zitadel/zitadel?style=social&color=white)](https://github.com/zitadel/zitadel/stargazers) for a cloud-native open-source B2B/B2C identity platform featuring self-service multi-tenant organizations and federated SSO.
- **[oauth2-proxy](https://github.com/oauth2-proxy/oauth2-proxy)** [![GitHub stars](https://img.shields.io/github/stars/oauth2-proxy/oauth2-proxy?style=social&color=white)](https://github.com/oauth2-proxy/oauth2-proxy/stargazers) for a lightweight reverse proxy providing OIDC/OAuth2 authentication in front of internal web dashboards and B2B portals.
- **[BoringTun (Cloudflare)](https://github.com/cloudflare/boringtun)** [![GitHub stars](https://img.shields.io/github/stars/cloudflare/boringtun?style=social&color=white)](https://github.com/cloudflare/boringtun/stargazers) for a high-speed user-space implementation of the WireGuard protocol written in Rust.
- **[WireGuard](https://github.com/WireGuard/wireguard-tools)** [![GitHub stars](https://img.shields.io/github/stars/WireGuard/wireguard-tools?style=social&color=white)](https://github.com/WireGuard/wireguard-tools/stargazers) for the fast, modern, audited kernel-level VPN protocol underpinning modern zero-trust mesh networks.



**Frameworks for building custom systems**: Combine **Keycloak** or **ZITADEL** (B2B/B2C federated identity & multi-tenancy) with **Pomerium** or **Pangolin** (clientless identity-aware reverse proxy), **NetBird** or **OpenZiti** (zero-trust mesh overlay), and **Apache Guacamole** (isolated browser-based vendor sessions) for an end-to-end open-source B2B/B2C secure connectivity stack.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- B2B and B2C secure connectivity architectures must enforce strict tenant isolation, short-lived cryptographic sessions, phishing-resistant MFA (WebAuthn), and outbound-only tunnel connectors so internal networks remain dark to the public internet.

- Self-hosted open-source solutions require proper TLS certificate automation, rate limiting/DDoS protection at the edge, and continuous access audit logging.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-B2B-B2C-Secure-Connectivity&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-B2B-B2C-Secure-Connectivity&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome B2B & B2C Secure Connectivity**! If you found this curated list helpful, please consider **starring, forking, and sharing** the repository with your network.

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---
