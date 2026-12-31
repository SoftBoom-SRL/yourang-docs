---
title: "Assistant report"
description: "What the assistant did in a week, a month or a chosen period"
section: "Management"
slug: "management/agent-report"
---

# Assistant report

What the assistant did in a week, a month or a chosen period

_The report sums up what the assistant did in a period: the calls it answered, the ones it passed to a person, the ones nobody answered, the bookings and orders it took, new contacts and the website chat. You find it in «Analytics», «Report» tab: you can download it as a PDF or receive it by email._

## What the report shows <a id="contenuto-report"></a>

- **Calls** — The ones the assistant answered, per agent, with how many came in while you were closed (per your opening hours) and how many were passed to a person.
- **To fix** — Calls nobody answered: passed to a person who did not pick up, or left in a queue. These are the ones to call back.
- **Results** — Bookings taken (with the number of guests, when recorded) and orders (with their total).
- **New contacts** — People who got in touch for the first time from a call, the website chat or a form. Imports and the address book are not counted.
- **Website chat** — Visitor conversations, how many were handled without the team and the questions left unanswered.
- **Comparison and trend** — The same figures for the period before, of the same length, and the chart by day, week or month.

## Choosing the period <a id="periodo-report"></a>

- **Week** — Monday to Sunday. Without picking a date you see the last complete week, the one in the Monday recap.
- **Month** — From the first to the last day of the month; the arrows move to the month before or after.
- **Custom** — Two dates of your choice, at most 366 days apart.
- **Since the start** — From your organization's first day to today. Calls taken while closed are not counted here.

Dates follow the organization's time zone. The current period is marked as partial: the figures can still change.

The top of the report always shows the report's own period; the dates the changes are compared with come right after.

## Choosing the assistants <a id="assistenti-report"></a>

By default the report covers the whole organization: every assistant, voice and messages. With the «All assistants» filter you can pick one or more: the title then says whose report it is. New contacts always stay the whole organization's.

## Other channels <a id="canali-report"></a>

- **Calls placed by the AI** — Outbound calls an assistant placed (campaigns, call-backs), with how many were answered. They are not part of «Calls handled», which stay the incoming calls of the Monday recap.
- **WhatsApp and Facebook and Instagram messages** — Conversations customers started, split into handled by the AI, passed to your team and unanswered. Each channel has its own card: figures are never added across channels.
- **Cards that adapt** — When a figure cannot be read or is always zero, the report shows another one in its place, such as the conversation time. For example, when the business is always open the «While you were closed» card does not appear.

## Downloading the PDF <a id="pdf-report"></a>

«Download PDF» gives you the same report as a PDF, in your language, to save or forward.

## Receiving the report by email <a id="email-report"></a>

In the notification preferences, «Assistant results» group, choose how often you get the report (weekly on Monday, monthly on the 1st, or both) and whether to also receive it by email, with the PDF attached. For owners and admins the email is on until they switch it off; other members can switch it on. Every email has a one-click link to stop receiving it. Nothing is sent for a period with no activity.

> [!NOTE]
> **For integrations**
> The same data is available in the External API with GET /v1/report (calls:read permission).
