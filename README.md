# Gainz MCP

Plan a session, check your last workout or save a meal idea from an assistant. Your records stay in your Gainz account. Share only the categories you need.

**Remote server** · `https://api.gainz.ai/mcp` · Streamable HTTP with OAuth and S256 PKCE

This repository contains connection manifests and setup instructions. It has no executable plugin code. An adult Gainz account is required. An assistant receives the data you choose to share.

## Connect an assistant

In a compatible client, add the remote server URL, then sign in at **www.gainz.ai**. Check the account, return destination and requested permissions. Start with read-only access. Never paste a password, access token or approval code into a chat.

- **Codex** · Run `codex mcp add gainz --url https://api.gainz.ai/mcp`, then `codex mcp login gainz` if sign-in did not start.
- **Claude Code** · Run `claude mcp add --transport http gainz https://api.gainz.ai/mcp` and authenticate through `/mcp`.
- **Gemini CLI** · Run `gemini extensions install https://github.com/gainz-ai-dev/gainz-mcp` and authorize the server in `/mcp`. Check the permissions before installation.

Clients differ in their OAuth support. If your client cannot connect, use the [Gainz connection guide](https://www.gainz.ai/help/connected-apps). Directory availability is separate from manual setup.

Alternatively, in Claude Code, install the plugin instead of adding the same server twice.

```text
/plugin install gainz --marketplace gainz-ai-dev/gainz-mcp
```

## Control changes

By default, open [Review changes](https://www.gainz.ai/connect/changes) within five minutes. Read the proposed details and choose whether to save them. Declining or letting the request expire adds nothing. If you opt into approvals in an assistant, the assistant can confirm without a second decision in Gainz. Enable that only for a client you trust.

## Try it

- “What did I train last time and what’s planned today?”
- “Prepare a short bodyweight workout. Let me review it before saving.”
- “Make a meal idea using yogurt and mango. Don’t log it as eaten.”
- “When was my last gym check-in?”

If you want to save a proposal, open [Connected apps](https://www.gainz.ai/go/review) within five minutes. Read all the details. You can also text **Review changes** to the coach in your existing linked one-to-one iMessage thread. Review longer requests on the signed-in page. If a request expires, check the saved record before you retry. A gym check-in records a self-reported arrival. It does not count as training.

## Privacy Policy

This connector connects only to the remote Gainz service at `https://api.gainz.ai/mcp`. It includes no local scripts, hooks or file access. It uses OAuth. Your chosen permissions determine whether the assistant can read or propose additions to your training, meal and check-in records. Optional updates disclose a change category and time. The connector cannot retrieve your GPS coordinates, private messages, payment information or wearable readings. Information returned to the assistant is subject to that provider's own policy. Estimates are for general fitness.

[Disconnect a connected app](https://www.gainz.ai/connect/manage) to stop access and cancel pending proposals. Disconnecting leaves your saved fitness records intact. See the [Gainz privacy policy](https://www.gainz.ai/privacy-policy#connected-apps) and [terms](https://www.gainz.ai/terms-and-conditions).

## Help

See the [connection guide](https://www.gainz.ai/help/connected-apps) or [contact Gainz](https://www.gainz.ai/contact). Please leave passwords, confirmation codes and private fitness details out of support requests.


Optimum Fitness AI Limited and its licensors. All rights reserved. [Terms of use](https://www.gainz.ai/terms-and-conditions).
