# Automated Hacker News AI Brief Generator (n8n Workflow)

An automated end-to-end workflow built using **n8n** that fetches top technology updates via an RSS feed, analyzes and summarizes them using **Google Gemini AI**, and delivers an executive brief directly to your inbox via **Gmail**.

## 🚀 Workflow Architecture

1. **Schedule Trigger**: Automatically initiates the workflow on a weekly schedule.
2. **HTTP Request**: Pulls the latest feed data from the Hacker News RSS endpoint (`https://news.ycombinator.com/rss`).
3. **Basic LLM Chain & Google Gemini Chat Model**: Processes the incoming data and summarizes the top 3 major trends or stories in a professional format.
4. **Gmail (Send a message)**: Delivers the synthesized AI brief straight to the designated email inbox.

## 📂 Files Included
* `My workflow.json`: The complete export file of the n8n automation pipeline.
