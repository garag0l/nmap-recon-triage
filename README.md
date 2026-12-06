# Nmap Recon Triage

**Hand Claude your Nmap XML and get back the plan a pentester would write on a whiteboard: what the scan already proves, which service to attack first, and the exact next commands.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Works with Claude Code](https://img.shields.io/badge/works%20with-Claude%20Code-d97757)](https://claude.com/claude-code)
[![Works with Claude.app](https://img.shields.io/badge/works%20with-Claude.app-d97757)](https://claude.ai)
[![GitHub stars](https://img.shields.io/github/stars/garag0l/nmap-recon-triage?style=flat)](https://github.com/garag0l/nmap-recon-triage/stargazers)

A Claude skill that turns a finished Nmap scan into a ranked recon plan. It reads one or more `-oX` XML files, pulls out the weaknesses the scan already shows, and ranks every open service best-first with the next enumeration commands already filled in for that host and port. The parser is bundled, standard-library-only Python, and it sends nothing on the wire.

## What it does

You ran the scan. Now there are 40 open ports across a dozen hosts and pages of script output. This skill reads the XML and gives you two lists per host: the **findings** the scan itself proves (each with the line of NSE output behind it), and the **attack surface** ranked by what is worth attacking next, with ready-to-paste commands. Claude then writes a "start here" list, the per-host plan, and the gaps in your scan.

## Example

Run the bundled parser on the committed [`examples/sample_scan.xml`](examples/sample_scan.xml) (a synthetic Windows Server 2008 R2 lab host) and this is the real output:

![demo](docs/demo.svg)

Anonymous FTP with a writable directory, SNMP readable with the default community, and an `ms17-010` VULNERABLE verdict all land at the top as HIGH findings. SMB jumps to the front of the attack surface because the host-level `ms17-010` result promotes it, and every command already has the host and port in it. The `searchsploit` lines only appear where Nmap identified a product and version.

## Install

The skill lives at the repository root, so a clone drops straight into your skills directory.

### Claude Code

Personal (all projects):

```bash
git clone https://github.com/garag0l/nmap-recon-triage.git ~/.claude/skills/nmap-recon-triage
```

Or per project, from inside the project:

```bash
git clone https://github.com/garag0l/nmap-recon-triage.git .claude/skills/nmap-recon-triage
```

Start a new session and the skill is picked up from its description the next time you share an Nmap scan.

### Claude.app and Claude Desktop

Download this repository as a ZIP (**Code → Download ZIP**), unzip it, and upload the folder as a skill under **Settings → Capabilities → Skills**.

### Any other agent that supports skills

The skill is the open Agent Skills format: a folder with a `SKILL.md`, a per-service reference and a plain Python script. Copy the folder into that agent's skills directory.

## Usage

Run the scan with XML output and default scripts, then hand Claude the file:

```bash
nmap -sV -sC -p- -oA full <target>
sudo nmap -sU --top-ports 50 -sV -sC -oA udp <target>
```

Then just ask:

```
Here's my nmap scan: full.xml
```

Claude reads the XML, runs the bundled parser, and writes the plan. You can pass TCP and UDP scans (or several subnets) together. `-sC` is what feeds the findings section, so include it.

You can also run the parser on its own:

```bash
python3 scripts/nmap_triage.py full.xml udp.xml
python3 scripts/nmap_triage.py full.xml --host 10.10.10.5
python3 scripts/nmap_triage.py full.xml --json
```

It needs only Python 3 from the standard library. It reads files and prints; it never sends a packet.

## What it finds

The findings list is built only from what the scan proves in NSE script output, each with the evidence line attached:

- Anonymous FTP, and writable FTP directories
- SMB signing off or not required, SMBv1, guest access, anonymous shares
- Any NSE result marked VULNERABLE or LIKELY VULNERABLE, with its CVE, such as `ms17-010`
- Redis, Memcached and MongoDB answering without authentication
- SNMP readable with the default community
- Cleartext Telnet, SSLv2, known default TLS keys, expired certificates, directory listings, `PUT`/`DELETE`

Ports with a high finding go to the top of the attack surface, then SMB, LDAP and Kerberos, then databases, remote access and web, then the rest. Each port gets the next commands using netexec, smbclient, enum4linux-ng, ldapsearch, feroxbuster, redis-cli, snmpwalk and the matching NSE scripts, and a `searchsploit` line when Nmap identified a version.

## How it's tested

Tested on three real scans, including a full scan of the Dionaea honeypot and a lab with anonymous FTP, open Redis, Samba without required signing and SNMP "public". It finds every known issue in those scans, and it does not flag MongoDB just because it answered a handshake. Every NSE script it suggests is checked against Nmap's script database. The example above is reproducible from the committed sample: run `python3 scripts/nmap_triage.py examples/sample_scan.xml`.

An NSE "VULNERABLE" line is the script's verdict, not a confirmed exploit, and `vulners` CVE lists come from the version string. The skill treats both as leads to verify, not findings, and version detection can be wrong (Samba often reports `4.6.2` for any 4.x).

## Authorized use only

This is for networks and lab machines you are authorized to test, such as OSCP, PNPT and HTB-style boxes and internal pentests with permission. The parser only reads files. The commands it fills in are live enumeration commands; run them only against hosts you have permission to test.

## Contributing

Issues and pull requests are welcome: new services to rank, more findings from NSE output, and real scans that expose a gap. Keep the parser standard-library-only and offline.

## License

[MIT](LICENSE). By [Murat Bekgi](https://muratbekgi.com).

If this skill saves you time, a star helps other people find it.
