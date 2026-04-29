# 📰 AI News Digest Bot

An autonomous AI agent that monitors 5+ tech news sources 24/7, analyzes content using LLM, and delivers personalized digests to Telegram automatically — no human intervention required.

---

## 🚀 Project Overview

This project is a fully automated **agentic AI workflow** built with n8n that:

- Monitors multiple RSS news sources in real-time
- Uses **Groq LLM (LLaMA 3.3 70B)** to analyze and select the most important stories
- Delivers a summarized digest in Russian to **Telegram**
- Triggers on **Google Sheets updates** for additional notifications
- Runs **24/7 on cloud infrastructure** without any manual interaction

### What makes this different from ChatGPT?

| Feature | ChatGPT | This Project |
|---|---|---|
| Works autonomously | ❌ Requires user input | ✅ Fully automatic |
| Monitors news 24/7 | ❌ No | ✅ Yes |
| Real-time triggers | ❌ No | ✅ RSS + Google Sheets |
| Sends to Telegram | ❌ No | ✅ Yes |
| Cloud deployment | ❌ No | ✅ Yes |

---

## 🏗️ Architecture

```
RSS Sources (5+)
    ↓
RSS Feed Trigger (real-time monitoring)
    ↓
Merge RSS Feeds
    ↓
Extract Title & Description
    ↓
Groq API (LLaMA 3.3 70B) — AI Analysis
    ↓
Telegram Bot — Delivery

Google Sheets Trigger → Telegram (parallel workflow)
```

---

## 📡 News Sources

- **BBC Technology** — `feeds.bbci.co.uk/news/technology/rss.xml`
- **TechCrunch** — `techcrunch.com/feed`
- **The Verge** — `theverge.com/rss/index.xml`
- **Ars Technica** — `feeds.arstechnica.com/arstechnica/index`
- **Engadget** — `engadget.com/rss.xml`
- **Custom blog** — `alexeykrol.com/feed/`

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Workflow Orchestration | n8n (cloud) |
| LLM Analysis | Groq API — LLaMA 3.3 70B Versatile |
| Messaging | Telegram Bot API |
| Data Source | RSS Feeds |
| Spreadsheet Integration | Google Sheets API |
| Deployment | n8n Cloud (24/7) |

---

## ⚙️ Setup

### Prerequisites

- [n8n Cloud account](https://app.n8n.cloud) or self-hosted n8n
- [Groq API key](https://console.groq.com) (free tier available)
- Telegram Bot Token (from [@BotFather](https://t.me/BotFather))
- Google account (for Sheets integration)

### Installation

**1. Clone or download the workflow**

Import `workflow.json` into your n8n instance:
- Open n8n → click `...` top right → **Import from file**
- Select `workflow.json`

**2. Configure credentials**

In n8n Settings → Credentials, add:

```
Groq API Key:
  - Name: Groq account
  - API Key: your_groq_api_key

Telegram Bot:
  - Name: Telegram account  
  - Access Token: your_bot_token

Google Sheets OAuth2:
  - Connect with Google account
```

**3. Update Chat ID**

In the Telegram node, replace `YOUR_CHAT_ID` with your Telegram user ID.
Get your ID by messaging [@RawDataBot](https://t.me/RawDataBot).

**4. Activate the workflow**

Click **Publish** in n8n to activate. The workflow will run automatically.

---

## 📱 Usage

### Automatic Mode
The bot runs automatically based on RSS triggers — whenever a new article is published on any monitored source, it processes and sends a digest to Telegram.

### Manual Test
1. Open your workflow in n8n
2. Click on any RSS Feed node
3. Click **Fetch Test Event**
4. Check your Telegram for the digest

### Google Sheets Trigger
Add any data to your connected Google Sheet — you will receive an instant Telegram notification.

---

## 📊 Sample Output

```
📰 Дайджест технологических новостей

1. Верховный Суд США разделился по вопросу геозаборов
Верховный суд США вынесет решение о том, разрешить ли полиции 
выявлять подозреваемых через базы данных технологических компаний.

2. OpenAI объявила о новой модели GPT-5
Компания представила следующее поколение языковой модели с 
улучшенными возможностями рассуждения и анализа.

3. Apple выпустила обновление iOS 19
Новая версия операционной системы включает функции на основе ИИ
для улучшения пользовательского опыта.

🔗 Читать подробнее: https://...
```

---

## 🔧 Customization

### Change news sources
Edit the RSS Feed Trigger node → update **Feed URL** to any RSS feed.

### Change language
In the Groq API node, modify the prompt:
```
Change "in Russian" to "in English" or any other language
```

### Change schedule
In the RSS Feed Trigger node → **Poll Times** → set to **Every Day** and choose your preferred hour.

### Add more sources
Duplicate any RSS Feed node and connect it to the Merge node.

---

## 📈 Project Metrics

- **Sources monitored:** 6 RSS feeds
- **Update frequency:** Real-time (every new article)
- **LLM model:** LLaMA 3.3 70B Versatile
- **Uptime:** 24/7 cloud deployment
- **Response time:** ~5-10 seconds per digest
- **Cost:** ~$0.001 per digest (Groq API)

---

## 🎯 Use Cases

- **Personal news monitoring** — stay updated on tech news automatically
- **Business intelligence** — monitor industry news for your domain
- **Research assistance** — track specific topics across multiple sources
- **Team updates** — share daily digests with your team via Telegram group

---

## 🔮 Future Improvements

- [ ] Add video generation for top story (Kling AI / FAL.ai)
- [ ] Multi-language support
- [ ] Sentiment analysis of news
- [ ] Topic filtering by keywords
- [ ] Weekly analytics report
- [ ] Multi-user support with subscription management

---

## 👨‍💻 Author

**Dastan** — AI Engineering Student  
Built as a final project demonstrating agentic AI workflows and LLM integration.

---

## 📄 License

MIT License — feel free to use and modify.

