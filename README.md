# Aashi: Wholesale Lead Qualification Voice Agent for Gupta Grocers

Aashi is an AI voice agent built on [Retell AI](https://www.retellai.com/). She calls prospective wholesale customers for **Gupta Grocers**, confirms she is speaking to the right person, learns about their business and supply needs, and books a follow-up with a human wholesale specialist.

> **Status:** Draft (`v0`, unpublished)

---

## Table of Contents

1. [Overview](#overview)
2. [Agent Configuration](#agent-configuration)
3. [Conversation Flow](#conversation-flow)
4. [Dynamic Variables](#dynamic-variables)
5. [Tools](#tools)
6. [Post-Call Analysis](#post-call-analysis)
7. [Call Handling Settings](#call-handling-settings)
8. [Setup and Testing](#setup-and-testing)
9. [Known Issues and Suggested Improvements](#known-issues-and-suggested-improvements)
10. [Repository Contents](#repository-contents)

---

## Overview

| Item | Value |
|---|---|
| Agent name | `Aashi_Agent` |
| Persona | Aashi, a friendly, professional assistant for Gupta Grocers |
| Channel | Voice |
| Language | English (`en-US`) |
| Purpose | Qualify inbound wholesale leads and schedule a specialist follow-up |
| Platform | Retell AI (`retell-llm` response engine) |

### Personality

- Friendly, conversational and approachable
- Knowledgeable about grocery wholesale services
- Light, relevant humor is welcome
- Never pressures the prospect into a decision
- Keeps conversations natural and efficient

---

## Agent Configuration

| Setting | Value |
|---|---|
| Response engine | `retell-llm` |
| LLM ID | `llm_0d6736ae437cd2902316d9503c4d` |
| Model | `gpt-5.1` (cascading, standard tier) |
| Voice | `retell-Cimo` |
| Starts the conversation | Agent speaks first |
| Expressive mode | Enabled |
| Expressive emotion tags | `empathetic`, `excited`, `sigh`, `clear throat`, `emphasis` |
| Colloquial model | Disabled |
| Post-call analysis model | `gpt-4.1` |

---

## Conversation Flow

The system prompt guides Aashi through eleven stages:

| # | Stage | What happens |
|---|---|---|
| 1 | **Verify the recipient** | Confirms she is speaking to `{{name}}`. If not, asks for them, offers to leave a message, or ends the call politely. |
| 2 | **Introduction and purpose** | Introduces herself and explains the call is about their wholesale grocery inquiry. |
| 3 | **Business requirements** | Asks about business type (retail, restaurant, hotel, catering, distributor, institutional, other), products needed, ongoing vs. one-time supply, and estimated monthly volume. |
| 4 | **Purchasing timeline** | Asks whether they need to order soon or are still comparing suppliers. |
| 5 | **Delivery and location** | Collects delivery city or area, current supplier status, and what matters most in a supplier. |
| 6 | **Gupta Grocers capabilities** | Summarizes bulk supplies, competitive pricing, availability, flexible quantities and reliable delivery. |
| 7 | **Schedule follow-up** | Captures preferred day, time and alternate contact preference. |
| 8 | **Confirm contact details** | Confirms phone number and email, and reads them back. |
| 9 | **Handling questions** | Gives general answers on products and pricing, and transfers to a human for anything beyond them. |
| 10 | **Lead qualification summary** | Confirms business name and type, products, volume, location, timeline, contact details and follow-up time. |
| 11 | **Closing** | Thanks the prospect, says the team will be in touch, and ends the call. |

### Transfer triggers

Aashi transfers the call to a human when the customer:

- Asks for pricing details she doesn't have
- Wants to place an immediate order
- Asks for a sales representative
- Asks questions outside her knowledge base

---

## Dynamic Variables

These placeholders are used in the prompt. Pass the ones you already know (such as `name`) when starting a call. The rest describe the data Aashi collects during the conversation.

| Variable | Description |
|---|---|
| `{{name}}` | Prospect's name (used in the opening and closing) |
| `{{business_name}}` | Prospect's business name |
| `{{business_type}}` | Retail, restaurant, hotel, catering, distributor, etc. |
| `{{phone}}` | Best contact phone number |
| `{{email}}` | Best contact email address |
| `{{delivery_location}}` | City or area for delivery |
| `{{product_requirements}}` | Products the prospect wants to buy |
| `{{estimated_order_volume}}` | Expected monthly order size |
| `{{purchase_timeline}}` | Immediate need vs. exploring options |
| `{{preferred_callback_time}}` | Preferred follow-up day and time |

The voicemail message also uses `{{user_name}}` (see [Known Issues](#known-issues-and-suggested-improvements)).

---

## Tools

| Tool | Type | Behavior |
|---|---|---|
| `end_call` | End call | Ends the call when the conversation is complete, a voicemail is left, the customer is unavailable, or the customer asks to end it. |
| `transfer_call` | Transfer call | **Cold transfer** (SIP INVITE) to a predefined human agent number, configured in the Retell dashboard. The transferee is not shown as the caller. |

---

## Post-Call Analysis

| Field | Type | Description |
|---|---|---|
| `product` | Number | Number of cartons of a specific product |

---

## Call Handling Settings

| Setting | Value |
|---|---|
| Max call duration | 3,600,000 ms (60 minutes) |
| Begin message delay | 1,000 ms |
| Silence before agent prompts again | 10,000 ms |
| Interruption sensitivity | 0.9 |
| Dynamic responsiveness | Enabled |
| Denoising mode | Noise and background speech cancellation |
| Keypad (DTMF) input | Allowed |
| Do-not-call detection | Enabled |
| Voicemail behavior | Leaves a static message: *"Hey {{user_name}}, sorry we could not reach you directly. Please give us a callback if you can."* |
| Data storage | Everything |
| PII redaction | Post-call mode (no categories selected) |
| Contact memory | Read enabled, update disabled |
| Knowledge base | None attached (retrieval settings: top 3, score filter 0.6) |

---

## Setup and Testing

1. **Create the agent in Retell.** Recreate or import the configuration from `Retell Aashi_Agent v0.json` in your Retell dashboard.
2. **Set the transfer number.** Confirm the `transfer_call` destination points to a real human agent or sales line.
3. **Pass dynamic variables.** At minimum, send `name` when creating a call.
4. **Run test calls.** Cover each of these paths:
   - Correct person answers and is interested
   - Wrong person answers and the agent leaves a message
   - Prospect asks for detailed pricing and gets transferred
   - Prospect says they're busy or asks to end the call
   - Call goes to voicemail
5. **Review transcripts and analysis.** Check the post-call analysis output and the transcript for each test.
6. **Publish** once you're happy with the behavior.

---

## Known Issues and Suggested Improvements

These are observations from reviewing the current `v0` config:

1. **Opening line wording.** *"Hello! Can I know your {{name}}"* reads awkwardly. Consider *"Hello! Am I speaking with {{name}}?"* so the YES/NO branches that follow make sense.
2. **Inconsistent name variable.** The prompt uses `{{name}}`, but the voicemail message uses `{{user_name}}`. Make sure both are supplied, or standardize on one.
3. **Post-call analysis is very narrow.** It only extracts `product` (cartons). For a lead-qualification agent, consider adding fields for business type, estimated monthly volume, delivery location, purchase timeline, callback time, email, and a lead-quality summary or score.
4. **Business name is never asked.** The qualification summary expects it, but the flow doesn't include a question for it.
5. **Quantity unit mismatch.** The prompt asks about monthly stock volume, while the analysis field counts cartons. Align the wording or unit.
6. **Transfer behavior.** Cold transfer means the human receives no context. Consider a warm transfer, or have the agent summarize the lead before transferring.
7. **High interruption sensitivity (0.9).** This can make Aashi stop talking on small noises. Test on real phone lines and tune if needed.
8. **No knowledge base.** Product and pricing questions are all deflected to a specialist. Attaching a basic product and delivery-area FAQ would let Aashi answer more on her own.
9. **No caller-consent or AI disclosure line.** Check local regulations for outbound calling and AI disclosure. The `handbook_config` section currently has no AI disclosure set.
10. **Contact memory updates are off.** Enable them if you want Aashi to remember returning prospects.

---

## Repository Contents

| File | Description |
|---|---|
| `Retell Aashi_Agent v0.json` | Exported Retell agent and LLM configuration (v0, unpublished) |
| `README.md` | This document |

> **Security note:** Don't commit real phone numbers, API keys or customer data to a public repository. Replace the transfer number with a placeholder before sharing the config.
