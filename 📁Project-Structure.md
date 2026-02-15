## 📂 Project Structure
Most users will primarily interact with:

- `server.py` (backend logic)
- `index.html` (chat interface)

All other files support AWS deployment, logging, and infrastructure configuration.

---

## Project Overview

This implementation demonstrates a general-purpose chatbot data pipeline designed for embedding free-form human–AI conversations within online surveys and securely logging those conversations to AWS S3.

The architecture supports a multi-part survey workflow:

- **Part One:** Survey responses generate contextual variables (for example, `stimuli`) that are passed to the chatbot as query parameters.
- **Part Two:** Participants engage in a naturalistic, free-form conversation with the chatbot embedded directly in the survey interface.
- **Part Three:** Participants complete post-chat survey questions.

Survey metadata, including `participant_id` and `response_id`, are passed to the backend and included in the log file. This ensures each conversation can be reliably linked to its corresponding survey response.

All conversations are structured and uploaded to AWS S3 for secure storage and later analysis.

---

## Columns Logged in S3 CSV Files

Each conversation log includes:
`timestamp` | `model` | `participant_id` | `response_id` | `stimuli` | `system_prompt`| |`user_input` | `bot_reply`

Logs are stored in AWS S3 using structured file naming conventions.

---

## Project Files

`app/backend/server.py`
- **What it does:** Runs the Flask server, handles API requests, communicates with OpenAI, and coordinates logging.
- **Used where:** Deployed on AWS EC2.
- **Notes:** This is the main application entry point.


`app/backend/s3_logger.py`
- **What it does:** Handles CSV formatting and uploads logs to AWS S3 using boto3.
- **Used where:** Called by the backend server.
- **Notes:** Requires proper IAM permissions.


`app/frontend/index.html`
- **What it does:** Displays the chat interface that participants interact with.
- **Used where:** Served by the Flask backend and embedded into Qualtrics via iframe.
- **Notes:** Controls layout and user interaction.


`requirements.txt`
- **What it does:** Lists Python dependencies required for the application.
- **Used where:** Installed on the EC2 instance.
- **Notes:** Installed using `pip install -r requirements.txt`.


`.env.example`
- **What it does:** Template for required environment variables.
- **Used where:** Copied to `.env` on the EC2 instance.
- **Notes:** Do not commit real API keys.


`infrastructure/`
- **What it does:** Contains AWS setup documentation and configuration examples.
- **Includes:**
  - EC2 setup guide
  - IAM policy examples
  - S3 bucket configuration
  - Cloudflare tunnel setup
- **Notes:** Supports secure deployment and configuration.

---
## 🛠 Tech Stack

| Component | Technology |
| :--- | :--- |
| **Frontend** | HTML, CSS, JavaScript (`index.html`) |
| **Backend** | Python + Flask (`server.py`) |
| **Model** | OpenAI `gpt-4o-mini` or `gpt-4o` |
| **Storage** | AWS S3 (CSV logging via boto3) |
| **Hosting** | AWS EC2 |
| **Public Access** | Cloudflare Tunnel (or secure reverse proxy) |
| **Survey Integration** | Qualtrics iframe embedding |

---
