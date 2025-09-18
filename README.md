# ChatApp – PDF Question Answering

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
   git clone https://github.com/<your-username>/<your-repo>.git
   cd <your-repo>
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

4. **Set your Google API key**
   - Create a `.env` file in the project root:
     ```
     GOOGLE_API_KEY=your_google_api_key_here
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
