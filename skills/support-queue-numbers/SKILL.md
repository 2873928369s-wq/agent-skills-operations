---
name: support-queue-numbers
description: Measure a customer-support queue from a ticket export — SLA attainment and breach risk, staffing per interval, and which recurring topics to deflect, automate or fix in the product. Use when given helpdesk CSV/JSON, asked whether SLAs are being met, how many agents a queue needs, or why ticket volume stays high. Not for drafting replies or accessing a live helpdesk.
---

# Support Queue Numbers

Run the queue on numbers from an export the user supplies. No helpdesk login, no API keys, no sending anything to customers.

## Rules
1. Ask which clock the SLA runs on before reporting attainment: business hours or calendar hours, timezone, weekends and holidays. The same tickets pass on one clock and fail on the other.
2. Open tickets already past target count as misses, and open tickets due soon are reported as at-risk — never dropped because they have no resolution time yet.
3. Report medians and p90 alongside averages; a mean hides the tail customers actually complain about.
4. Staffing from queueing math or workload, not tickets-per-agent rules of thumb. State handle time, occupancy cap and shrinkage assumptions with the result.
5. Deflection savings are an upper bound until the contact rate for that topic is measured after the change. Label them as such.

## Procedure
1. Inspect the export: columns, row count, date range, missing timestamps. State what is unusable before computing anything.
2. SLA check: first-response and resolution attainment per priority on the agreed clock, p50/p90, breached open tickets, at-risk within the next risk window, backlog age, reopen rate.
3. Staffing: for phone/chat use an Erlang-C style estimate per interval with service-level target and concurrency; for email use workload plus backlog-drain time. Show where the current roster is short, by interval.
4. Topic routing: rank contact reasons (Pareto head first) and route each — deflect with help content when the answer is stable and self-serve, automate when the request is routine and resolvable end to end, product-fix when the contact exists because something is broken or confusing.
5. Sanity-check totals against the export (counts reconcile, percentages sum, no ticket counted twice across priorities).

## Limits
- Estimates depend on the export being complete; a partial export yields partial conclusions, said plainly.
- Erlang-C assumes arrivals are roughly Poisson within an interval; flag intervals where that clearly fails (outage spikes, launch days).

## Output
Three sections: SLA verdict with breach/at-risk list, staffing table with roster gaps, topic routing table. End with assumptions and what data would change the answer.
