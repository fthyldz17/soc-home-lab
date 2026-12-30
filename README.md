# SOC Home Lab: Detecting an RDP Brute Force with Wazuh

A small, isolated home lab where I practice the daily work of a SOC analyst: collecting logs, writing a detection, triaging the alert and reporting the incident.

> Everything here ran on my own virtual machines. The attacker and the target sit on an isolated network with no internet access.

## The lab

```mermaid
flowchart LR
    K["Kali Linux<br/>simulated attacker<br/>10.10.10.30"] -->|"RDP logon attempts"| W["Windows 11 Pro<br/>target + Wazuh agent<br/>10.10.10.20"]
    W -->|"Security event logs"| S["Wazuh 5.0 on Ubuntu<br/>SIEM<br/>10.10.10.10"]
    S -->|"findings and alerts"| A["Me, the analyst"]
```

| Machine | Role |
|---|---|
| Ubuntu Server with Wazuh 5.0.0 | SIEM: collects logs, creates findings, sends alerts |
| Windows 11 Pro (ARM) | Target: writes security events, runs the Wazuh agent |
| Kali Linux | Simulated attacker |

It all runs in VMware Fusion on a MacBook Pro with an Apple chip and 24 GB of memory.

## What happened

1. Repeated wrong passwords against one Windows account produced failed logon events (**4625**).
2. My Wazuh monitor raised an alert about a minute after the burst.
3. I triaged the alert and traced it to one source address and one target account.
4. In a second run I signed in from the same source with the correct password, to simulate a compromised account. This produced a successful logon (**4624**, Logon Type 10).
5. I built a timeline and wrote an [incident report](reports/2026-12-28-rdp-brute-force.md), including how long the attacker stayed and whether they had admin rights.
6. My first monitor had missed the break-in, so I wrote a [second one](detections/untrusted-ip-logon-monitor.md). In a new test it raised an alert about two minutes after the logon.

![Wazuh alert raised by my brute force monitor](images/01-alert.png)

![Failed logons followed by a successful logon from the same address](images/03-timeline.png)

![Alert from my second monitor, for a successful logon from an untrusted address](images/04-untrusted-ip-alert.png)

## What I learned

- **An alert is a starting point.** Mine only said "more than 4 failures". The source and the account came from the logs.
- **Counting failures is not enough.** My first monitor never looks at event 4624, so it could not see the break-in itself.
- **One log can mislead.** The Security log suggested a two second visit. A second Windows log showed about 30 minutes.
- **A silent agent is a blind spot.** With the agent stopped, a failed logon was recorded by Windows but did not appear in Wazuh.
- **Check the clocks before building a timeline.** The Windows machine was running about 32 minutes behind.

## In this repository

| File | Content |
|---|---|
| [Incident report](reports/2026-12-28-rdp-brute-force.md) | Timeline, admin rights, session length and response |
| [Detection 1: brute force](detections/rdp-brute-force-monitor.md) | Alerts on many failed logons |
| [Detection 2: untrusted IP logon](detections/untrusted-ip-logon-monitor.md) | Alerts on a successful logon from an unknown address |
| [Investigation note](notes/2026-12-29-missing-logs-and-clock-drift.md) | Missing logs and a clock that was wrong |

## Next steps

- [ ] A monitor that counts failures per source address
- [ ] An alert for many failures followed by a success
- [ ] A longer trusted list, to reduce false positives
- [ ] Look for what an attacker does after the logon
- [ ] Add Sysmon logs from Windows

## How I worked

I ran every step in the lab myself, using Claude, an AI assistant, as a tutor and to help edit these pages.
