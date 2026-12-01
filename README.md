# n8n AI Agents and Automations

A portfolio of n8n workflows for customer support, document retrieval, recruiting, outreach, and chat-based assistants. Each JSON export includes the workflow canvas, node settings, and connections, so you can inspect the design by importing it into n8n.

## Workflows

| Workflow | What it does |
| --- | --- |
| [AI Lead Generation and Cold Email Outreach](AI_Powered_Lead_Generation_Cold_Email_Outreach.json) | Takes lead criteria from a form, uses OpenAI to turn them into Apify scraper inputs, filters the results by email status, and uses Anthropic to write personalized outreach that Gmail sends. |
| [E-commerce Customer Support Agent](Customer_Support_Agent_for_E_commerce_store.json) | Classifies incoming Gmail messages and drafts replies to support requests using a knowledge base indexed from Google Drive into Supabase. A reviewer approves sending or rejects the draft for revision. |
| [Instagram Content Research and Caption Drafting](Instagram_Parasite_That_Creates_Viral_Content.json) | Fetches Instagram posts through Apify, scores their relevance, rewrites selected captions, and emails them for approval. Approved drafts go into Google Sheets for later use. |
| [Multi-Agent System](Multi_Agent_System.json) | A chat-based manager delegates to contacts, email, and tasks agents. They can look up and add contacts, send messages through Gmail, and create or update task records in Google Sheets. |
| [Resume Screening Agent](Resume_Screening_Agent.json) | Accepts a résumé through an n8n form, stores it in Drive, and compares its text with a job description. It emails the applicant a confirmation and logs a structured screening summary in Sheets for review. |
| [Self-Learning AI Agent](Self_Learning_AI_Agent.json) | Combines recent chat history with preferences stored in Google Sheets. The agent can save new details and retrieve them in later conversations. |
| [Simple RAG Agent](Simple_RAG_Agent_Build_.json) | Watches a Drive folder, embeds new documents with OpenAI, and stores them in Supabase. A chat agent retrieves relevant excerpts to answer questions from the indexed material. |
| [Web Scraping](Web_Scraping.json) | Demonstrates manually triggered scraping with Firecrawl and includes a separate HTTP Request and HTML extraction example on the canvas. |
| [Working with OpenRouter](Working_with_OpenRouter.json) | Uses a routing agent to classify each chat request and select an OpenRouter model. A second agent uses the selected model to answer the original query. |
| [Single-Agent Workflow](single_agent_workflow.json) | Uses one chat agent with conversation memory, Google Sheets contact tools, and Gmail. It can look up or update contacts and send email to people listed in the sheet. |
| [Customer Support AI RAG Agent](Customer_Support_AI_RAG_Agent.json) | An empty export retained for reference. The e-commerce support and Simple RAG workflows contain the implemented examples. |

## Run a workflow

1. Import the JSON file into your n8n instance.
2. Connect your own credentials in the relevant nodes. Select your Drive files and folders, spreadsheets and tabs, and Supabase tables as applicable. Replace approval email placeholders and update the spreadsheet ID in the multi-agent workflow's task-sheet HTTP request.
3. Run the workflow with sample data and a test mailbox before activating it. Several workflows can send real emails or write to external services once configured.
