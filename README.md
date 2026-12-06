# AI Sales CRM Chatbot (n8n)

An AI-powered sales chatbot built with n8n. It answers product
questions from a Google Sheet and saves qualified leads automatically.

## Features
- Chat trigger with conversation memory
- Google Gemini as the LLM
- Reads products and prices from Google Sheets (no made-up prices)
- Saves leads (name, email, phone, requirement, date) to a Leads sheet

## Tech stack
n8n, Google Gemini, Google Sheets API, OAuth 2.0

## Screenshots
![Workflow](screenshots/workflow.png)
![Chat demo](screenshots/chat-demo.png)
![Leads sheet](screenshots/leads-sheet.png)

## Setup
1. Install n8n (`npx n8n` or Docker).
2. Import `sales-crm-chatbot.json` (Workflow menu, Import from File).
3. Create a Google Sheet with two tabs:
   - **Leads**: Name, Email, Phone, Requirement, Date
   - **Products**: Product, Description, Price
4. Add your Gemini API key and Google Sheets credentials in n8n.
5. In both Google Sheets nodes, replace `YOUR_GOOGLE_SHEET_ID` with
   your sheet's ID (the text between `/d/` and `/edit` in its URL).
6. Open the chat and test.

## Author
Ankush Roy
