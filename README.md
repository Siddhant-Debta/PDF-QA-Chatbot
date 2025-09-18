# PDF QA Chatbot

This Streamlit web app lets you upload PDF documents and ask questions about their content.  
It uses **LangChain**, Google’s Generative AI embeddings, and FAISS vector search to provide contextual answers.

## Features
- Upload one or more PDFs.
- Extract and chunk text automatically.
- Store embeddings in a FAISS vector database.
- Ask natural language questions and get AI-powered answers.

## Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/Siddhant-Debta/PDF-QA-Chatbot.git
   cd PDF-QA-Chatbot
   ```

2. **Create and activate a virtual environment (optional but recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate   # macOS/Linux
   venv\Scripts\activate      # Windows
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

## Run the App
```bash
streamlit run chatapp.py
```

Then open the provided local URL in your browser.

## Folder Structure
```
├─ chatapp.py
├─ requirements.txt
├─ README.md
└─ .env (not committed to git)
```
