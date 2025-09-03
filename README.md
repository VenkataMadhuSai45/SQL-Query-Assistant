# SQL-Query-Assistant

SQL-Query-Assistant is an interactive assistant for querying SQL databases and tabular data (CSV/XLSX) using natural language. It supports Q&A, RAG (Retrieval-Augmented Generation), and file upload features, powered by OpenAI and LangChain.

## Features

- **Chatbot Q&A**: Ask questions about your SQL databases or tabular data.
- **RAG with ChromaDB**: Retrieve and generate answers using embeddings and vector search.
- **File Upload**: Upload CSV/XLSX files and query them as SQL tables.
- **Gradio UI**: User-friendly interface with chat, file upload, and feedback.
- **Multiple Data Sources**: Supports stored and uploaded SQL DBs, as well as ChromaDB for RAG.

## Usage

1. **Install dependencies**:  
   - Python 3.8+
   - Required packages (see below)

2. **Configure environment**:  
   - Set up your `OPENAI_API_KEY` in a `.env` file.
   - Edit `configs/app_config.yml` for directory and model settings.

3. **Run the app**:  
   ```bash
   python app.py
   ```
   - Access the Gradio UI in your browser.

4. **Upload files**:  
   - Use the UI to upload CSV/XLSX files.
   - Query uploaded or stored data using natural language.

## Requirements

- Python 3.8+
- gradio
- pandas
- sqlalchemy
- openai
- langchain
- chromadb
- pyprojroot
- pyyaml
- python-dotenv

Install with:
```bash
pip install gradio pandas sqlalchemy openai langchain chromadb pyprojroot pyyaml python-dotenv
```

## Project Structure

- `app.py`: Main Gradio UI.
- `chatbot.py`: Chatbot logic for SQL and RAG.
- `upload_file.py`: Handles file uploads and SQL DB creation.
- `load_config.py`: Loads configuration and environment variables.
- `ui_settings.py`: UI utilities for Gradio.
- `prepare_csv_xlsx_sqlitedb.py`: Prepares SQL DB from tabular data.
- `prepare_csv_xlsx_vectordb.py`: Prepares vector DB from tabular data.

## Author

- GitHub: [VenkataMadhuSai45](https://github.com/VenkataMadhuSai45)
