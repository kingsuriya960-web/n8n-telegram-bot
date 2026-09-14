# Setup & Credential Guide: n8n Multi-Modal AI Telegram Assistant Workflow

This document details all required API keys, environment variables, and authentication configurations needed to run this n8n automation.

## 🗝️ Required Credentials

| Service / API | Environment Variable / Credential Name | Description |
| :--- | :--- | :--- |
| **TELEGRAM** | `TELEGRAM_BOT_TOKEN` | Telegram Bot API Token from @BotFather. |
| **OPENAI** | `OPENAI_API_KEY` | OpenAI API key for Whisper and GPT-4o. |

---

## ⚙️ Step-by-Step Configuration

1. **Create API Keys**: Obtain credentials for each service listed above.
2. **Add Credentials in n8n**:
   - Go to **Credentials** in n8n.
   - Add new credentials matching the service types.
3. **Testing**:
   - Execute each node individually to verify payload responses.
   - Trigger the workflow via test payload.
