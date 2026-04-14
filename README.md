<p align="center">
  <img src="https://raw.githubusercontent.com/PatterAI/Patter/main/docs/patter-logo-banner.svg" alt="Patter" width="300" />
</p>

# Patter: Tool Calling

Webhook-backed function calling -- let your agent look up customers, create tickets, and call any external API during a live phone call.

> Part of the [Patter](https://github.com/PatterAI/Patter) Voice AI SDK.

## Prerequisites

- [Twilio](https://www.twilio.com/) account with a phone number
- [OpenAI](https://platform.openai.com/) API key with Realtime access

## Quick Start

### Python

```bash
cd python
cp ../.env.example .env   # fill in your keys
pip install -r requirements.txt
python main.py
```

### TypeScript

```bash
cd typescript
cp ../.env.example .env   # fill in your keys
npm install
npx tsx main.ts
```

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `OPENAI_API_KEY` | Yes | OpenAI API key with Realtime access |
| `TWILIO_ACCOUNT_SID` | Yes | Twilio account SID |
| `TWILIO_AUTH_TOKEN` | Yes | Twilio auth token |
| `TWILIO_PHONE_NUMBER` | Yes | Your Twilio phone number (E.164) |
| `WEBHOOK_URL` | No | Public URL for webhooks (auto-tunneled if omitted) |

## What This Demonstrates

- Defining tools with `webhookUrl` to delegate execution to your backend
- Agent using tools during live phone calls
- `Patter.tool()` helper for building tool definitions
- CRM lookup + support ticket creation as example tools

## Next Steps

- [Inbound Agent](https://github.com/PatterAI/patter-inbound-agent) — answer calls with AI
- [Outbound Calls](https://github.com/PatterAI/patter-outbound-calls) — place calls with AMD
- [Custom Voice](https://github.com/PatterAI/patter-custom-voice) — pipeline mode with Deepgram + ElevenLabs
- [Full documentation](https://docs.getpatter.com)
- [All templates](https://github.com/PatterAI/Patter#templates)

## License

MIT
