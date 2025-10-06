# WhatsApp GPT Chatbot (n8n + Twilio + OpenAI)

**Author:** Ganesha G S  
**Date:** October 6, 2025

This repository contains the documentation and exported workflow for a production-ready **WhatsApp chatbot** built with **n8n (agentic AI)**, **Twilio WhatsApp API**, and **OpenAI GPT-4.1 mini**. The technical design document is included in `docs/WhatsApp-GPT-Chatbot.pdf`. :contentReference[oaicite:2]{index=2}

## What’s included
- `n8n/workflow_export.json` — exported n8n workflow (credentials redacted).
- `docs/screenshots/` — UI screenshots of the n8n canvas and sample messages.

## Architecture (high-level)
- Twilio receives WhatsApp messages → forwards to n8n webhook.  
- n8n routes the message, uses an **AI Agent** (OpenAI Chat Model) for NLU & response generation.  
- Responses are formatted and sent back via Twilio.  


## How to reproduce locally / in your account
1. Import `n8n/workflow_export.json` into your n8n instance (Workflows → Import).  
2. In n8n, create credentials for:
   - OpenAI (API key)
   - Twilio (Account SID, Auth Token, WhatsApp-enabled number)
3. Re-link the workflow nodes to your credentials (the JSON uses placeholders for security).  
4. Update environment variables & any webhook URL in Twilio to point to your n8n webhook endpoint.  
5. Test: send a WhatsApp message to the Twilio sandbox number (or your production Twilio number).  
6. Check logs and `docs/screenshots/` for examples.

## Security note
**Do not** commit any credentials or OAuth tokens. The included `n8n/workflow_export.json` has credentials redacted. If you accidentally commit secrets, delete the repository and regenerate credentials immediately.

## License
MIT
