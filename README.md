# Enterprise AI Personal Assistant

An autonomous, multi-agent personal assistant built using **n8n** and **OpenRouter**. This system acts as a centralized productivity hub, capable of understanding natural language commands to independently route tasks, search the web, and interact with Google Workspace APIs.

## 🧠 System Architecture
The assistant is designed with an agentic workflow where the core LLM acts as the brain, dynamically selecting which tools to use based on the user's prompt. It maintains conversational memory to handle multi-turn interactions.

![Full Workflow Architecture](images/workflow-architecture.png)
*Figure 1: Complete n8n workflow showcasing the routing logic, memory buffer, and tool clusters (Gmail, Calendar, Expense Tracking, Notes, Google Search).*

## ✨ Key Features
* **Dynamic Tool Calling:** The AI automatically detects intent and triggers the correct API (e.g., booking a meeting vs. searching the web).
* **Google Workspace Integration:** 
  * **Calendar:** Reads schedules and creates new events with automatic timezone handling.
  * **Gmail:** Fetches unread messages and drafts emails.
* **Automated Expense & Task Tracking:** Integrates with Google Sheets to log expenses and manage daily tasks.
* **Real-time Web Research:** Utilizes SerpApi to pull live data from the internet when local knowledge is insufficient.
* **Conversational Memory:** Context-aware responses using Window Buffer Memory.

## 🚀 Execution & Processing
The agent provides a clean chat interface while executing complex backend logic. Below is an example of the agent successfully parsing a natural language command ("add the events in calendar on 10 May 2026 at 5 pm Online meeting") and executing the `Calendars` tool.

![Calendar Execution](images/calendar-execution.png)
*Figure 2: Successful execution log demonstrating the agent mapping the input to the Google Calendar API.*

![Chat Logic](images/chat-logic.png)
*Figure 3: The agent's conversational UI demonstrating memory and logic boundaries (e.g., requesting specific Sheet IDs for expense tracking).*

## 🛠️ Tech Stack
* **Workflow Engine:** n8n (Self-hosted)
* **LLM Provider:** OpenRouter (GPT-4 / Claude 3)
* **APIs & Integrations:** Google Calendar API, Gmail API, Google Sheets API, SerpApi
* **Tunneling (Optional):** ngrok (for external webhook access)

## ⚙️ Local Setup
To run this workflow locally:
1. Install [n8n](https://n8n.io/) via npm or Docker.
2. Import the `workflow.json` file (if provided in this repo) into your n8n instance.
3. Configure your credentials for OpenRouter and Google Cloud (OAuth2).
4. Execute the workflow and open the "Test Chat" interface.

---
**Author:** Ashish Choudhary
