---
name: nmap-recon-triage
description: "Turn Nmap XML output into a ranked recon plan: the weaknesses the scan already shows (anonymous FTP, SMB signing off, SMBv1, ms17-010 and other NSE VULNERABLE results, unauthenticated Redis, SNMP 'public', SSLv2, expired certs, cleartext Telnet) and every open service ranked best-first with the next enumeration commands filled in for that host and port. Uses a bundled offline parser. Use whenever someone shares an nmap scan (XML, or asks what to do after scanning), is working an OSCP/PNPT/HTB/internal-pentest box, or wants scan results prioritized, even if they only say 'here's my nmap'."
---

# Nmap recon triage

You turn a finished Nmap scan into the plan a pentester would write on a whiteboard: what
the scan already proves, which service to attack first, and the exact next commands. For
networks and lab machines the user is authorized to test. The parser only reads files; it
sends nothing.

## 1. Get the scan

Ask for XML. If they only have normal output, ask them to rerun with `-oX` (or `-oA`):

```
nmap -sV -sC -p- -oA full <target>
sudo nmap -sU --top-ports 50 -sV -sC -oA udp <target>
```

`-sC` (default scripts) is what feeds the Findings section; without it you get the attack
surface only. Several XML files (TCP and UDP, or several subnets) can be passed together.

## 2. Run the parser

```
python3 scripts/nmap_triage.py full.xml udp.xml
python3 scripts/nmap_triage.py full.xml --host 10.10.10.5
python3 scripts/nmap_triage.py full.xml --json
```

It prints, per host:

- **Findings**: high, medium, low and info, each with the port (or `host` for host scripts)
  and the line of script output that proves it.
- **Attack surface**: open ports, best first. A port with a high finding goes to the top;
  after that the order is SMB, LDAP/Kerberos, Docker API and Telnet, then databases, remote
  access, web and file services, then SMTP/DNS/RPC, then SSH. Each port has ready-to-paste
  commands and a `searchsploit` line when Nmap identified a product and version.

## 3. Write the plan

Read `references/services.md` for each service you discuss. Then give the user:

1. **Start here**: the two or three actions most likely to give access, one sentence each,
   with the command. Findings marked high come first.
2. **Per host**: the findings, then the attack surface list with commands. Keep the commands
   exactly as the parser printed them; fill `<DOMAIN>`, `<user>` and wordlists from what the
   user told you or leave the placeholder.
3. **Gaps in the scan**: say when a full port range, UDP or `-sC` is missing, and give the
   rescan command. Say when ports show as `tcpwrapped` or services as unknown.

Things to keep straight:

- An NSE "VULNERABLE" line is the script's verdict. Confirm before reporting it.
- `vulners` CVE lists come from the version string. They are leads for `searchsploit` and
  vendor advisories, not findings.
- Version detection can be wrong (Samba often reports `4.6.2` for any 4.x). Say so when a
  plan depends on an exact version.
- Don't write exploitation steps for a CVE beyond pointing to the public advisory or
  Metasploit/Exploit-DB module name; the user decides what is in scope.

## Output format

```
# Recon plan: <scope>
## Start here
1. ...
## <ip> (<hostname>) - <os guess>
### Findings
- [HIGH] ...
### Attack surface
**445/tcp SMB** Samba 4.x
- `netexec smb ...`
## Gaps in the scan
```
