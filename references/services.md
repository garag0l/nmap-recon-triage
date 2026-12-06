# What to look for, by service

Short notes for the services the parser ranks. Each says what usually pays off and what
the finding means. Commands are in the parser output; these are the reasons behind them.

## SMB (139, 445)
- Null or guest sessions: list shares, read anything readable (scripts, backups, configs).
- Signing not required: the host can be a target for NTLM relay (for example with
  ntlmrelayx) if you can coerce or capture authentication on the network. Domain controllers
  require signing by default; member servers and workstations often don't.
- SMBv1 enabled: old protocol, and the precondition for MS17-010 (EternalBlue). Check with
  `smb-vuln-ms17-010`.
- `smb-os-discovery` and `ms-sql-ntlm-info` / `rdp-ntlm-info` leak the NetBIOS and DNS domain
  name, which you need for Kerberos and LDAP work.

## LDAP (389, 636, 3268, 3269) and Kerberos (88)
- Both open together usually means a domain controller.
- Anonymous LDAP bind sometimes returns users and groups; the root DSE always gives the naming
  contexts (the domain DN).
- With a user list, Kerberos lets you check which usernames exist and look for accounts
  without pre-authentication (AS-REP roasting).

## Databases (1433 MSSQL, 3306 MySQL, 5432 PostgreSQL, 27017 MongoDB, 6379 Redis, 11211 Memcached, 9200 Elasticsearch)
- Try empty and default passwords on the SQL servers (`sa`, `root`, `postgres`).
- Redis: `INFO` answering without `AUTH` means anyone can read and write keys; with protected
  mode off and write access to the filesystem it often leads to code execution.
- MongoDB answers `isMaster` and `buildInfo` without authentication even when auth is on;
  only a database listing proves unauthenticated access.
- Memcached has no authentication unless SASL or an auth file is configured; anything
  stored is readable.
- Elasticsearch: `_cat/indices` without credentials means the data is exposed.

## Docker API (2375, 2376)
- An unauthenticated Docker API means root on the host: anyone can start a container that
  mounts the host filesystem.

## Remote access (3389 RDP, 5900 VNC, 5985/5986 WinRM, 22 SSH, 23 Telnet)
- RDP: NTLM info leaks the domain and host name; check NLA. Credentials come from elsewhere.
- VNC: "None" security type means no password.
- WinRM: a shell once you have credentials for a user in Remote Management Users.
- SSH: rarely the way in on its own. Note the version and authentication methods; come back
  with credentials or keys you find.
- Telnet: credentials cross the network in cleartext; default device credentials are common.

## Web (80, 443, 8080, 8443 and others)
- Fingerprint (whatweb, headers, title), then content discovery (feroxbuster). Read the page
  source and any JavaScript for paths and API endpoints.
- Directory listing, exposed `.git`, PUT/DELETE allowed and default pages for admin consoles
  (Tomcat manager, Jenkins, phpMyAdmin) are common quick wins.
- An expired or self-signed certificate matters little on its own; SSLv2/SSLv3 and keys found
  in public default-key lists matter more.

## File and sharing services (21 FTP, 111/2049 NFS, 161/udp SNMP)
- Anonymous FTP: mirror it and read everything; check whether any directory is writable,
  especially one served by a web server.
- NFS: `showmount -e` lists exports; exports to `*` can often be mounted from your machine.
- SNMP with `public`: the process list, installed software, interfaces and sometimes
  command lines with passwords. Try other common communities with onesixtyone.

## Others
- SMTP: user enumeration with VRFY/EXPN/RCPT and open relay.
- DNS: zone transfers (`AXFR`) leak every host name.
- MSRPC: null sessions with rpcclient can enumerate users on older Windows hosts.
- AJP (8009): Tomcat's AJP connector; check for Ghostcat (CVE-2020-1938) on old versions.
- MQTT: brokers without authentication let you subscribe to every topic.
