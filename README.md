# n8n Job Email Sorter

An AI automation built with **n8n** that reads my Gmail inbox, uses an **LLM (Groq)** to classify each job-search email, and logs the result to **Google Sheets**, so I can see interview invites and recruiter messages at a glance instead of digging through job alerts.

![Workflow](workflow.png)

## The problem
During my job search my inbox fills up with job alerts, application confirmations, rejections and, occasionally, the emails that really matter: interview invites and recruiters writing to me. Checking them by hand every day was slow and easy to miss.

## How it works
1. **Gmail Trigger** – polls my inbox on a schedule and picks up new emails.
2. **Basic LLM Chain + Groq Chat Model** – sends the sender, subject and preview of each email to an LLM with a prompt that classifies it into exactly one category:
   - `INTERVIEW` – interview or assessment invitation / scheduling
   - `RECRUITER` – a recruiter or employer writing to me personally
   - `REJECTION` – the company is not moving forward
   - `ALERT` – automated job alerts and recommendations
   - `OTHER` – anything else
3. **Google Sheets (Append row)** – writes Date, From, Subject and Category to a "Job Email Log" sheet.

## Tech used
- n8n (self-hosted in Docker)
- Gmail API, Google Sheets API, Google Drive API (Google Cloud OAuth 2.0 client)
- Groq LLM via n8n's LangChain nodes (Basic LLM Chain)
- n8n expressions to map data between nodes

## What I learned
- Setting up a Google Cloud project, OAuth consent screen, test users and an OAuth client for a self-hosted app
- Debugging real issues: a model that returned a safety score instead of text (wrong model choice), Fixed vs Expression mode in prompts, and a 403 error fixed by enabling the Google Drive API
- Designing a prompt that returns one clean category word so the output can be used directly in the next step

## Run it yourself
1. Run n8n: `docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n`
2. Open http://localhost:5678 and import `job-email-sorter.json` (menu ⋯ → Import JSON).
3. Create your own Google OAuth client (Gmail, Sheets and Drive APIs enabled) and a Groq API key, and add them as n8n credentials.
4. Create a Google Sheet with the headings **Date, From, Subject, Category** and select it in the Google Sheets node.

No credentials or API keys are stored in this repository.

## Next steps
- Send a notification when an email is classified as INTERVIEW or RECRUITER
- Extract interview date/time and company name with structured output
- Store results in Supabase instead of Google Sheets

---
Built by **Amina Nihala K** – [Portfolio](https://nihala32.github.io/) · [LinkedIn](https://linkedin.com/in/amina-nihala-670538222)
