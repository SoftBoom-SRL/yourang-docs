---
title: "Business details"
description: "Name, public contacts, description and social profiles shown to customers."
section: "Business information"
slug: "activity-info/details"
---

# Business details

Name, public contacts, description and social profiles shown to customers.

_Business details are the starting point of your setup: name, public contacts, description and social profiles. Everything you fill in here is used by the AI assistant when answering calls and by your customers to recognize you._

![Business info](/img/docs/dashboard-pages/en/activity_info.jpg)

_Sample page with demo data_

## Main fields <a id="campi-principali"></a>

- **Business name** — The name the AI assistant introduces itself with on calls and that appears in messages sent to customers.
- **Business type** — A category that describes what you do (restaurant, hotel, beauty salon…). Helps the AI use the right vocabulary.
- **Phone and website** — Public contacts the AI can share with callers on request.
- **SMS sender** — Sender name (max 11 characters) shown on SMS messages sent from the platform.
- **Description** — A short presentation (min. 10 characters) about what you do. It's the first context the AI uses to answer general questions.

> [!TIP]
> **Generate the description with AI**
> If you don't know where to start, click “Generate with AI” next to the description field: answer a few questions and you'll get a ready-to-personalize draft.

## Social profiles <a id="profili-social"></a>

Add your main social profiles (Instagram, Facebook, LinkedIn, TikTok, YouTube, X, Snapchat or a custom site). The assistant can point callers to the right channels when they want to know more about your business.

> [!NOTE]
> For legal details, VAT number or legal company name go to Legal details: those fields are used for billing and not for the AI context.

## Assigned phone number <a id="numero-telefono"></a>

Request the assistant's number: the number your customers call to talk to the assistant. The request goes through a document review: you'll be asked for the legal representative's ID plus at least one of the company registry or a recent utility bill as proof of address. Once approved, the number is shown as assigned in the details card.

- Status “Pending”: the request is with the carrier for review, which usually takes a few business days.
- Status “Approved”: the number is active and already wired to the assistant.
- Status “Rejected”: read the reason and submit a new request with corrected data.

When the carrier rejects the regulatory documents, the request shows “Why it was rejected” with one line per document. For an unreadable document, an invalid address or an address that does not match the document exactly you get a clear instruction on what to fix; for any other reason you see the carrier's own note. If the carrier approves the documents later, the request resumes on its own: you do not need to submit it again.

In the “Area code” field type only the digits of the area code of your business city (for example 02 for Milan). The country prefix, such as +39, is shown in front of the field and added for you, so do not type it. The area code is required for a local number. For an Italian number the area code must be the one of your registered address: the carrier assigns local numbers from your address's area and would ignore any other code. If it is not, the field turns red, explains which code your address has, and “Submit Request” stays disabled until you use that code or update your address. In other countries a different code only shows the warning “Check the area code before submitting” above “Submit Request”, and you can still submit.

### Documents you need <a id="numero-telefono-documenti"></a>

- The ID is required, plus at least one of the business registration or the proof of address (both is fine). Professionals and others with no visura upload only the ID and the residential bill.
- Business registration (optional if you upload a proof of address): a visura camerale (Chamber of Commerce extract) issued within the last year. Associations and other entities not in the Registro Imprese upload a fresh print of their Agenzia delle Entrate record showing the VAT number or fiscal code instead (the 'dati anagrafici' / 'consultazione partita IVA' print, or the certificato di attribuzione): the print should be from the last year, however long ago the number was assigned.
- A valid (not expired) ID card or passport of the legal representative. Health cards and fiscal-code cards are not accepted.
- Proof of address dated within the last 3 months: the representative's residential bill (utility bill, tax notice, rent receipt or title deed) in their name, with a full street address (no PO box or virtual office) that matches the residence address printed on their ID. The carrier compares the two, so a bill at the business address only works if the representative lives there.

### The assistant check <a id="numero-telefono-verifica"></a>

Before you submit, the assistant reads your documents and compares them with the details you typed. Red means the carrier would certainly reject the request (for example an expired ID, a screenshot instead of a document, or no street address) and you must fix it first. Amber points out something the carrier might ask about, such as a bill at a different address from the ID, a bill in another name or one older than three months; you can still submit. If the check cannot run, you can submit anyway and the carrier reviews the documents as usual. Nothing is sent to the carrier until you press Submit.

