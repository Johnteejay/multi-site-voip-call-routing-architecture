# Architecture

## Layers

- Site layer: local numbers, queues, time conditions, and holiday schedules per location.
- Overflow layer: unanswered or full queues move to a nominated backup site or shared answering queue.
- Failover layer: site or trunk failure reroutes numbers automatically, with admin alerts.

## Naming and numbering

- Extension ranges grouped by site code, so every extension identifies its site.
- Queue names include the site, for example `sales_site_a` and `support_site_b` as placeholders.
- Caller ID presentation shows the originating site to the answering agent.

## Reporting

- Calls offered, answered, and abandoned per site and queue.
- Overflow count and reason, so staffing gaps are visible.
- Failover events with start, end, and affected numbers.
