# 🚀 Telegram Auto Message Workflow (n8n)

This repository contains an **n8n workflow** that automatically sends a Telegram message at scheduled intervals.  
It is a simple automation showcasing how to combine the **Schedule Trigger** node with the **Telegram** node in n8n.

---

## 📂 Workflow Details

- **Trigger:** Schedule Trigger (every 5 seconds)
- **Action:** Send a text message on Telegram
- **Message Text:** `Hello dear Good Moring`
- **Integration:** Telegram Bot API

---

## 🛠️ Setup Instructions

1. Open your n8n instance (Cloud, Docker, or Desktop).
2. Go to **Workflows → Import from File**.
3. Upload the workflow JSON:  
   `workflows/telegram_auto_message.json`
4. Set up your **Telegram Bot Credentials**:
   - Create a Telegram bot via [@BotFather](https://t.me/botfather).
   - Copy the Bot Token and configure it in n8n under **Credentials → Telegram API**.
5. Activate the workflow.

---

## ✨ Features

- 🔄 Sends Telegram messages automatically at intervals  
- 🕑 Uses **Schedule Trigger** (customizable: seconds, minutes, hours, days)  
- 📲 Connects directly with **Telegram Bot API**  
- ⚡ Can be extended for multiple chat IDs, conditional logic, or different messages  

---

## 📸 Example Use Cases

- Automated greetings or reminders  
- System monitoring notifications  
- Alert messages for scheduled tasks  
- Fun/educational bots sending periodic updates  

---

## 🧪 Test the Workflow

1. Import the workflow.  
2. Set your chatId (Telegram user or group ID).  
3. Run via **Manual Trigger** or wait for schedule execution.  
4. Verify the message in your Telegram app.  

---

## 🧰 Notes

- The current workflow is set to run **every 5 seconds**.  
  👉 Change it in the **Schedule Trigger** node for production use.  
- Make sure your Telegram bot has permission to message the given chat ID.  

---

## 📜 License

MIT License
