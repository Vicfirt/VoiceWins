# VoiceWins: AI-Powered Sales Voice Message Categorizer

VoiceWins is an automated n8n workflow designed to streamline the processing of voice messages received in Slack. It automatically transcribes, categorizes, and logs voice feedback into Airtable, enabling sales teams to respond faster and stay organized.

## 🚀 How it Works

1.  **Slack Integration**: Listens for new voice messages in Slack via a Webhook.
2.  **Audio Processing**: Downloads the audio file securely from Slack.
3.  **Whisper ASR**: Transcribes the audio into text using OpenAI's Whisper model (local or cloud-hosted).
4.  **AI Categorization**: Uses Perplexity AI (Sonar model) to analyze the sentiment, categorize the message (e.g., Deal Won, Feedback, Issue), and generate a brief summary.
5.  **Data Persistence**: Logs the transcription, category, summary, priority, and metadata into Airtable for tracking and action.

## 📸 Visuals

### 1. The Input (Slack)
![Slack Voice Message](screenshots/input-slack.png)
*A voice message is received in a designated Slack channel.*

### 2. The Automation (n8n)
![n8n Workflow](screenshots/workflow.png)
*The n8n workflow orchestrates audio downloading, Whisper ASR transcription, and Perplexity AI analysis.*

### 3. The Outcome (Airtable)
![Airtable Result](screenshots/outcome.png)
*The transcribed, summarized, and categorized message is automatically logged in Airtable for the sales team.*

## 🛠 Tech Stack

*   **n8n**: Workflow automation and orchestration.
*   **Slack**: Source of voice messages.
*   **Whisper (ASR)**: Speech-to-text transcription.
*   **Perplexity AI (LLM)**: Intelligent categorization and summarization.
*   **Airtable**: Database for centralized feedback management.

## 📋 Prerequisites

To run this workflow, you will need:
*   An **n8n** instance.
*   A **Slack App** with `files:read` and `channels:history` scopes.
*   A **Perplexity AI API Key**.
*   An **Airtable** account and a base with the following fields: `Transcription`, `Category`, `Summary`, `Sender`, `Timestamp`, `Audio URL`, `Priority`.
*   A **Whisper ASR service** running (e.g., [whisper-asr-webservice](https://github.com/ahmetoner/whisper-asr-webservice)).

## ⚙️ Setup

1.  **Import the Workflow**: Import the `VoiceWinsWorkflow.json` file into your n8n instance.
2.  **Configure Credentials**:
    *   **Slack**: In the **HTTP Request** node, replace `YOUR_SLACK_BOT_TOKEN` in the headers with your actual Slack Bot User OAuth Token (usually starts with `xoxb-`).
    *   **Perplexity AI**: In the **HTTP Request2** node, click on "Authentication" and create a new "Header Auth" credential. Alternatively, use the existing Bearer Auth and paste your Perplexity API key.
    *   **Airtable**: In the **Create a record** node, create a new "Airtable Personal Access Token" credential and paste your Airtable token. Ensure the token has `data.records:write` scope for the specific base.
3.  **Update URLs**:
    *   Update the ASR service URL if it's not running at `http://whisper-asr:9000`.
4.  **Activate**: Turn on the workflow and point your Slack Webhook to the n8n Webhook URL.

> **Note on Security**: Never commit your actual API keys to a public repository. This project uses placeholders like `YOUR_SLACK_BOT_TOKEN` to prevent accidental exposure.

## 🔑 Required API Keys & Where to Find Them

| Service | Key Needed | Where to find |
| :--- | :--- | :--- |
| **Slack** | Bot User OAuth Token | [Slack API Dashboard](https://api.slack.com/apps) > Your App > OAuth & Permissions |
| **Perplexity** | API Key | [Perplexity Settings](https://www.perplexity.ai/settings/api) |
| **Airtable** | Personal Access Token | [Airtable Builder Tokens](https://airtable.com/create/tokens) |

## 📊 Categorization Logic

The AI automatically classifies messages into:
*   **Deal Won**: Success stories and closed sales.
*   **Client Feedback**: Direct input from customers.
*   **Team Update**: Internal communications.
*   **Problem/Issue**: Urgent blockers or technical difficulties.
*   **Question**: General inquiries.
*   **Other**: Miscellaneous content.

---
*Created as part of a portfolio project to demonstrate AI integration and workflow automation.*
