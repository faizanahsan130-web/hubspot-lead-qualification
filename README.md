# HubSpot Lead Qualification & CRM Sync

## Problem
Inbound inquiries from a website, email and WhatsApp sit in different places, wait for manual replies, and some are never answered or are filed wrong.

## Solution
An n8n workflow that captures each lead, classifies it with an AI agent, syncs qualified leads to HubSpot as a contact + deal, and sends anything unsure to human review instead of guessing.

## Tools
n8n, Google Gemini (swappable for OpenAI/Claude), HubSpot, webhooks.

## How it works
Webhook/manual capture → normalize → AI classification returns strict JSON (category sales/service/irrelevant, 0–100 confidence, summary, suggested reply) → confidence below 80 or unsure/irrelevant goes to human review (saved as contact marked `needs_review` when an email exists) → qualified leads upsert a HubSpot contact and create a deal.

## Setup
Import `workflow.json`, connect HubSpot OAuth2 and Gemini credentials in n8n, set the deal pipeline/stage to match your HubSpot, link the deal to the contact, then point your form/WhatsApp webhook at the workflow.

## Test status
Tested live on 7 Dec 2026: a sample qualified lead scored 92 and a HubSpot contact was created successfully. No client results claimed.


## Contact
Faizan Ahsan — Full Stack Developer, AI Automation and Web Developer
- Portfolio: https://faizanahsan.is-a.dev/
- LinkedIn: https://www.linkedin.com/in/faizan-ahsan-461680359/
- Email: ahsanfaizan170@gmail.com
