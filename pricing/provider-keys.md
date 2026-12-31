---
title: "Your own provider keys"
description: "Connect your own Twilio and AI accounts: the providers bill you directly and your plan stops counting minutes."
section: "Pricing and plans"
slug: "pricing/provider-keys"
---

# Your own provider keys

Connect your own Twilio and AI accounts: the providers bill you directly and your plan stops counting minutes.

_If your organization already has accounts with the providers the assistant relies on, you can connect your own keys. Calls, numbers, SMS and AI then run on your accounts: each provider bills you directly, and Yourang no longer deducts minutes or credit for them._

> [!NOTE]
> **Where it is offered**
> Own provider keys are offered to organizations billed outside Italy, and only for phone numbers outside Italy. The page is not shown to anyone connecting from Italy, unless the organization already runs on its own keys. An organization billed in Italy uses the plans with minutes; if an organization on its own keys changes its billing country to Italy, its own keys are switched off and the plan takes over again.

## How it works <a id="come-funziona"></a>

You find the page in Settings → Advanced → Provider keys. Only the owner of the organization, or a member allowed to manage billing, sees it. For each provider you enter its key, and Yourang checks it with the provider straight away with a real request: a key the provider refuses is not saved, and the page shows the provider's reason.

- **Twilio (required)** — Calls, phone numbers, recordings and SMS. Enter the Account SID and Auth Token of your own Twilio account, from the home page of the Twilio Console.
- **OpenAI (required)** — The assistant's voice and text AI, and call transcription.
- **Google Gemini, xAI, ElevenLabs, Deepgram (optional)** — Needed only if your assistant uses their models, voices or transcription. Without a key, those models are not available to your organization.

> [!NOTE]
> **Your keys stay private**
> Keys are stored encrypted and are never shown again once saved: the page only shows their last four characters.

## Switching on your own keys <a id="attivare"></a>

1. **Add the required keys** — Add the Twilio and OpenAI keys and wait until both show Working.
2. **Release the numbers bought through us** — Numbers bought through the platform cannot move to your account: release them first. With your own keys, numbers come from your Twilio account.
3. **Switch on** — Press Switch on own keys and confirm. From that moment calls and AI use your keys.
4. **Link your numbers** — In the Phone numbers block press Link a number and choose one from your Twilio account: its calls reach your assistant. Nothing is bought.

> [!WARNING]
> **What it requires**
> Own keys work with Twilio telephony only. Organizations on another carrier or with a SIP trunk cannot switch them on.

## What changes in billing <a id="cosa-cambia"></a>

- **No minutes or credit** — Calls no longer use your plan's minutes or your wallet: each provider bills you for its part.
- **No minute limits** — The plan's minute limits no longer apply, even on the free plan, and outbound calls work on every plan, because they run on your accounts. Other features that depend on the plan (such as WhatsApp or more users) still follow it.
- **Your subscription stays the same** — If you have a paid plan, its subscription does not change: only the consumption moves to your providers.

## Optional AI features <a id="funzioni-ai-facoltative"></a>

On your own keys, two AI features start off, because they spend on every call or every message and you pay for them: post-call analysis and the dashboard assistant. Each one runs only once you choose who runs it: in the Optional AI features block, press Choose provider next to the feature. You can choose a different provider for each, and do it before switching on your own keys too.

- **Post-call analysis** — Call summary and reason, criteria, fields extracted in campaigns and workflows, conversation insights and contact summaries.
- **Dashboard assistant** — The AI assistant you chat with in the dashboard and the apps, and the one that builds workflows in the editor. On your keys it has no monthly limit on any plan, the free plan included, because you pay the provider for every message.

For both you can choose:

- **OpenAI** — Uses the OpenAI key you already saved.
- **DeepSeek** — Enter your DeepSeek key in the same window: we check it before saving it. DeepSeek serves only these features: a DeepSeek key on its own switches nothing on.

> [!WARNING]
> **Campaigns and workflows**
> Campaigns and workflows that read the fields extracted after the call need the analysis: while it is off, those fields stay empty.

While the assistant is off, whoever opens it sees that it is off and where the owner switches it on. If the chosen provider refuses the key, the feature stops until you fix it, without moving to another provider or to our keys: calls in the meantime get no analysis. If you remove that key, the feature switches off. Other text AI features, such as writing the assistant's instructions or AI steps in workflows, always use your OpenAI key.

## When a key stops working <a id="chiave-rifiutata"></a>

Yourang checks your keys again every hour. If a provider refuses a required key (for example because it was revoked or the account ran out of credit), calls and AI functions pause: they never fall back to our keys. Owners and admins receive a notification, and the page shows which key to fix. As soon as you save a working key, or press Check again once the problem is solved, calls resume by themselves.

While your own keys are on, the Twilio and OpenAI keys can be replaced but not removed.

## Going back to platform billing <a id="disattivare"></a>

Press Switch off own keys. Calls go back to your plan's minutes and your credit; the numbers linked from your Twilio account stay there but stop receiving calls here. Your saved keys are kept, so you can switch back on without typing them again. Platform billing never comes back on its own: only this button brings it back.
