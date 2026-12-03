# ⚡ QuickBrief – AI Text Summarizer & Regional Translator

**QuickBrief** is a Generative AI web application built with **Python**, **Streamlit**, and the **Groq LLM API** (via the OpenAI-compatible SDK). It condenses long articles, news reports, and study materials into a concise English summary, translates that summary into regional and global languages, and extracts 4 key points.

## 🌐 Live Demo
👉 **Try QuickBrief Live:** [https://quickbrief-ai.streamlit.app/](https://quickbrief-ai.streamlit.app/)

## 👥 Team Members
- **Divyank Gupta** – `25SCS1003003527`
- **Chinmoy Maity** – `25SCS1003000696`
- **Shahnawaz Sheikh** – `25SCS1003003298`

## ✨ Features
- **AI Summarization & Key Points:** Generates Short, Medium, or Detailed English summaries plus 4 key bullet points.
- **15 Supported Languages:** Hindi, Bengali, Tamil, Telugu, Marathi, Gujarati, Kannada, Malayalam, Punjabi, Urdu, French, Spanish, German, Arabic, and Japanese.
- **Selectable Groq Models:** Choose from `openai/gpt-oss-120b`, `openai/gpt-oss-20b`, `qwen/qwen3.8-27b`, and `allam-2-7b`.
- **Sample Articles & Copy Tools:** Built-in Science, News, and Technology sample texts, character counter, and one-click copy boxes.

## 🛠️ Tech Stack
- **Language:** Python
- **Frontend / Web App:** Streamlit
- **AI Inference:** Groq API (`https://api.groq.com/openai/v1`) via `openai` Python SDK

## 🚀 Run Locally

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Configure your Groq API key safely** (never hardcode keys in `app.py`):
   ```bash
   cp .streamlit/secrets.toml.example .streamlit/secrets.toml
   ```
   Edit `.streamlit/secrets.toml` and set:
   ```toml
   GROQ_API_KEY = "gsk_your_groq_api_key_here"
   ```

3. **Start the Streamlit app:**
   ```bash
   python -m streamlit run app.py
   ```
