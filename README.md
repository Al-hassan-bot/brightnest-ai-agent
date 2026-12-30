# BrightNest AI Agent

A multi-channel AI agent connected to a Supabase CRM, built with n8n.

> **Project type:** BigBrains internship demo. This is a demo project built for learning and demonstration — it is **not paid client work**, and BrightNest is the demo scenario used for the build.

🎥 **Demo video (Loom):** https://www.loom.com/share/8aff2a0a0df0477ca5c0de08b60befd6

🌐 **Portfolio:** https://alhassanportfolio.lovable.app

## The problem

When enquiries and customer messages arrive through more than one channel, it is easy for details to be scattered, duplicated or missed, and for follow-ups to depend on someone remembering to copy information into a CRM by hand. BrightNest explores how an AI agent workflow can receive an incoming message, understand what it contains, respond or route it appropriately, and keep a structured CRM record in Supabase so the conversation history stays organised in one place.

## How the workflow works

1. **Trigger** — The n8n workflow starts when a new message or enquiry arrives through one of the connected channels (for example, a webhook-style trigger from a messaging or form channel).
2. **Input** — The incoming payload contains the message content together with sender/contact details supplied by that channel.
3. **Transformation** — The workflow cleans and structures the input, and the AI agent interprets the message (for example, identifying the intent and extracting the key details needed for a reply and for the CRM record). Channel-specific fields are mapped into a consistent format.
4. **Action** — Based on the agent's output, the workflow prepares/sends the response through the appropriate channel and/or routes the enquiry for follow-up where a human reply is more suitable.
5. **Storage** — Contact and conversation details are written to the Supabase CRM tables, so enquiries from different channels are stored in one structured place rather than in separate inboxes.
6. **Failure handling** — If a step fails (for example, a missing field, an unavailable service or an unexpected payload), the workflow is designed to stop safely rather than write incomplete records, surface the error in the n8n execution log for review, and allow the failed execution to be checked and re-run after the cause is fixed. Inputs that cannot be confidently handled should be routed for human review instead of being answered automatically.

## Tools used

- **n8n** — workflow orchestration and the AI agent flow
- **Supabase** — CRM database/storage for contacts and conversation records
- **AI model/agent step** — message understanding and response generation within the workflow
- **Loom** — demo recording linked above

## Setup notes

This repository documents the demo; it does not contain live credentials. To recreate a similar setup you would need your own accounts and configuration:

1. Create an n8n instance (cloud or self-hosted) and build/import the workflow.
2. Create a Supabase project and design CRM tables for contacts and conversations/messages to match the fields your workflow sends.
3. Connect each messaging/form channel you want to support to the workflow trigger.
4. Add your own credentials inside n8n/Supabase (for example, Supabase and AI provider credentials) using each platform's credential store or environment variables.
5. Test with sample/demo messages first, check the records written to Supabase, and review the n8n execution logs before using any real data.

> ⚠️ **Never commit secrets:** do not put API keys, tokens, passwords or service-role keys in this repository, in workflow exports you share publicly, or in screenshots. Keep them in the credential store/environment variables of the platform that uses them, and rotate any key that has been exposed.

## Limitations

- This is an internship **demo**, not a production system and not paid client work; it has not been presented as a deployed client solution.
- Behaviour depends on the connected channels, the AI model used and the quality/completeness of the incoming message; ambiguous or sensitive enquiries still need human review.
- The workflow and CRM schema here are documented at a summary level — exact node configuration, channel integrations and table definitions would need to be adapted to a real use case.
- No performance, sales or customer results are claimed for this demo.

## About the author

Built by **Sheidu Kehinde (Al-hassan)**, AI Automation Specialist.

- Portfolio: https://alhassanportfolio.lovable.app
- LinkedIn: https://www.linkedin.com/in/sheidu-kehinde-a8b7142b6
- GitHub: https://github.com/Al-hassan-bot
