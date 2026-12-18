# Incident Report - SSH brute force (lab)

**Date:** 2026-12-10  
**Host:** ubuntu-lab-01 (192.168.56.20)  
**Source:** 192.168.56.50 (kali)  
**Severity:** Medium  
**Status:** Closed (simulated)

## Summary

Wazuh generated alerts for multiple failed SSH login attempts from a single source IP. After several failures there was a successful login for the test account.

## Timeline

- 14:32:11 - first failed SSH login for user `testuser`
- 14:32:11 - 14:32:40 - 18 failed login attempts from 192.168.56.50
- 14:32:41 - Wazuh rule `100100` triggered (brute force)
- 14:32:45 - successful SSH login for `testuser`
- 14:32:45 - Wazuh rule `100101` triggered (success after brute force)

## Evidence

- `/var/log/auth.log` showed repeated `Failed password` entries
- Wazuh alert: "SSH brute force: multiple failed logins from same source"
- Wazuh alert: "SSH successful login after brute force attempts"

## Impact

No real impact. This was a controlled test in an isolated lab.

## Actions taken

- blocked source IP on test host with ufw rule
- checked auth.log for other source IPs
- confirmed only `testuser` was affected

## Recommendations

- disable password authentication for SSH
- use SSH keys
- limit SSH access by IP
- enable fail2ban or equivalent lockout
- monitor for successful logins after authentication failures
