# FreshMart - Weekly Analytics Automation Workflow

> A complete n8n workflow for automated content creation: scrape topics → generate SEO articles via DeepSeek → fetch featured images via Unsplash → publish to website → send Telegram notifications.

## 🚀 What This Workflow Does

This n8n workflow automates the entire content creation pipeline:

| Step | Description | Status |
|------|-------------|:--:|
| 1. Schedule Trigger | Runs automatically every morning at 8am | ✅ |
| 2. Topic Scraping | Fetches trending topics from competitor sites | ✅ |
| 3. Keyword Extraction | Parses HTML/JSON to extract article topics | ✅ |
| 4. AI Article Generation | Uses DeepSeek API to write SEO-optimized blog posts (English) | ✅ |
| 5. Featured Image | Fetches high-quality images from Unsplash API | ✅ |
| 6. Website Publishing | POSTs the article to your website backend | ✅ |
| 7. Telegram Notification | Sends a notification when a new article is published | ✅ |

## 📦 Files Included

- `FreshMart.json` — The complete n8n workflow (import-ready)
- `README.md` — This documentation

## 🔧 Setup Instructions

### 1. Import the Workflow
1. Open your n8n instance
2. Go to **Workflows** → **Import from File**
3. Select `FreshMart.json`

### 2. Configure Credentials
You need to set up these credentials in n8n:

| Service | Credential Type | Where to Get It |
|---------|----------------|-----------------|
| DeepSeek API | Header Auth | [platform.deepseek.com](https://platform.deepseek.com) |
| Unsplash API | (included in URL) | [unsplash.com/developers](https://unsplash.com/developers) |
| Telegram Bot | Telegram API | [@BotFather](https://t.me/BotFather) on Telegram |

### 3. Update Placeholders
Replace these placeholders in the workflow with your actual values:

| Placeholder | Replace With |
|-------------|--------------|
| `YOUR_UNSPLASH_ACCESS_KEY` | Your Unsplash Access Key |
| `YOUR_TELEGRAM_CHAT_ID` | Your Telegram Chat ID |

### 4. Customize Data Source
The current workflow uses `jsonplaceholder.typicode.com` as a mock data source. Replace it with your actual SQL query endpoint or competitor URL.

### 5. Activate
Toggle the workflow to **Active** in n8n to enable the daily schedule.

## 🛠️ Customization

- **Language**: The current prompt generates English articles. Change the prompt in the DeepSeek node to generate content in German, French, or any other language.
- **Schedule**: Change the trigger time in the Schedule Trigger node.
- **Data Source**: Replace the mock URL with your real SQL endpoint or competitor site.

## ⚠️ Requirements

- n8n instance (self-hosted or cloud)
- DeepSeek API key (free tier available)
- Unsplash developer account (free)
- Telegram bot token (free)

## 📧 Support

For questions or customization requests, contact the repository owner.

---

**Built with ❤️ and n8n**
