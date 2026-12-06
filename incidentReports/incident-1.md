# Incident: 2026-12-06 09-44-00

## Summary

Between 09:44 and 11:59 PST on December 6, 2026, users of JWT Pizza were unable to complete pizza orders. The event was triggered by a chaos injection in the JWT Pizza Factory, the external service that fulfills pizza orders, which began returning 500 "chaos monkey" errors for every order request. The Grafana alert detected the spike in orders failed and sent an email notification at 9:44am. Two hours later the issue was resolved

## Detection

The incident was detected when the Pizza failures (chaos) alert was triggered at 09:44:00 PST and Kevin Pena was paged by email.

Because email was the only notification channel and no secondary on-call engineer was configured, the alert was not seen until 11:50:00 PST, delaying the response by about 2 hours.

Push and SMS notifications through Grafana OnCall, along with an escalation chain, will be set up by the JWT Pizza DevOps team so that the on-call engineer is alerted on their phone immediately and the response time drops from hours to minutes.

## Impact

For 2hrs 15 minutes between 17:44 UTC and 19:59 UTC on 12/06/26, the JWT Pizza Factory returned 500 "chaos monkey" errors for every order request, so our users could not purchase pizzas.

This incident affected 1 customer (100% of JWT Pizza ordering users during the incident window; all traffic was simulated by the test user a@jwt.com), who experienced failed pizza orders with a "Failed to fulfill order at factory" error. Approximately 1,600 orders failed (one order every 5 seconds for about 135 minutes), and no pizzas were sold during that time.

0 support tickets and 0 social media posts were submitted.

## Timeline

All times are UTC.

- _12/05 20:55_ - Simulated traffic started against the production JWT Pizza Service
- _12/05 20:59_ - Chaos requested from the JWT Pizza Factory vendor portal
- _12/06 17:44_ - Pizza Factory begins returning 500 "chaos monkey" errors; the "Pizza failures (chaos)" alert fires and sends an email notification
- _12/06 19:50_ - On-call engineer sees the alert and starts investigating the Grafana dashboard
- _12/06 19:51_ - Factory logs show every order failing with a 500 response that includes a `reportUrl`
- _12/06 19:53_ - On-call engineer opens the `reportUrl` to end the chaos
- _12/06 19:54_ - Orders succeed again; failures stop
- _12/06 19:59_ - Alert returns to Normal; incident resolved

## Response

After receiving an email page at 17:44 UTC, Kevin Pena (on-call engineer) came online at 19:50 UTC in the Grafana Pizza Dashboard.

The response was delayed by about 2 hours because email was the only notification channel and no escalation was configured. Once online, the engineer reviewed the factory logs, identified the 500 "chaos monkey" responses and their `reportUrl`, and followed the link at 19:53 UTC to end the chaos. No second responder was needed.

## Root cause

The root cause was a chaos injection in the JWT Pizza Factory, the external vendor service that fulfills pizza orders. While the chaos was active, the factory returned a 500 "chaos monkey" error for every order request. Because JWT Pizza depends entirely on the factory to fulfill orders and has no fallback, every pizza purchase failed until the chaos was ended through the factory's `reportUrl`.

A contributing factor to the length of the incident was that alerts were delivered only by email, which delayed the response by about 2 hours.

## Resolution

Service was restored by opening the `reportUrl` returned by the JWT Pizza Factory at 19:53 UTC, which ended the chaos injection. The fix was identified by reviewing the factory logs in Grafana, where every failed order showed a 500 "chaos monkey" response with the support `reportUrl`. Orders began succeeding again right away, and the incident was deemed over at 19:59 UTC when the "Pizza failures (chaos)" alert returned to Normal.

Almost all of the time to mitigation was spent before anyone looked at the alert; the fix itself took about 3 minutes once investigation began. Time to mitigation could be cut by more than half by sending alerts as phone push or SMS notifications through Grafana OnCall, and by adding a runbook link to the alert that points directly to the factory logs and the `reportUrl` remediation step.

## Prevention

No previous production incidents have shared this root cause. The closest related event was a planned chaos test on 12/03/26, when the team's own chaos endpoint was used to make pizza orders fail on purpose. That test confirmed the "Pizza failures (chaos)" alert worked, but it only tested detection, not how fast someone responds.

To keep a future factory outage from going unnoticed this long, the team will add phone-based alerting with escalation through Grafana OnCall, keep the new "Pizza factory latency high" alert to catch slowdowns as well as failures, and document the `reportUrl` remediation step in a runbook linked from the alert.

## Action items

1. **Completed (12/05/26):** Added a "Pizza factory latency high" Grafana alert (fires when pizza creation latency exceeds 5000 ms) so that factory slowdowns are detected, not just failures. Owner: Kevin Pena.
2. Set up phone push and SMS notifications through Grafana OnCall, with an escalation chain that re-notifies every 5 minutes until the alert is acknowledged. Owner: Kevin Pena. Due: 12/13/26.
3. Add a runbook link to the "Pizza failures (chaos)" alert that explains how to check the factory logs and follow the `reportUrl`. Owner: Kevin Pena. Due: 12/13/26.
