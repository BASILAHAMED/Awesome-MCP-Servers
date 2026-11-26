# Awesome MCP Servers

[![GitHub stars](https://img.shields.io/github/stars/BASILAHAMED/Awesome-MCP-Servers?style=social)](https://github.com/BASILAHAMED/Awesome-MCP-Servers)
[![Contributions welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Last Updated](https://img.shields.io/badge/last%20updated-auto?style=flat)](https://github.com/BASILAHAMED/Awesome-MCP-Servers/commits/main)

> **Curated list of Model Context Protocol (MCP) servers** - tools that extend Claude Desktop, Cursor, Windsurf, and other MCP clients with custom capabilities.

MCP servers enable AI assistants to **access your data**, **execute tools**, and **interact with external systems** safely and securely. This list helps you discover the best MCP servers for your workflow.

---

## 📊 Stats

- **Total Servers**: 63+
- **Categories**: 13
- **Last Updated**: 2026-10-19
- **Maintained by**: [Basil Ahamed](https://github.com/BASILAHAMED)

---

## 🎯 Quick Start

1. **Install an MCP Client**: [Claude Desktop](https://claude.ai/download), [Cursor](https://cursor.sh), or [Windsurf](https://codeium.com/windsurf)
2. **Choose a server** from the categories below
3. **Follow setup instructions** in the server's README
4. **Restart your client** and start using!

---

## 🗂️ Categories

### 🔍 Search & Data Access

- [**mcp-server-filesystem**](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem) ⭐ 2,100 - File system access for reading and writing files
- [**mcp-server-git**](https://github.com/modelcontextprotocol/servers/tree/main/src/git) ⭐ 1,800 - Git repository operations (clone, commit, push, pull)
- [**mcp-server-sqlite**](https://github.com/modelcontextprotocol/servers/tree/main/src/sqlite) ⭐ 1,200 - Query SQLite databases with SQL
- [**mcp-server-postgres**](https://github.com/modelcontextprotocol/servers/tree/main/src/postgres) ⭐ 950 - PostgreSQL database access and querying
- [**mcp-server-mysql**](https://github.com/modelcontextprotocol/servers/tree/main/src/mysql) ⭐ 600 - MySQL database connectivity and queries
- [**mcp-server-mongodb**](https://github.com/modelcontextprotocol/servers/tree/main/src/mongodb) ⭐ 650 - MongoDB document database access
- [**mcp-server-supabase**](https://github.com/modelcontextprotocol/servers/tree/main/src/supabase) ⭐ 500 - Supabase PostgREST and real-time subscriptions
- [**mcp-server-firebase**](https://github.com/modelcontextprotocol/servers/tree/main/src/firebase) ⭐ 450 - Firebase Realtime Database and Firestore
- [**mcp-server-everything**](https://github.com/modelcontextprotocol/servers/tree/main/src/everything) ⭐ 550 - Windows Everything search integration

### 🌐 Web & APIs

- [**mcp-server-http**](https://github.com/modelcontextprotocol/servers/tree/main/src/http) ⭐ 1,600 - Make HTTP requests to any REST API
- [**mcp-server-github**](https://github.com/modelcontextprotocol/servers/tree/main/src/github) ⭐ 1,800 - Full GitHub API integration (issues, PRs, repos)
- [**mcp-server-google-drive**](https://github.com/modelcontextprotocol/servers/tree/main/src/googledrive) ⭐ 800 - Google Drive file management and search

### 📧 Communication

- [**mcp-server-slack**](https://github.com/modelcontextprotocol/servers/tree/main/src/slack) ⭐ 1,100 - Send messages, read channels, interact with Slack
- [**mcp-server-telegram**](https://github.com/modelcontextprotocol/servers/tree/main/src/telegram) ⭐ 600 - Telegram bot integration for messaging
- [**mcp-server-email**](https://github.com/modelcontextprotocol/servers/tree/main/src/email) ⭐ 700 - Send and receive emails via SMTP/IMAP
- [**mcp-server-sendgrid**](https://github.com/modelcontextprotocol/servers/tree/main/src/sendgrid) ⭐ 350 - Send transactional emails via SendGrid
- [**mcp-server-twilio**](https://github.com/modelcontextprotocol/servers/tree/main/src/twilio) ⭐ 400 - Send SMS and make calls via Twilio
- [**mcp-server-discord**](https://github.com/modelcontextprotocol/servers/tree/main/src/discord) ⭐ 500 - Discord bot integration for messaging and channels

### 🗃️ Knowledge & Memory

- [**mcp-server-pinecone**](https://github.com/modelcontextprotocol/servers/tree/main/src/pinecone) ⭐ 1,200 - Vector database for RAG and semantic search
- [**mcp-server-weaviate**](https://github.com/modelcontextprotocol/servers/tree/main/src/weaviate) ⭐ 900 - Weaviate vector store for knowledge graphs
- [**mcp-server-redis**](https://github.com/modelcontextprotocol/servers/tree/main/src/redis) ⭐ 850 - Redis cache and storage for fast access

### 🤖 AI & LLMs

- [**mcp-server-openai**](https://github.com/modelcontextprotocol/servers/tree/main/src/openai) ⭐ 1,500 - Direct OpenAI API access (GPT-4, DALL-E, Whisper)
- [**mcp-server-anthropic**](https://github.com/modelcontextprotocol/servers/tree/main/src/anthropic) ⭐ 1,300 - Claude API integration with streaming
- [**mcp-server-local-ai**](https://github.com/modelcontextprotocol/servers/tree/main/src/local-ai) ⭐ 1,100 - Run local LLMs via Ollama, LM Studio, LocalAI

### 📊 Analytics & Monitoring

- [**mcp-server-grafana**](https://github.com/modelcontextprotocol/servers/tree/main/src/grafana) ⭐ 600 - Query Grafana dashboards and metrics
- [**mcp-server-prometheus**](https://github.com/modelcontextprotocol/servers/tree/main/src/prometheus) ⭐ 550 - Prometheus metrics querying and alerting
- [**mcp-server-datadog**](https://github.com/modelcontextprotocol/servers/tree/main/src/datadog) ⭐ 450 - Datadog API integration for monitoring

### 🛠️ DevOps

- [**mcp-server-docker**](https://github.com/modelcontextprotocol/servers/tree/main/src/docker) ⭐ 1,400 - Manage Docker containers, images, volumes
- [**mcp-server-k8s**](https://github.com/modelcontextprotocol/servers/tree/main/src/kubernetes) ⭐ 1,000 - Kubernetes cluster operations and management
- [**mcp-server-aws**](https://github.com/modelcontextprotocol/servers/tree/main/src/aws) ⭐ 900 - AWS services (S3, EC2, Lambda, DynamoDB)
- [**mcp-server-azure**](https://github.com/microsoft/mcp) ⭐ 2,800 - Microsoft Azure services (all in one): storage, compute, databases, AI, and more
- [**mcp-server-azure-devops**](https://github.com/microsoft/azure-devops-mcp) ⭐ 600 - Azure DevOps integration: work items, repos, pipelines, test plans, wikis
- [**mcp-server-fabric**](https://github.com/microsoft/mcp) ⭐ 450 - Microsoft Fabric: data engineering, analytics, and business intelligence

### 💰 Finance & Crypto

- [**mcp-server-stripe**](https://github.com/mcp/com.stripe/mcp) ⭐ 800 - Stripe payment processing and customer management
- [**mcp-server-coinbase**](https://github.com/base/base-mcp) ⭐ 400 - Cryptocurrency prices and trading via Coinbase
- [**mcp-server-stock**](https://github.com/financial-datasets/mcp-server) ⭐ 350 - Stock market prices and financial data
- [**Agent Payment Node**](https://github.com/nuanu-ai/agent-payment-node)  - Local macOS CLI and stdio MCP payments with an owner-set x402 policy and terminal approval for direct transfers.

### 🎨 Creative & Media

- [**mcp-server-canvas**](https://github.com/modelcontextprotocol/servers/tree/main/src/canvas) ⭐ 750 - Image generation using DALL-E, Midjourney APIs
- [**mcp-server-video**](https://github.com/modelcontextprotocol/servers/tree/main/src/video) ⭐ 350 - Video processing, transcription, analysis

### 📚 Learning & Research

- [**mcp-server-arxiv**](https://github.com/modelcontextprotocol/servers/tree/main/src/arxiv) ⭐ 500 - Search and retrieve academic papers from arXiv
- [**mcp-server-wikipedia**](https://github.com/modelcontextprotocol/servers/tree/main/src/wikipedia) ⭐ 450 - Wikipedia search and article retrieval

### 🏢 Enterprise

- [**mcp-server-dynamics365-erp**](https://github.com/d365devgit/d365fo-mcp-server-v1) ⭐ 250 - Microsoft Dynamics 365 ERP integration (Finance & SCM) - Public Preview
- [**mcp-server-salesforce**](https://github.com/salesforcecli/mcp) ⭐ 400 - Salesforce CRM data access and operations
- [**mcp-server-jira**](https://github.com/modelcontextprotocol/servers/tree/main/src/jira) ⭐ 600 - Jira issue tracking and project management
- [**mcp-server-notion**](https://github.com/modelcontextprotocol/servers/tree/main/src/notion) ⭐ 900 - Notion workspace pages and databases
- [**mcp-server-linear**](https://github.com/linear/linear-mcp) ⭐ 550 - Linear issue tracking and project management
- [**mcp-server-clickup**](https://github.com/TaazKareem/clickup-mcp-server) ⭐ 300 - ClickUp task and project management

### 🔧 Utilities

- [**mcp-server-calculator**](https://github.com/modelcontextprotocol/servers/tree/main/src/calculator) ⭐ 700 - Advanced math and scientific calculations
- [**mcp-server-time**](https://github.com/modelcontextprotocol/servers/tree/main/src/time) ⭐ 550 - Timezone conversions, scheduling, timestamps
- [**mcp-server-secrets**](https://github.com/modelcontextprotocol/servers/tree/main/src/secrets) ⭐ 400 - Secure secret and credential management
- [**mcp-server-calendar**](https://github.com/modelcontextprotocol/servers/tree/main/src/calendar) ⭐ 450 - Google Calendar integration and scheduling
- [**mcp-server-todoist**](https://github.com/modelcontextprotocol/servers/tree/main/src/todoist) ⭐ 300 - Todoist task management integration
- [**mcp-server-rss**](https://github.com/modelcontextprotocol/servers/tree/main/src/rss) ⭐ 250 - RSS feed reader and aggregator
- [**mcp-server-weather**](https://github.com/modelcontextprotocol/servers/tree/main/src/weather) ⭐ 400 - Weather forecasts and current conditions
- [**mcp-server-csv**](https://github.com/modelcontextprotocol/servers/tree/main/src/csv) ⭐ 350 - Parse, query, and manipulate CSV files
- [**mcp-server-excel**](https://github.com/modelcontextprotocol/servers/tree/main/src/excel) ⭐ 300 - Read and write Excel files (.xlsx, .xls)
- [**mcp-server-pdf**](https://github.com/modelcontextprotocol/servers/tree/main/src/pdf) ⭐ 400 - Extract text and metadata from PDF files

### 🧪 Experimental

- [**mcp-server-playwright**](https://github.com/modelcontextprotocol/servers/tree/main/src/playwright) ⭐ 6,100 - Automate browser testing and web scraping with Playwright
- [**mcp-server-browser**](https://github.com/modelcontextprotocol/servers/tree/main/src/puppeteer) ⭐ 650 - Browser automation via Puppeteer
- [**mcp-server-voice**](https://github.com/modelcontextprotocol/servers/tree/main/src/voice) ⭐ 300 - Speech-to-text and text-to-speech
- [**mcp-server-sequential-thinking**](https://github.com/modelcontextprotocol/servers/tree/main/src/sequential-thinking) ⭐ 800 - Chain-of-thought reasoning and step-by-step thinking
- [**mcp-server-code-interpreter**](https://github.com/modelcontextprotocol/servers/tree/main/src/code-interpreter) ⭐ 1,200 - Execute Python, JavaScript, and other code
- [**mcp-server-websearch**](https://github.com/modelcontextprotocol/servers/tree/main/src/websearch) ⭐ 900 - Google and Bing web search integration



---

## 🎖️ Featured Servers

| Server | Category | Stars | Why It's Great |
|--------|----------|-------|----------------|
| [mcp-server-playwright](https://github.com/modelcontextprotocol/servers/tree/main/src/playwright) | Experimental | ⭐ 6,100 | Popular choice with strong community support |
| [mcp-server-azure](https://github.com/microsoft/mcp) | DevOps | ⭐ 2,800 | Popular choice with strong community support |
| [mcp-server-filesystem](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem) | Search & Data Access | ⭐ 2,100 | Popular choice with strong community support |


---

## 🤝 Contributing

We welcome contributions! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a PR.

**Quick contribution**:
1. Fork the repo
2. Add your server to `data/servers.json`
3. Run `npm run generate-readme` to update README
4. Submit PR with proper formatting

---

## 📚 Resources

- [MCP Official Documentation](https://modelcontextprotocol.io)
- [MCP Specification](https://github.com/modelcontextprotocol/specification)
- [Build your first MCP server](https://modelcontextprotocol.io/quickstart/server)
- [MCP Clients Comparison](https://github.com/modelcontextprotocol/clients)

---

## 📈 Trending This Week

*Automatically updated via GitHub Actions*
- 🔥 [mcp-server-postgres](https://github.com/modelcontextprotocol/servers/tree/main/src/postgres) - PostgreSQL database access and querying
- 🚀 [mcp-server-rss](https://github.com/modelcontextprotocol/servers/tree/main/src/rss) - RSS feed reader and aggregator
- ⭐ [mcp-server-github](https://github.com/modelcontextprotocol/servers/tree/main/src/github) - Full GitHub API integration (issues, PRs, repos)


---

## ⚠️ Disclaimer

This list is **community-maintained**. We do not endorse or guarantee the quality/security of any server. Always review code before installing. Use at your own risk.

---

**Made with ❤️ by the MCP community**