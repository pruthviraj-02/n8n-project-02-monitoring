# n8n Automation Monitoring

This project is a free self-hosted n8n workflow running on Railway.

## What it does
- Logs workflow errors into Google Sheets
- Generates a daily AI summary of errors
- Helps monitor n8n workflows in one place

## Tools used
- n8n
- Railway
- Google Sheets
- Groq AI

## Workflow summary
- **Error Trigger** catches workflow failures
- **Google Sheets** stores error logs
- **Schedule Trigger** runs daily
- **AI Agent** summarizes all errors
- **Google Sheets** saves the daily report

## Setup
1. Import the workflow JSON into n8n
2. Add your own Google Sheets credential
3. Add your own Groq credential
4. Update the Google Sheet ID
5. Activate the workflow

## Notes
- This project uses free tools only
- Credentials are not included in the JSON
- You need to connect your own accounts after import

## Screenshots
<img width="1319" height="739" alt="image" src="https://github.com/user-attachments/assets/7e527f00-749c-456f-9cf3-0bf2480bfcdc" />
