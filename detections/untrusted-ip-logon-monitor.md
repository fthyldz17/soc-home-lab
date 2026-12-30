# Detection: successful logon from an untrusted address

A Wazuh 5.0 alerting monitor that raises an alert when someone signs in to Windows from an address I do not trust.

## Why I wrote it

My [brute force monitor](rdp-brute-force-monitor.md) counts failed logons. In my own test it said nothing about the successful logon that followed. An attacker who already has the right password would never trigger it.

| Setting | Value |
|---|---|
| Monitor name | Unauthorized Ip Logon |
| Monitor type | Per query monitor |
| Schedule | Every 1 minute |
| Index | `wazuh-findings-v5-*` |
| Filter 1 | `event.code` is `4624` |
| Filter 2 | `source.address` is not `127.0.0.1` |
| Time window | Last 5 minutes |
| Trigger | Count is above 0 |
| Severity | 2 (High) |

`127.0.0.1` means the machine itself, so signing in at the keyboard does not count.

![The two filters in the monitor](../images/05-untrusted-ip-query.png)

## Test

**Against past data.** Before creating the monitor, I ran the same logic as a search over the last 7 days. It returned 2 results.

**Live, on December 30, 2026.** I signed in once over RDP from the Kali machine with the correct password.

| Time (US Central) | What happened |
|---|---|
| 14:36:09 | Windows recorded the logon |
| 14:36:18 | Wazuh processed it |
| 14:38 | The monitor raised the alert |

Time to detect: about 2 minutes.

![The alert in Wazuh](../images/04-untrusted-ip-alert.png)

## Limits

- **The trusted list has one entry.** In a company, VPN users and remote IT support would also raise alerts. The list would need to be longer.
- **A trusted address can be misused.** A logon from the machine itself never raises an alert.
- **Local logons were checked only against past data,** not with a separate live test.
