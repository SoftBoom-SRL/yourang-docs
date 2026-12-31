---
title: "WhatsApp contacts and lists"
description: "Dedicated address book, segmentation, opt-in, and GDPR-compliant management."
section: "WhatsApp"
slug: "whatsapp/contacts-and-lists"
---

# WhatsApp contacts and lists

Dedicated address book, segmentation, opt-in, and GDPR-compliant management.

_WhatsApp contacts form a subset of your general address book: they are the customers you have enabled to receive communications on this channel. Managing them well is the foundation of effective and compliant campaigns._

## Consent and opt-in <a id="consenso"></a>

To write to a customer via WhatsApp, explicit consent to receive messages on this channel is required. Yourang tracks for each contact the date and channel where consent was collected (online form, voice confirmation, WhatsApp opt-in itself). If a removal is requested, the contact can be deactivated with a single click.

## Segmented lists <a id="liste-segmentate"></a>

You can group contacts into lists based on static criteria (e.g. 'VIP customers 2025') or dynamic ones (e.g. 'Customers who have booked in the last 6 months'). Dynamic lists update automatically as the data changes.

## Targeted campaigns <a id="campagne-mirate"></a>

- **Define the target list** — The more qualified the list, the better the conversion rates and the less disturbance for recipients.
- **Choose the template** — Marketing or utility, depending on the purpose. The system prevents the use of inappropriate templates.
- **Personalise the variables** — Name, date, specific references. A personalised message performs better than a generic one. If a button's link has a variable part (an order code, for example), you fill that in here too.
- **Schedule the send** — Choose a sensible time (not late at night, not very early morning). Yourang can also distribute the send to avoid bombarding the system.
- **Monitor the results** — Delivery, read, and response rates. They teach a lot about what works and what doesn't. Open the campaign to see the tiles Recipients, Sent, Delivered, Read, Replied, To send and Failed (Skipped appears only when it is not zero), with Delivered, Read and Replied also shown as a percentage of the messages sent. If the campaign was built from several contact lists, the «By list» section shows one card per list with its own progress bar and counts. Recipients added as single numbers, or in campaigns created before this section existed, are grouped under «Other recipients»; a list you have since deleted appears as «Deleted list».
- **Change it before it starts** — A draft campaign can be edited: name, number, template, values, audience and start time. A scheduled campaign that has not started can be moved back to draft with «Move back to draft», then edited; it is not sent until you press Start again. Saving keeps the same recipients unless you change the audience or tick «Read the lists again when saving». Once a campaign has started sending it cannot be changed: duplicate it instead, so one report never mixes two versions.
- **Duplicate, or resend to failed** — «Duplicate» opens a new draft with the same number, template, values and audience; the contact lists are read again and the schedule is not copied. On a finished campaign with failed recipients, «Resend to failed» creates a draft with only those that are safe to message again. Before you confirm, it shows how many are included and who is left out and why: people who replied STOP, messages that may have arrived (server error or timeout), failures with an unknown cause, people already in an earlier resend. Nothing is sent until you press Start.
- **STOP unsubscribes** — When someone replies only STOP (any case), they stop receiving marketing templates from every number of your account: campaigns leave them out, and workflows and the API refuse to send them a marketing template. Utility and authentication templates and normal chat replies still reach them. If they reply START, they are subscribed again. The campaign report counts them under «Unsubscribed», in the totals and per list, for the last campaign they received before the STOP. A marketing template can also carry an unsubscribe button: switch on «Unsubscribe button» in the template editor and a quick-reply button is added (you can change its text). One tap on it unsubscribes the customer exactly like replying STOP.

> [!TIP]
> **Quality > quantity**
> A relevant message to 200 people generates more results than a generic message to 2,000. Invest in segmentation.
