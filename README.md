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
    *   Set up **Slack Auth** (Bearer Token) in the "HTTP Request" node.
    *   Add your **Perplexity API Key** in the "HTTP Request2" node.
    *   Configure your **Airtable** credentials in the final node.
3.  **Update URLs**:
    *   Update the ASR service URL if it's not running at `http://localhost:9000`.
4.  **Activate**: Turn on the workflow and point your Slack Webhook to the n8n Webhook URL.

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
