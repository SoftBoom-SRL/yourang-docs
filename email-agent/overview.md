---
title: "The email agent"
description: "What it does, how to connect a mailbox and how to turn the assistant on."
section: "Email agent"
slug: "email-agent/overview"
status: "beta"
---

# The email agent

What it does, how to connect a mailbox and how to turn the assistant on.

_The email agent reads the new emails in a mailbox you connect and writes a reply draft for each one. Nothing is sent until you approve it, unless you choose otherwise._

## What it does <a id="cosa-fa"></a>

- **A draft for every email** — When an email arrives, the assistant prepares a reply using its instructions, the FAQs and the documents of your Knowledge base.
- **You stay in control** — Drafts wait in the email inbox. You read them, edit them if you like and send them with one click.
- **Skips automatic emails** — Automatic emails get no draft, and they do not use up replies.
- **Starts automations** — The "Email received" trigger of Workflows starts an automation when an email arrives, for example to call the sender back.

> [!NOTE]
> The email agent is part of the Email add-on. Without it you cannot connect a mailbox or use the inbox. Each draft the assistant writes uses one reply of the add-on's monthly allowance; once it is used, each extra reply is paid from your credit.

## Connect a mailbox <a id="collega-casella"></a>

1. **Open the email assistant** — Open your email assistant and, in Mailboxes at the top of its Instructions tab, click "Connect a mailbox".
2. **Choose the provider** — Pick Gmail, Yahoo Mail, iCloud Mail, Aruba or Other provider. For Other provider, enter the IMAP (incoming) and SMTP (outgoing) servers under "Show server settings". Outlook and Microsoft 365 mailboxes cannot be connected yet.
3. **Create an app password** — In the security settings of your email account, turn on 2-step verification and create an app password. It is not your normal password.
4. **Connect** — Enter the email address and the app password, then click "Connect mailbox". The login is checked before anything is saved.

> [!WARNING]
> If the mail server later rejects the password, new emails stop arriving and nothing can be sent. The email inbox tells you which mailbox to reconnect: click "Reconnect" next to it in the assistant's Mailboxes. The bin icon there disconnects a mailbox.

## Turn the assistant on <a id="attiva-assistente"></a>

1. **Create the assistant** — On the Assistants page click "New email assistant" and follow the steps.
2. **Open the Mailboxes card** — In the assistant's page, the "Mailboxes" card lists your connected mailboxes.
3. **Turn on "Drafting replies"** — Switch it on for each mailbox the assistant should handle. A mailbox has one assistant at a time: turning it on here moves the mailbox from another assistant to this one.

## Sending without approval <a id="invio-senza-approvazione"></a>

For each mailbox you can also turn on "Send without approval". Replies then go out at once, with nobody reading them first. Automatic emails still get no reply, and each conversation gets at most one automatic reply per hour: the others stay drafts for you to approve.

> [!WARNING]
> Turn on automatic sending only when you trust the assistant's instructions: a sent email cannot be taken back.
