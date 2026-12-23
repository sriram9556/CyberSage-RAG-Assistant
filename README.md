# 🛡️ CyberSage AI

**An AI-powered cybersecurity learning assistant built with n8n and Telegram.**

CyberSage AI helps beginner cybersecurity learners explore cybersecurity concepts through text and voice conversations. It can also process uploaded files and use Retrieval-Augmented Generation (RAG) to answer questions based on document content.

## ✨ Features

- 💬 **Text Interaction:** Ask cybersecurity-related questions through Telegram.
- 🎙️ **Voice Input:** Send voice messages to interact with the AI assistant.
- 🔊 **Voice Output:** Receive spoken responses.
- 📄 **File Upload:** Upload cybersecurity learning documents.
- 🧠 **RAG Integration:** Retrieve relevant information from uploaded documents.
- 📚 **Document-Based Q&A:** Ask questions and receive answers based on uploaded files.
- 🔍 **AI-Powered Responses:** Get explanations and suggestions for cybersecurity learning.

## 🛠️ Technologies Used

- **n8n** – Workflow automation
- **Telegram Bot API** – User interaction
- **Google Gemini API** – AI-powered responses
- **RAG** – Document-based question answering
- **Speech-to-Text** – Voice input processing
- **Text-to-Speech** – Voice response generation

## ⚙️ Workflow Overview

1. User sends a text message, voice message, or file through Telegram.
2. n8n receives and processes the input.
3. Voice messages are converted into text.
4. Uploaded documents are processed for RAG-based retrieval.
5. The AI generates a response using the available context.
6. The response is sent back through Telegram as text or voice.

## 🚀 Setup

1. Clone this repository:
   ```bash
   git clone YOUR_REPOSITORY_URL
   ```

2. Open the workflow JSON file in your repository.

3. Import the workflow into your n8n instance.

4. Configure the required credentials:
   - Telegram Bot API
   - Google Gemini API
   - Any additional services used by your workflow

5. Configure the required document storage and RAG components.

6. Activate the workflow and test your Telegram bot.

## 🔐 Security Note

- Never upload API keys, bot tokens, or personal credentials to GitHub.
- Configure credentials securely inside n8n.
- Use environment variables or credential management where appropriate.
- Do not upload confidential documents or private data.

## 🎯 Project Goal

The goal of CyberSage AI is to make cybersecurity learning more interactive and accessible for beginners through AI-powered conversations, voice interaction, and document-based learning.

## 👨‍💻 Author

**CyberSage AI Project**

Built with curiosity and a passion for cybersecurity and AI.

---

⭐ If you find this project interesting, consider giving the repository a star!
