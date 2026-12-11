# Is the endpoint answering? (part 4)

Read these from **Serving > trainer-case-selection > Metrics**, with the time range set to cover your burst (cell 11 prints when it started and ended, in UTC: right after the burst, **Last 30 mins** covers it). Hover over a point to read its value. `calls.json`, written by cell 11, keeps your twenty calls and what came back.

The endpoint is shared and its charts may not show your broken calls: `calls.json` is the record of your own failures.

| Number | Value | Unit |
|---|---|---|
| Request rate (chart: Response rate) | 0.35 | per second |
| Error rate (chart: Response error rates; add the 4XX and 5XX lines) | 0.02 (4XX + 5XX) | per second |
| Latency P50 (chart: Latency, p50) | 9 | ms |
| Latency P99 (chart: Latency, p99) | 49 | ms |

Failures I caused on purpose: 3 of my 20 calls: call 4 (a wrong token, 401), call 11 (a required field left out, 400) and call 17 (a timeout far too short, no answer). All three returned "no score now", as `calls.json` shows.

Share of my unbroken calls that failed: 0% (0 of 17)

Is the endpoint answering as it should, against the limits in README.md? Write yes or no after "Verdict:".

Verdict: yes

Why: 0% of my 17 unbroken calls failed (the limit is 15%) and P99 latency was 49 ms, far under the 30,000 ms limit. My three broken calls don't count against the endpoint: I caused them on purpose (wrong token, missing field, too-short timeout), and the endpoint answered each one correctly or was never given time to.
