# n8n AI Automation Hub 🤖

A massive, curated collection of **1000+ production-ready n8n and AI automation workflows** to supercharge your projects, businesses, and development.

[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Developer](https://img.shields.io/badge/Developer-ShaHiMei-orange)](https://github.com/ShaHiMei)
[![n8n Version](https://img.shields.io/badge/n8n-v1.0+-red.svg)](https://n8n.io/)

---

## 📖 Table of Contents
- [About](#-about)
- [How to Use](#-how-to-use)
- [Categories](#-categories)
- [Setting Up Credentials](#-setting-up-credentials)
- [Repository Statistics](#-repository-statistics)
- [Troubleshooting](#-troubleshooting)

---

## 🎯 About

**n8n AI Automation Hub** is an open-source library featuring over 1,000 free automation templates. Whether you are looking to build advanced LLM agents, automate your CRM, or create custom ETL pipelines, this repository provides ready-to-use blueprints to accelerate your workflow creation.

### 🌟 What is n8n?
[n8n](https://n8n.io/) is a powerful, node-based workflow automation tool. It allows you to connect various APIs, databases, and AI models seamlessly. Think of it as a highly flexible, self-hostable alternative to Zapier that gives you full control over your data.

---

## 🚀 How to Use

Since all workflows are hosted right here in this repository, deploying them to your n8n instance is incredibly easy:

### 1. Find a Workflow
Navigate to the `/workflows` folder in this repository and choose any `.json` file that matches your needs.

### 2. Copy the JSON Content
* Click on the workflow file.
* Click the **"Raw"** button in the top right of the file view, or simply click the **Copy icon** to copy the entire JSON content to your clipboard.

### 3. Import into n8n
* Open your **n8n Dashboard**.
* Use the universal shortcut: `Ctrl + I` (or `Cmd + I` on Mac).
* Alternatively, click on the **Import from File/URL** option in the top-right menu.
* Paste the copied JSON. The entire node structure will appear instantly!

### 4. Configure & Activate
* Double-click on nodes that require credentials (like OpenAI, Google, or GitHub) and link your accounts.
* Click **Test Step** or **Execute Workflow** to ensure everything runs smoothly.
* Flip the toggle to **Active** to let it run automatically.

---

## 📂 Categories

The workflows in this hub cover a wide range of automation scenarios:

### 🤖 AI & Machine Learning
* **LLM Agents & Chains:** OpenAI, Anthropic, and Google Gemini implementations.
* **RAG Pipelines:** Vector database integrations (Pinecone, Qdrant) for custom knowledge bases.
* **Content Generation:** Automated blogging, SEO copywriting, and social media scheduling.

### 📊 Data Processing & ETL
* Advanced data synchronization between databases (PostgreSQL, MySQL, MongoDB).
* Google Sheets & Notion automated syncing.
* File conversion, parsing, and automated reporting.

### 🌐 Web Automation & Scraping
* Web scraping triggers and headless browser integrations.
* Webhook handling and custom API routing.
* E-commerce automations (Stripe, Shopify, WooCommerce).

### 📧 Communication & CRM
* Automated Email sorting, AI drafting, and auto-responders.
* Chatbot creation for Telegram, Discord, and WhatsApp.
* CRM updates (HubSpot, Salesforce, Pipedrive).

---

## 🔑 Setting Up Credentials

Most AI workflows require valid API keys. Here is where you can get them:

* **Google Gemini:** Generate keys via [Google AI Studio](https://aistudio.google.com/).
* **OpenAI:** Create your tokens at the [OpenAI Platform](https://platform.openai.com/).
* **Anthropic Claude:** Get your API keys through the [Anthropic Console](https://console.anthropic.com/).

---

## 📊 Repository Statistics

* **Total Workflows:** 1,000+
* **Format:** Raw n8n JSON compatible
* **Complexity:** Ranging from Simple (Single utility) to Complex (Multi-agent setups)
* **Licensing:** 100% Free and Open Source under the MIT License

---

## 🛠️ Troubleshooting

* **Workflow won't import?** Make sure you copied the *entire* JSON object, including the opening `{` and closing `}` brackets. Ensure your n8n instance is updated to v1.0 or higher.
* **Nodes showing errors?** This usually means a credential is missing or an API token has expired. Open the node and re-verify your keys.
* **Rate Limits?** If your AI nodes fail under heavy load, check your API billing tier with providers like OpenAI or Anthropic.

---

**Made with ❤️ by [ShaHiMei](https://github.com/ShaHiMei)**

*Empowering the open-source community through accessible AI automation.*
