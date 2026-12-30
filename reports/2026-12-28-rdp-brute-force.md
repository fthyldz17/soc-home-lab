# Incident report: RDP brute force followed by a successful logon

*Lab exercise. The "attacker" was my own Kali machine.*

| | |
|---|---|
| **Date** | December 28, 2026 (times are US Central, UTC-6) |
| **Host** | GariBAN, Windows 11 Pro, 10.10.10.20 |
| **Account** | labuser (local administrator) |
| **Source** | 10.10.10.30 |
| **Severity** | High |

## Summary

Five failed logons for `labuser` were followed by a successful logon from the same address. The source held a remote desktop session for about 30 minutes in total, and both logons received administrator rights. I treated it as a compromised privileged account.

*Updated December 30, 2026 with the session length and the proof of administrator rights.*

## Timeline

Times are the Wazuh `@timestamp`, which is when Wazuh processed the event.

| Time | Event | Meaning |
|---|---|---|
| 14:01:10 | 5 x 4625 | Failed logons for `labuser` from 10.10.10.30 |
| 14:01:40 | 4624, Logon Type 10 | First RDP logon from 10.10.10.30 |
| 14:01:40 | "Administrator privileges" findings | Admin rights assigned at logon |
| 14:03:20 | 4624, Logon Type 10 | Second RDP logon from 10.10.10.30 |

![Findings in Wazuh, newest first](../images/03-timeline.png)

Windows recorded the two logons a few seconds earlier, at 14:01:32 and 14:03:15.

## Did the attacker get administrator rights?

Yes, both times. When an administrator signs in, Windows can create two linked sessions: a standard one and an elevated one. Event 4672 (special privileges assigned) carries the number of the elevated session, so I matched the numbers:

| Logon | Session in 4624 | Linked session in 4624 | Session in 4672 |
|---|---|---|---|
| First | `0x1339bc2` | `0x1339b7f` | `0x1339b7f` |
| Second | `0x13a600c` | `0x13a5fca` | `0x13a5fca` |

## How long did the attacker stay?

About 30 minutes, in two visits:

| Who had the desktop | From | To | Duration |
|---|---|---|---|
| 10.10.10.30 | 14:01:34 | 14:03:08 | 1 min 34 s |
| Local console | 14:03:09 | 14:03:16 | 7 s |
| 10.10.10.30 | 14:03:17 | 14:32:05 | 28 min 48 s |

These times come from the Windows log `TerminalServices-LocalSessionManager/Operational`.

**The Security log alone was misleading.** It showed the second logon at 14:03:15 and a logoff (4634) at 14:03:17, which looks like a two second visit. In fact, RDP had reconnected to a desktop session that `labuser` already had open. The short logon session ended, and the attacker stayed on the desktop.

## Analysis

- **Real or false alarm?** True positive. One source, one account, and several failures within the same second point to an automated tool.
- **Brute force or password spraying?** Brute force, because only one account was targeted.
- **Did the attacker know the account name?** Yes. In an earlier run of the same test, the failures had code `0xC000006A`: the user exists, the password is wrong. An unknown user would give `0xC0000064`.
- **How serious?** High. Logon Type 10 means a real remote desktop session, not only a password check.

MITRE ATT&CK: [T1110.001 Password Guessing](https://attack.mitre.org/techniques/T1110/001/), [T1078 Valid Accounts](https://attack.mitre.org/techniques/T1078/), [T1021.001 Remote Desktop Protocol](https://attack.mitre.org/techniques/T1021/001/)

## Recommended response

1. Isolate the host from the network.
2. Preserve the evidence: logs, memory and disk.
3. End the active session and reset the password.
4. Block the source address and check that MFA is enabled.
5. Review what the account did after the logon: new users, services, scheduled tasks, connections to other machines.

## Limits of this exercise

- The password was not actually guessed. I used the correct one to simulate the compromise.
- I have not examined what the account did during those 30 minutes.
