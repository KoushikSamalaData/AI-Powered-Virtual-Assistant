🧠 AI-Powered Virtual Assistant (GenAI)
🤖 Overview

AI-Powered Virtual Assistant is a professional, ChatGPT-style conversational AI built using Streamlit and OpenRouter API.
It supports voice input, text-to-speech, theme customization, chat exports, and conversation statistics — providing an engaging and intelligent personal assistant experience.

🚀 Features

✅ AI Chat Interface – Interact with a GPT-style assistant in real time.
✅ Voice Recognition – Use your microphone for hands-free conversation.
✅ Text-to-Speech (TTS) – The assistant can speak responses using male/female voices.
✅ Multiple Themes – Choose from Light, Dark, Cyberpunk, Ocean Blue, or Emerald styles.
✅ Chat History & Export – Save chats as .txt or .json files.
✅ Quick Commands – Instantly ask for time, date, tips, or random facts.
✅ Clipboard Copy – Copy responses easily.
✅ Conversation Stats – View total messages and word counts.
✅ User Personalization – Add your name and customize preferences.

🧩 Tech Stack

Component	Technology Used
Frontend/UI	Streamlit
Backend AI	OpenRouter API (Mistral 7B Instruct)
Speech Recognition	SpeechRecognition (Google Speech API)
Text-to-Speech	pyttsx3 / Windows PowerShell Speech
Language	Python 3.x
Utilities	pyperclip, threading, datetime, requests, json

Themes Available

🌞 Light Mode

🌙 Dark Mode

⚡ Cyberpunk

🌊 Ocean Blue

🍃 Emerald

AI-Powered-Virtual-Assistant/

│

├── GenAi.py                         # Main Streamlit application

├── AI_Virtual_Assistant_One_Page_Summary.pdf  # Project summary

├── requirements.txt                  # Dependencies (to be created)

└── README.md                         # Project documentation

requirements.txt

streamlit
requests
pyttsx3
SpeechRecognition
pyperclip