A phone number can be requested only while your organization has an active paid voice plan: the free plan every organization starts with and pay-as-you-go do not count. Without one, the “Request new number” button is disabled and a hint with a “Choose a plan” link takes you to the plans.

While you are on a voice plan, one number is included: the one assigned to your organization or, failing that, your oldest active number. Nothing is taken from your credit for it when it is activated or at its monthly renewals. Each additional number is an add-on to your plan: you add it with “Change plan” and pay for it by card every month with your other add-ons, so nothing is taken from your credit for it. Each add-on pays for one number. Numbers are never paid from your credit: an extra number no add-on pays for (one you already had, or one whose add-on has ended) keeps working for 30 days, then it is released.

If the plan ends, the number is not charged but it is not kept forever either: you have a 30-day grace period to choose a plan again, then the number is released automatically (the release at the carrier is final and the number cannot be recovered). Numbers that support has marked as protected are never released automatically. In the history of previously purchased numbers, such a release appears with the reason “No active plan”.

### Calls from hidden numbers <a id="numeri-privati"></a>

Each phone number has a “Reject calls from hidden numbers” switch, under Business information → Assistant number. When it is on, a caller who hides their number (for example by dialling #31# first) hears a short message and the call ends before any routing rule, automation or assistant answers. Callers who show their number are not affected.

- Leave the message empty to use the default one: “We do not handle calls from private numbers. Please call back showing your number.”, spoken in the language of the number's country.
- Or write your own message (up to 500 characters); it is read in the language of the number's country, so write it in that language.
- Only owners and admins can change the switch. You can also ask Yourang AI to turn it on or off.

## Connect your phone system (SIP trunk) <a id="sip-trunk"></a>

If your company has its own phone system (PBX), it can send its calls to the assistant over a SIP trunk. Owners and admins set it up themselves under Business information → Assistant number, with “Set up SIP trunk”.

- Yourang creates the SIP access and shows its settings: the server your PBX registers to, the username and the password. The password is shown only once and is never stored: copy it right away.
- Copy the “Settings for your technician” text and send it to whoever configures your PBX; send the password separately.
- If your numbers have to move to your organization's own telephony account to work with the trunk, they move automatically and keep working.
- Lost the password? Use “New password” on the SIP trunk card: the old one stops working at once, so enter the new one in your PBX right away.
- Tick “Encrypted calls (TLS + SRTP)” only if your PBX requires encrypted media.
- If your PBX always calls from the same public addresses (or a small range such as 93.62.10.0/28), list them in “Only accept calls from these addresses” (or later with “IP addresses” on the SIP trunk card): calls are then accepted only from those addresses, and only with the password. Leave it empty to accept any address with the password.

## SIP trunk transfers to internal extensions <a id="sip-transfer"></a>

If your organization uses a Twilio SIP trunk, support configures the SIP destination used to transfer calls back to your PBX. An organization manager can see it under Business information → Assistant number.

- Send support your PBX address (a sip: or sips: URI with one {extension} placeholder, for example sip:{extension}@pbx.example.com:5060) and, if your PBX requires it, a login for the assistant.
- Support saves it for you; to change the PBX host or the login later, contact support again. The saved password is never displayed.
- Then open AI Agents → Actions → Transfer to phone number and add each internal extension (1–6 digits), such as 226.
- Internal PBX extension legs are not charged as external phone transfers during the current SIP pilot. Normal phone-number destinations keep their displayed transfer rate.

## Several numbers on one SIP trunk <a id="sip-trunk-numbers"></a>

If your phone system sends calls for several of your own numbers over the same SIP trunk (for example one number per business area), each of them can have its own call routing and its own assistant.

- Ask your PBX technician to put, in each call sent over the trunk, the number the caller dialled.
- Owners and admins add the numbers themselves in Business information → Phone numbers, on the SIP trunk card: the number in international format (+39…) and, if you like, a label. They then appear in the list of numbers marked “SIP trunk”.
- Each one then gets its own tab in the incoming-call routing, and you can link an inbound assistant to it in AI Agents.
- A number you already have cannot be added twice, nor a number that already belongs to someone else on the platform. Up to 50 numbers per trunk: for more, contact support.
- These numbers are not billed here and only receive calls: they cannot be used as the caller ID of outbound calls.
- To remove one, use Remove on its row. The number stays on your phone system: the calls it still sends for it follow your default routing, and an assistant linked to it is unlinked and turned off.

## Turn on call forwarding <a id="attiva-inoltro"></a>

For the assistant to answer your customers, calls to the number they already know must reach the assistant's number. In Business information → Assistant number you see, for each number, whether calls arrive. “Turn on forwarding” walks you through 3 steps, one per screen.

- Step 1: enter the number your customers usually call and choose what phone it is: “Mobile”, “Landline” or “Switchboard or VoIP”. If customers already call the assistant's number, tap “Not needed: customers already call the assistant's number”.
- Step 2: from that phone, call the code you see (on the phone, just tap it). On a mobile it works with every operator, in any country. On a landline it almost always works: if it doesn't, ask your phone company to transfer calls to the assistant's number. A switchboard or VoIP has no code: copy the assistant's number and set it as the forwarding destination in the panel, or give it to whoever installed your switchboard.
- Step 3: tap “Test now”. We call your number: if it rings, don't answer. If the call reaches the assistant's number, forwarding works: within a minute the status becomes “Forwarding active”.
- Want more or fewer rings before the assistant answers? In the mobile code, change the final 20 to 5, 10, 15, 25 or 30: every 5 seconds is about one ring (5 = 1 ring, 30 = 6 rings).
- To remove forwarding, dial the code shown under the one that turns it on: from a mobile ##61#, or ##21# if you chose to have the assistant always answer.
- If you want the assistant to always answer, you can also use your phone's settings instead of the code: on iPhone Settings → Apps → Phone → Call Forwarding; on Android Phone app → ⋮ → Settings → Call forwarding → Always. As the number, enter the assistant's.
- If the assistant always answers, outside its hours you can have the team app ring on your phone: you choose this in Answering hours. That way you miss no calls and have nothing to do each day. Otherwise, turn forwarding on in the morning and off in the evening.
- The statuses: “Forwarding active” (test passed, or real calls from at least 3 different numbers in the last 14 days), “Forwarding not active” (no test yet), “Forwarding stopped” (it worked, then no calls for 14 days), “Forwarding not needed” (customers call the assistant's number directly).
- First turn on an assistant that answers calls: without one, forwarded calls would be lost, and the guide doesn't offer forwarding.
- If the assistant's number is temporary, we let you know when the permanent one arrives: redo only step 2 with the new number.
- You can also ask the dashboard assistant: it shows the same steps in the chat.

## Lines that always show the same number <a id="numeri-inoltro"></a>

If you forward an old phone line to Yourang, check how it is forwarded. Forwarding set on a mobile, or by your phone company, keeps each caller's number. A phone system (PBX or switchboard) that forwards by placing a new call usually replaces every caller's number with the line's own, so all your customers look like the same caller.

- Yourang notices when calls from one number overlap in time, or when calls come from the phone number in your business details. While that happens the assistant treats callers on that number as unknown: it doesn't use the number's call history or saved contact, and asks for a phone number when it needs one.
- Under Business information → Assistant number, and on the received calls page, you're asked whether you forward from that number. “Yes, I forward from it” keeps its callers unknown from then on; “No, it's one customer” turns the check off for that number.
- You can also add a forwarding number yourself before any call comes in, and remove an answer at any time to go back to the automatic check.

> [!TIP]
> **Keep your customers' numbers**
> Ask your phone company to forward the line at network level and keep the caller's number. The assistant can then recognise returning customers and save their numbers on bookings.

## Verified caller IDs (Twilio only) <a id="numeri-verificati"></a>

For organizations that use Twilio as the voice provider, you can register up to 3 verified phone numbers that the AI can use as caller IDs for outbound calls. Each number requires verification through an automated call.

- Verify only the numbers you actually use to call customers.
- The verification process takes about 2-3 minutes per number.
- During the verification call, enter the code using the phone keypad (don't say it out loud).
- You can delete and add numbers at any time.
