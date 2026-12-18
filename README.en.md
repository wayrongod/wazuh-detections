# wazuh-detections

**English** | [Русский](README.md)

Notes and custom detection rules from my small Wazuh homelab.

## Lab setup

- Wazuh manager + dashboard on Ubuntu Server
- Windows 10 endpoint with Sysmon
- Ubuntu endpoint with Wazuh agent
- Kali VM for generating test activity

## What is in this repo

- `rules/local_rules.xml` - custom Wazuh rules I tested in the lab
- `notes/incident-report.md` - sample incident report from a simulated SSH brute force alert

## Detections covered

- SSH brute force (multiple failed logins)
- successful login after failed attempts
- new local user creation on Linux
- suspicious PowerShell download cradle (Sysmon)

## How I tested

For SSH brute force I used hydra against a test VM and checked alerts in Wazuh dashboard.

```bash
hydra -l testuser -P /usr/share/wordlists/rockyou.txt ssh://192.168.56.20
```

For Windows tests I ran Atomic Red Team / manual PowerShell commands on an isolated VM.
