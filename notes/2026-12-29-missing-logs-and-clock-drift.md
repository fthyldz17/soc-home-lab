# Investigation note: missing logs and a wrong clock

*December 29, 2026. Times are US Central.*

## Question 1: what happens when the agent stops?

I stopped the Wazuh agent on Windows and entered one wrong password.

| Where I looked | Failed logon at 10:17:01 |
|---|---|
| Windows Security log | Present |
| Wazuh, agent stopped | Missing |
| Wazuh, after restarting the agent | Still missing |

A new test logon did reach Wazuh after the restart, so the connection worked.

**Conclusion:** in this test, the event created while the agent was off was not sent later. I have not confirmed this in the Wazuh documentation. For a gap like this, an analyst should read the logs on the machine itself.

## Question 2: why do the times differ?

The test logon was 10:32:28 in Windows but 10:33:38 in Wazuh, 70 seconds later. My first guess was a slow agent. Comparing the clocks of both machines later that day showed Windows about **32 minutes behind**.

The likely cause is that the virtual machine's clock stops while the Mac sleeps, and the isolated network has no time server to correct it. The Windows time zone was also wrong.

**Fix:** I set the time zone and the clock, then checked the result against UTC.

## Takeaways

- `TimeCreated` is when Windows recorded the event. `@timestamp` is when Wazuh processed it.
- If a clock is behind, its events look **earlier** than they were.
- Compare the clocks first, then build the timeline.
