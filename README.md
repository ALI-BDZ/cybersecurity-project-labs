# Cybersecurity Course Labs: Firewalls, VPN and IDS

Markdown guides and presentation slides I wrote or co-wrote during first-year master's coursework in cybersecurity. The guides are lab setup notes for Linux firewalls, Snort IDS, OpenVPN and pfSense. They are reference notes, not production hardening guides.

## Contents

### Firewalls

| File | Topic |
|------|-------|
| [IPTables Firewall Guide](firewalls-iptables-ufw/iptables-firewall-guide.md) | Resetting rules, default policies, loopback and SSH rules, common filter rules |
| [UFW Firewall Guide](firewalls-iptables-ufw/ufw-firewall-guide.md) | Enabling UFW, default policies, allow and deny rules, status checks |

### Intrusion detection

| File | Topic |
|------|-------|
| [Snort IDS Setup Guide](snort-ids/snort-ids-guide.md) | Installing Snort, basic configuration, local rules for ICMP, SSH attempts and port scans |
| [Snort Presentation](snort-ids/snort-presentation.pptx) | Slides on what Snort captures and how rules match traffic |

### VPN and remote access

| File | Topic |
|------|-------|
| [OpenVPN Commands](openvpn/openvpn-commands.md) | Server setup with Easy-RSA, OpenVPN server configuration and client connection steps |
| [OpenVPN Presentation](openvpn/openvpn-presentation.pdf) | Slides on OpenVPN and private internet communication, co-authored with Tabbech Zineeddine |
| [pfSense Installation and Configuration Guide](pfsense-config/pfsense-installation-guide.md) | Installing pfSense in VMware, interface and virtual network setup, rules and services |

### Mobile forensics

| File | Topic |
|------|-------|
| [MobSF Presentation](mobsf-mobile-forensics/mobsf-presentation.pdf) | Slides on static and dynamic analysis of suspicious mobile apps, co-authored with Zineeddine Tabbech |

## How to read the guides

Each guide walks through a lab exercise in order: prerequisites, installation, configuration, commands and verification. Commands assume a Linux shell with `sudo` access and a disposable virtual machine. Replace example interface names, IP addresses and subnets with values from your own lab.

The presentations are the slides submitted with the corresponding coursework sessions. The guides do not cover Cisco ASA, Nessus, OpenVAS or Suricata.

## Cleanup note

This repository originally included a set of PDF handouts, classmate presentations and a Windows forensics answer key uploaded alongside the notes. I removed those third-party files and kept only guides and slides I wrote or co-authored. The unrelated vendor PDFs are no longer in the current tree.

## License

MIT. See `LICENSE`.
