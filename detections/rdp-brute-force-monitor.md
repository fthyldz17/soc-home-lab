# Detection: brute force logon failures

A Wazuh 5.0 alerting monitor that raises an alert when Windows reports many failed logons in a short time.

| Setting | Value |
|---|---|
| Monitor type | Per query monitor |
| Schedule | Every 1 minute |
| Index | `wazuh-findings-v5-*` |
| Filter | `event.code` is `4625` |
| Time window | Last 5 minutes |
| Trigger | Count is above 4 |
| Severity | 2 (High) |

## Why this threshold

A person who forgets a password may fail two or three times. Five failures in five minutes catches a tool and ignores most mistakes. Too low creates false positives and alert fatigue. Too high lets an attacker stay just under the limit.

## Test

| Time (US Central) | What happened |
|---|---|
| 11:14:59 to 11:15:01 | Password guessing test run against the lab account |
| 11:16 | Monitor raised the alert |

![The alert in Wazuh](../images/01-alert.png)

A later run produced six failures, all from one source against one account:

![Six failed logons from one source](../images/02-failed-logons.png)

## What it misses

- **The break-in itself.** It counts failures only, so a successful logon (4624) raises nothing. I wrote a [second monitor](untrusted-ip-logon-monitor.md) for this.
- **Slow attacks.** One attempt every ten minutes never reaches the threshold.
- **The source.** The alert shows a count. I added a group by on `source.address`, but the address still did not appear in the alert.

## Lesson: field names

My first search used `data.win.system.eventID` and returned nothing. Wazuh 5.0 uses the Elastic Common Schema, so the field is `event.code`.
