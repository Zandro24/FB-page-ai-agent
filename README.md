# Facebook Page Messenger AI Agent

An n8n workflow that answers Facebook Page messages using an AI model and a Google Doc as its source of information. It can also send a small number of automatic follow-ups when a conversation goes quiet.

## What the workflow does

- Receives Messenger webhook events and verifies Meta's webhook challenge.
- Replies to incoming messages using the connected Google Doc and responds in the customer's language.
- Checks for due follow-ups every 10 minutes. Follow-ups are scheduled around 2, 10, and 23 hours after the customer's last message, subject to Meta's messaging window and the quiet hours configured in the workflow (10 PM–7 AM Philippine time).
- Stops follow-ups when the customer replies, opts out, the AI escalates the conversation, the customer is unavailable, or the page owner replies from the inbox. An owner reply pauses the bot for 12 hours.
- Includes optional Telegram nodes for owner alerts and 3-day/7-day reminders. They are disabled by default. The 3-day/7-day items are reminders for the owner, not messages to customers.

## Requirements

- An n8n instance that can receive public HTTPS webhooks and run on a reliable schedule.
- A Meta app with Messenger and Webhooks configured, plus a Facebook Page the app can access.
- Credentials for an AI provider used by the workflow (Groq and/or OpenRouter), Google Docs, and a Facebook Page access token.
- A Google Doc containing the approved business information the chatbot should use. The workflow is configured to read the document referenced in its `Get a document` node; replace that document with your own.
- A Telegram bot and chat credential only if you want the optional Telegram notifications.

## Import and configure

1. In n8n, choose **Workflows → Import from File** and select `FB page AI-Agent.json`.
2. Open the imported workflow and connect credentials to the relevant nodes:
   - **Google Docs** on `Get a document`.
   - **Groq** and/or **OpenRouter** on the chatbot and follow-up model nodes. Configure at least one model for each AI path you intend to use.
   - **Facebook Page Token** (Header Auth) on `Get User Profile`, `Get Name Fallback`, `Send Reply to Customer`, and `Send Follow-up`. Use a valid Page access token with the permissions required by your Meta app. Do not put tokens directly in workflow code or commit them to this repository.
   - **Telegram** nodes only if you enable the optional notifications.
3. Set `Get a document` to the Google Doc that contains your current FAQ, services, prices, policies, and other approved answers. Give the Google credential access to that document.
4. Review the workflow's business-specific settings and prompts before activation. In particular, check the AI instructions, escalation wording (`[[HUMAN]]`), follow-up schedule, quiet hours, and reminder details.
5. Save the workflow. In the `Messenger Webhook` node, copy the **Production URL**. In your Meta app's Webhooks configuration, set the callback URL to that URL and use the verify token expected by the workflow's `Verify Token?1` node. Subscribe the Page to both `messages` and `message_echoes`; message echoes let the workflow detect owner replies from the Page inbox. Complete Meta's webhook verification and subscribe the intended Page.
6. Activate/publish the workflow in n8n. Test with a Page message from an account allowed by the Meta app. Test executions do not provide the persistent production contact state used by the follow-up scheduler.

## Optional Telegram notifications

The `Telegram - Alert Owner1` and `Telegram - Remind Owner1` nodes are off by default. To use them, configure their Telegram credentials and destination, inspect the messages, then enable the nodes and confirm the workflow paths are connected as intended. Alerts cover escalation, AI failures, and token issues; reminders cover the 3-day/7-day owner reminders.

## Important behavior and limits

- The chatbot is intended to answer from the configured Google Doc. Keep that document accurate and up to date.
- Follow-ups are attempted at approximately 2, 10, and 23 hours. The workflow checks every 10 minutes and avoids sending during 10 PM–7 AM Philippine time. Meta's messaging rules and permissions still apply; do not treat follow-ups as guaranteed delivery.
- Three-day and seven-day reminders are for the owner because automated customer messaging may be outside Meta's allowed messaging window.
- Contact and follow-up state is stored in n8n workflow static data. The workflow notes that this state expires after 10 days and can be lost if n8n resets or the workflow data is cleared.
- While the Meta app is in Development mode, only people with a role on the app can use it. Follow Meta's current review and permission requirements before serving customers.
- Keep credentials in n8n's credential store. Never commit access tokens, API keys, passwords, or customer data.

## Troubleshooting

- **Webhook verification fails:** Confirm the production callback URL, the verify token checked by `Verify Token?1`, and that the workflow is active and reachable over HTTPS.
- **Incoming messages do not trigger:** Confirm the Page is subscribed to the app and that `messages` is enabled in Meta Webhooks. Enable `message_echoes` too if owner-reply detection is needed.
- **No AI response:** Review the n8n execution for credential errors, model availability, and Google Doc access. Confirm the AI model credentials are selected on the relevant nodes.
- **Messages fail to send:** Check the Facebook Page token credential, token validity, Meta permissions, recipient eligibility, and the current messaging window. Optional Telegram alerts can report some token and AI failures when enabled.
- **Follow-ups are missing:** Confirm the workflow is active, production data is present, the contact is still eligible, and the scheduler is not within quiet hours. Follow-ups stop when a customer replies, opts out, escalates, becomes unavailable, or the owner replies.

## Files

- `FB page AI-Agent.json` — n8n workflow export.
- `FB Page AI-Agent.png` — workflow image.
