# Multi Site VoIP Call Routing Architecture

A call routing design for businesses with more than one location, covering site based routing, overflow between sites, after hours handling, and failover when a site or trunk goes down.

## Overview

When a business grows from one office to several, phone routing usually grows by accident. Numbers point at whoever set them up, overflow rules clash, and a single site outage can silence the whole company. This design sets out a clean routing architecture for a multi site VoIP system. Each site keeps its own numbers, queues, and opening hours, while shared rules handle overflow, holidays, and emergencies in a predictable order. The goal is simple: callers reach a person or a clear next step, and the business can see exactly where every call went.

## Structure

- `README.md` explains the design, the routing order, and the implementation notes.
- `docs/architecture.md` maps sites, trunks, queues, and routing layers.
- `docs/security.md` covers access control, toll fraud prevention, and emergency calling.
- `workflows/call-routing-flow.md` gives the step by step decision order for inbound, overflow, and failover calls.

## Architecture

The design uses three routing layers, applied in order for every inbound call:

1. Site layer. Each location has its own main number, direct numbers, queues, and time conditions based on local opening hours and holidays.
2. Overflow layer. If a site queue is full or unanswered within a set time, calls overflow to a nominated backup site or a shared answering queue, with the original site name shown to the agent so the caller is greeted correctly.
3. Failover layer. If a site loses registration or a trunk fails, numbers automatically reroute to the backup site or to voicemail with an alert to the administrator. Failover is tested on a schedule, not discovered during an outage.

Supporting elements include a shared company directory with site prefixes, consistent extension numbering across sites, call recording rules that follow local consent requirements, and reporting split by site, queue, and overflow reason.

## Implementation notes

- Start with a number inventory: every number, its site, its current destination, and its owner. Routing changes made without this list create silent breakage.
- Standardise extension ranges per site, for example site code plus extension, so transfers and directory entries stay unambiguous as the business grows.
- Define overflow timing with the teams who answer the calls. Short ring times create frantic overflow, long ring times lose callers.
- Show the originating site and number to the answering agent through caller ID name or queue announcements, so multi site answering still feels local to the caller.
- Plan emergency calling per site with correct location information for each physical address, and test it with the provider process for the country involved.
- Document every routing rule in one place and review it whenever a site opens, closes, or changes hours.
- Run scheduled failover tests: unregister a site in a maintenance window, confirm numbers reroute, confirm alerts fire, then restore and confirm normal routing returns.

## Security considerations

- Restrict PBX administration to named accounts with strong passwords and two factor authentication where the platform supports it.
- Use unique SIP credentials per endpoint, stored in a credential manager. Never publish real SIP secrets, trunk credentials, or provider account details in documentation or repositories. Use placeholders such as `{{sip_username}}` and `{{trunk_host}}`.
- Limit international and premium rate dialling by user group, and set spend alerts with the provider so toll fraud is caught early.
- Keep management interfaces off the public internet where possible, or restrict them by IP allow list and VPN.
- Review call recordings and call detail records under role based access, with retention periods that match business and legal needs.

## About John Adetoye

John Adetoye works in Marketing & CRM Automation | Business Growth Systems, helping coaches, consultants, and business owners turn attention into clients through connected business systems, phone systems, and automation that joins calls to the CRM.

Portfolio: https://www.behance.net/arieldigital2024
