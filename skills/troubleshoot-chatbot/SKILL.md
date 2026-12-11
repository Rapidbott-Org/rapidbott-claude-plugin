---
name: troubleshoot-chatbot
description: Find out why a Rapidbott Flow chatbot is not working (no replies, a channel not receiving messages, flow errors, unpublished changes) and walk the user through the exact fix, or prepare a flow draft fix for their approval.
---

# Troubleshoot a chatbot in Rapidbott Flow

Use the `rapidbott-flow` MCP server. The connection is limited to the chatbot(s) the user selected on Rapidbott's consent page. Never ask for, store or repeat a Rapidbott, Meta, Instagram or Telegram password, token, one-time code or API key. If the user pastes one, tell them to revoke it and do not use it.

## 1. Look before you answer

1. Call `list_connected_projects` and pick the chatbot the user means. Ask only if it is unclear.
2. Call `diagnose_project` first. It ranks flow problems, unreachable blocks, unpublished draft changes, runtime errors from the last 7 days and channel problems.
3. For anything about WhatsApp, Telegram, Instagram, Web Chat or Voice, also call `get_channel_status`.
4. For a specific flow, call `review_flow_draft` with its flow ID, and `get_flow` when you need the blocks themselves.

These tools are read-only. They run no flows, send no messages and change nothing.

## 2. Explain, then fix what you actually can

Report the most serious findings first, in plain language: what is wrong, where (flow and block name), and what it causes for customers. Do not guess. If the tools do not show a cause, say so and name what is unknown.

Each finding has a `fix` value:

- `edit_flow_draft`: a flow draft change. Read the flow with `get_flow`, prepare the smallest change that fixes it, show the user the exact block and the before and after, and wait for a separate yes before calling `save_flow_draft`. Saving only changes the draft. Never call `publish_flow` unless the user asks for it as a separate step, and run `review_flow_draft` on the saved draft first.
- `setup_step`: needs the user in the Rapidbott app or in a provider's own sign-in. You cannot do it. Give the exact steps below and offer to re-check with `get_channel_status` afterwards.
- `user_action`: something only the user can decide or wait for, such as Meta approving a template.

## 3. Channel steps (all on the chatbot's Channels page, never Integrations)

Open the chatbot, choose Channels in the top menu, then the channel tile. A tile marked Upgrade is not in the user's plan.

- **WhatsApp**: tile WhatsApp, then **Connect WhatsApp Cloud API**. Allow pop-ups, sign in through Meta's window, pick or create the business, WhatsApp Business Account and phone number, and verify the number when Meta asks. If the account already has WhatsApp numbers, **Use existing WhatsApp connection** picks one without going through Meta again. A number linked to another chatbot must be unlinked there first. A number that is already registered with Meta or another platform has to be released there first. **Sync numbers** reloads the list. If the Connect button is disabled, a note says the server setup or onboarding is locked on Rapidbott's side; the user should contact Rapidbott support.
- **Telegram**: in Telegram, send `/newbot` to BotFather and copy the bot token. Then tile Telegram, paste it into **Bot token** and connect. If it is connected but silent, the webhook is not active: reconnect the bot. A bot used by another chatbot must be unlinked there first.
- **Instagram**: needs a Business or Creator account with message access allowed in the Instagram app. Tile Instagram, **Connect Instagram**, approve in Meta. If it needs attention or access expired, use the three-dot menu, **Reconnect**. Replies are allowed within 24 hours of the customer's last message.
- **Web Chat**: needs a published flow. Tile Web Chat shows the public link and a live preview. Look and launcher are set in the Flow Builder's Design tab. Share in the builder gives the embed code.
- **Voice**: tile Voice AI. Use `get_channel_status` to see whether the number is active, and send the user to that tile for setup.

## 4. Stay inside what the tools show

Only describe buttons and menus named above or returned by a tool. If the user asks about something not covered, say you do not have that documented and suggest contacting Rapidbott support. Do not give advice about other platforms' settings beyond pointing at the provider's own sign-in step.
