# 📩 Lead Qualification Workflow – n8n Automation

This repository contains a fully automated **lead qualification workflow** built in **n8n**.  
It classifies leads using an LLM, routes them based on intent, logs CRM entries, and notifies the sales team — all without manual intervention.

---

## ✨ Features

- ✅ Automatically triggers on new incoming Gmail leads  
- ✅ Extracts lead details (Name, Email, Company, Message)  
- ✅ Uses LLM (Gemini) to classify intent  
- ✅ Routes based on High / Medium / Low intent  
- ✅ High intent leads are added to a Google Sheet CRM  
- ✅ Medium/Low intent leads receive automated email follow-up  
- ✅ All leads logged for analytics/tracking  
- ✅ Real-time sales notifications via Slack  

---

## 🧠 Workflow Overview

```
Gmail Trigger
↓
Extract Lead Details
↓
LLM Intent Classification
↓
Switch Node (Branching Logic)
┌──────────────┴───────────────┐
│                              │
High Intent           Medium / Low Intent
↓                              ↓
Append to CRM Sheet    Send Auto-Reply Email
↓                                
Send Slack Notification 
Log to Analytics Sheet
```

## 🔧 Tech Stack

| Component        | Purpose                          |
|------------------|----------------------------------|
| n8n              | Workflow orchestration            |
| Gmail Trigger     | Detect new inbound leads         |
| LLM (OpenAI/GPT) | Intent classification             |
| JavaScript Node  | Normalization & data shaping      |
| Switch Node      | Conditional routing logic         |
| Google Sheets    | CRM + history logging             |
| Gmail Send Node  | Automated email replies           |
| Slack API        | Sales notifications               |

---

## 📊 CRM Sheet Structure

| Name | Email |  Message | 
|------|-------|----------|

This acts as a lightweight CRM. Can easily be replaced later with HubSpot, Pipedrive, or Airtable without workflow changes.

---

## 🧩 Key Nodes in the Workflow

| Node Name          | Role |
|-------------------|------|
| Gmail Trigger     | Starts the workflow |
| LLM Model         | Categorizes lead intent |
| Code (JavaScript) | Extracts & formats lead data |
| Switch            | Routes workflow by intent |
| Google Sheets     | CRM tracking |
| Gmail Send        | Auto follow-up email |
| Slack Notification| Sales alert |


## 👤 Author

**Priyansh Agarwal**  
Automation Engineer • AI/ML Developer