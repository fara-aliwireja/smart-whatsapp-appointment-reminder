# 📲 Smart WhatsApp Appointment Reminder

An AI-powered appointment reminder system built with n8n, Google Sheets, OpenAI, and the WhatsApp Cloud API.
Automatically sends personalized WhatsApp reminders one day before customer appointments and updates the booking status after successful delivery.

## 📸 Screenshots

### Workflow

![Workflow](Smart%20WhatsApp%20Reminder%20-%20workflow.png)

### Google Sheets

![Google Sheet](sheets.png)

### WhatsApp Reminder

![WhatsApp](Smart%20WhatsApp%20Reminder%20-%20chat.png)

## Problem

Many small businesses still remind customers manually through WhatsApp.
This process is repetitive, time-consuming, and often forgotten, leading to missed appointments and revenue loss.

## Solution

This workflow automatically:
- Reads appointments from Google Sheets
- Checks appointments scheduled for tomorrow
- Generates a personalized reminder using AI
- Sends the reminder via WhatsApp Cloud API
- Updates the reminder status after successful delivery

## Features

- 📅 Daily scheduled automation
- 📄 Google Sheets integration
- 🤖 AI-generated reminder messages
- 💬 WhatsApp Cloud API integration
- ✅ Automatic status update
- ⏰ Reminder sent exactly H-1

## Workflow
Schedule Trigger
        │
Google Sheets
        │
Filter Pending
        │
Filter Tomorrow
        │
OpenAI
        │
WhatsApp API
        │
Update Sheet

## Tech Stack

- n8n
- Google Sheets
- OpenAI API
- Meta WhatsApp Cloud API
- HTTP Request

## Installation

1. Clone repository
2. Import workflow into n8n
3. Connect Google Sheets credentials
4. Connect OpenAI API
5. Connect WhatsApp Cloud API
6. Update environment variables
7. Execute workflow

## Future Improvements

- Customer confirmation replies
- Appointment rescheduling
- Multi-language reminders
- CRM integration
- Google Calendar sync
- Retry mechanism

## Author

Fara Aliwireja

LinkedIn: [linkedin.com](https://www.linkedin.com/in/faranabila/)

Portfolio: https://fara-aliwireja.framer.website/
