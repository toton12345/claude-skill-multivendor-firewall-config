# Multivendor Firewall Config — Claude Skill

A [Claude](https://claude.com) skill that writes, converts and reviews firewall configurations for five platforms:

- Fortinet FortiGate (FortiOS 7.x)
- Palo Alto Networks (PAN-OS 10.x/11.x)
- Cisco ASA 9.x
- Juniper SRX
- MikroTik RouterOS v7

It covers interfaces and zones, address and service objects, security policies, outbound PAT, port forwarding, site-to-site IPsec IKEv2 VPN, admin-access hardening, logging, NTP and SNMP. Every answer includes policy test commands and a rollback plan.

## What it does

- **Generate**: describe the flows in plain English, get paste-ready config.
- **Convert**: paste a Cisco ASA config, get the FortiGate, Palo Alto, SRX or MikroTik version.
- **VPN between vendors**: get both sides of a site-to-site tunnel and a table of values that must match.
- **Review**: paste a rulebase, get a list of problems (any-any rules, admin on WAN, RDP exposed, weak VPN crypto, shadowed rules, no logging, and more) and the fixed lines.

## Install

### Claude Code
```bash
git clone https://github.com/<your-username>/claude-skill-multivendor-firewall-config.git
cp -r claude-skill-multivendor-firewall-config/multivendor-firewall-config ~/.claude/skills/
```
Start a new Claude Code session. The skill loads when you ask for a firewall config.

### Claude.ai
Zip the `multivendor-firewall-config` folder. Upload it in **Settings → Capabilities → Skills**.

## Example prompts

```
FortiGate 60F: WAN port1 198.51.100.2/30 gw .1, LAN port2 192.168.1.0/24,
allow LAN web and DNS out with NAT, forward TCP 443 to 192.168.10.10 in DMZ.
```
```
Site-to-site VPN between Palo Alto (198.51.100.2, LAN 192.168.1.0/24)
and Cisco ASA (203.0.113.10, LAN 10.20.0.0/24), IKEv2.
```
```
Review this ASA config for security problems:
<paste config>
```

## Structure

```
multivendor-firewall-config/
├── SKILL.md                    # workflow, secure defaults, safety rules
├── references/
│   ├── concept-map.md          # feature mapping and common gotchas
│   ├── fortinet-fortios.md
│   ├── paloalto-panos.md
│   ├── cisco-asa.md
│   ├── juniper-srx.md
│   └── mikrotik-routeros.md
└── templates/
    └── requirements.yaml       # input checklist
```

## Disclaimer

Commands differ by model and software version. A firewall carries all site traffic: test generated config in a lab or a maintenance window, under your change process, before production. Replace every `<PLACEHOLDER>` with your own values, and use a random pre-shared key of at least 20 characters.

## License

MIT
