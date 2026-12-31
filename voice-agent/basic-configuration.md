---
title: "Basic configuration"
description: "Set up the identity and scope of your voice agent"
section: "Voice agent"
slug: "voice-agent/basic-configuration"
---

# Basic configuration

Set up the identity and scope of your voice agent

Agents offers up to three shortcuts: in the new sidebar they appear at the top of the Agents level (under “Build and configure”), in the classic sidebar below Analytics. Use + to search and choose which agents to show; View all (classic sidebar) opens the full list; in the new sidebar each channel entry opens the list already filtered, and choosing “All types” in the filter shows every agent. Initially, the most recently updated active agents are suggested. Your selection is saved in this browser, separately for each organization. A filled pin marks a pinned agent: click the row to pin or unpin it. Orbs use the colors of the selected model.

![Agent instructions](/img/docs/dashboard-pages/en/agent_instructions.jpg)

_Sample page with demo data_

Configure the call summary in agent settings, opened from the gear: choose its language, customize instructions, restore the standard prompt and copy the configuration to other agents. Save changes applies summary and general settings together.

The editor brings the prompt and first message into the main column, with model, voice and languages on the right. The gear opens general settings. Buttons below the name open system tools, external tools, MCP and criteria. Advanced settings sit beside the model; Try your agent opens the test dialog. Languages show the primary and last two additions; View all and add languages opens the searchable full selector. Closing the selector keeps your draft: apply it with Save changes.

“Generate with AI” writes the instructions following the best practices of the saved voice model: if you change the model, save before generating. The text stays in the draft until you save.

Agent settings are grouped into rows for identity, calls and behaviour, with switches on the right. Silence sliders show the exact value and offer shortcuts: warning 10–30 seconds, hangup 20–60 seconds. Intermediate values are supported. Hangup must follow the warning: raising the warning to or beyond hangup moves hangup ten seconds later. New agents start with the warning at 10 seconds and the hangup at 20 seconds, so calls where nobody speaks close quickly; switching silence handling off and on again sets the same values. The countdown does not run while the assistant is using a tool. Agents created earlier keep their values until you edit them; use Save changes to apply them.

_Basic configuration defines how your voice assistant introduces itself to customers and what it's allowed to do. A clear, consistent setup is essential to deliver a professional experience._

## Agent identity <a id="identita-agente"></a>

Define who your voice assistant is: its name, how it introduces itself, and the communication style it adopts. These elements shape the first impression with your customers and determine the quality of the conversation.

- **Name** — Choose a simple, memorable name aligned with your brand. Avoid generic or confusing names.
- **Opening greeting** — Write a short, professional welcome line that signals the service available.
- **Communication style** — Define the tone: formal and polite, friendly and helpful, or a balance of both.
- **Brand identity** — The assistant represents your business: stay consistent with your brand values and image.

> [!TIP]
> **Example of an effective greeting**
> "Good morning, I'm Sofia, the voice assistant for Hotel Bella Vista. I can help you with bookings, room information, and on-site services."

## Operational scope <a id="perimetro-agente"></a>

Clearly define what the agent can and cannot do. A well-bounded scope prevents frustration and ensures complex requests are routed correctly.

- **Allowed tasks** — Explicitly list the actions the agent can take on its own.
- **Tasks that require an operator** — Specify when the customer must be transferred to a human operator.
- **Availability hours** — Clearly communicate when the agent is available and what to do outside those hours.

> [!NOTE]
> **Transparency and trust**
> Always tell the customer which tasks you can perform and which require an operator. Clarity boosts satisfaction and reduces complaints.
