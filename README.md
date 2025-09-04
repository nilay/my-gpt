# ChatGPT-like Interface (Powered by GPT API)

## 📖 Project Overview
This project provides a **web-based interface similar to ChatGPT**, enabling users to interact with GPT models via [openAI API](https://platform.openai.com/).  
The goal is to create a lightweight, intuitive, and responsive chat UI that allows seamless integration of GPT’s capabilities into custom workflows.

---

## 🎯 Objectives (PRD)
- Provide an easy-to-use **chat-style interface** where users can send and receive messages.
- Ensure **real-time responses** from GPT API.
- Maintain **conversation history** within the session.
- Allow configurable options such as **model selection** and **temperature control**.
- Provide a responsive design that works on **desktop and mobile**.

---

## 🛠️ Technical Requirements (TRD)

### 1. Architecture
- **Frontend:** Vanila JavaScript, HTML (with TailwindCSS or Bootstrap)
- **API:** [GPT API](https://platform.openai.com/docs/)


### 2. Functional Requirements
- **Chat Interface:**
  - User types query in input box.
  - GPT response displayed in chat bubble format.
  - Preserve conversation history until session ends.
- **Settings Panel: (V2)**
  - Select GPT model (e.g., GPT-4, GPT-3.5).
  - Adjust parameters like temperature, max tokens.
- **Error Handling:**
  - Graceful fallback if API request fails.
  - Show “retry” option on errors.

### 3. Non-Functional Requirements
- **Performance:** Response time < 2 seconds (API dependent).
- **Security:** API key stored securely in backend (never exposed in frontend) [Ignore for now].
- **Usability:** Intuitive UI with accessibility support.

---

## 🖼️ UI Mockups

### Chat Screen

| ChatGPT-like App            |
| --------------------------- |
| User: Hello GPT!            |
| GPT: Hi there 👋 How can I  |
| help you today?             |
|                             |
| User Input: \[............] |
| \[Send Button]              |



## 🚀 Future Enhancements
- Persistent conversation history (database).
- User accounts with saved settings.
- Support for multimodal inputs (images, audio).
- Export conversation to PDF/Markdown.
- **Security:** API key stored securely in backend (never exposed in frontend) 

---

## ✅ Acceptance Criteria
- Users can send a message and receive GPT’s response in chat view.
- Users can adjust model parameters from settings.
- Errors are handled gracefully and displayed to the user.
- The system works smoothly on desktop and mobile browsers.
