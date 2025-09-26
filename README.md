# AI-Powered Document Analyzer with Gemini 2.0 Flash

This project is an AI-powered document analyzer that allows users to upload PDF or text files and interact with the content using natural language. The application leverages **Google Gemini 2.0** for conversational AI and **FAISS** for vector-based retrieval of document chunks.

---

## Features

- Upload and process PDF or text files.
- Split documents into manageable chunks for better analysis.
- Conversational interface powered by **Google Gemini 2.0 Flash**.
- Memory-based chat history to maintain context across multiple questions.
- Source document previews for each answer.
- Streamlit-based interactive web interface.

---

## Project Structure

.
├── app.py # Main Streamlit app
├── conversational_agent.py # Conversational agent setup
├── embeddings.py # Embedding functions (dummy embeddings for testing)
├── pdf_utils.py # PDF text extraction and chunking utilities
├── config/
│ └── settings.py # Configuration for API keys
├── requirements.txt # Python dependencies
└── README.md # Project documentation

yaml
Copy code

---

## Installation

1. Clone the repository:

```bash
git clone <repository_url>
cd <repository_folder>
Create a virtual environment and activate it:

bash
Copy code
python -m venv venv
source venv/bin/activate      # Linux/Mac
venv\Scripts\activate         # Windows
Install dependencies:

bash
Copy code
pip install -r requirements.txt
Set the Google API key as an environment variable:

bash
Copy code
export GOOGLE_API_KEY="your_api_key_here"   # Linux/Mac
set GOOGLE_API_KEY="your_api_key_here"      # Windows
Usage
Run the Streamlit app:

bash
Copy code
streamlit run app.py
Upload a PDF or text file using the uploader.
Ask questions in natural language about the content.
View answers along with a preview of the source document chunks.
Chat history is displayed for context in ongoing conversations.

Key Components
conversational_agent.py
Creates a conversational agent using LangChain and Google Gemini 2.0 Flash.
Uses FAISS as a vector store for document retrieval.
Maintains conversation memory for contextual responses.

embeddings.py
Provides a dummy embedding class for testing purposes.
Real embeddings can be integrated for production use.

pdf_utils.py
Handles text extraction from PDF files.
Splits text into overlapping chunks to improve retrieval accuracy.

config/settings.py
Loads the Google API key from environment variables.

Dependencies
fastapi
uvicorn
PyPDF2
langchain
google-generativeai
langchain-google-genai
faiss-cpu
python-dotenv
streamlit

Notes
The current setup uses dummy embeddings for testing. Replace with real embeddings in production.
Ensure your GOOGLE_API_KEY is valid and has access to the Gemini 2.0 API.