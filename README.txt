# RAG-Based Chatbot 📄

A Retrieval-Augmented Generation (RAG) chatbot that allows users to upload PDF documents and ask questions about their content. Powered by Google's Gemini API and Streamlit.

## Overview

This application enables an interactive conversation with your PDF documents. Simply upload a PDF file, and the chatbot will extract its content and answer your questions based on the document's information using advanced AI capabilities.

## Features

- **PDF Upload**: Easy-to-use interface for uploading PDF files
- **Smart Extraction**: Automatically extracts text from all pages of the PDF
- **AI-Powered Responses**: Uses Google's Gemini API for intelligent and contextual answers
- **Interactive Chat**: Real-time question-answering interface
- **User-Friendly UI**: Built with Streamlit for a clean, responsive web interface
- **Page Information**: Displays the number of pages in the uploaded PDF

## Prerequisites

- Python 3.8 or higher
- A Google API key with Gemini API access
- pip (Python package manager)

## Installation

1. **Clone or download this repository**:
   ```bash
   git clone <repository-url>
   cd RAG-based-chatbot
   ```

2. **Create a virtual environment** (recommended):
   ```bash
   python -m venv venv
   ```

3. **Activate the virtual environment**:
   - **On Windows**:
     ```bash
     venv\Scripts\activate
     ```
   - **On macOS/Linux**:
     ```bash
     source venv/bin/activate
     ```

4. **Install required dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

5. **Set up your Google API key**:
   - Get your Gemini API key from [Google AI Studio](https://aistudio.google.com/app/apikey)
   - Set the environment variable:
     - **On Windows**:
       ```bash
       set GEMINI_API_KEY=your_api_key_here
       ```
     - **On macOS/Linux**:
       ```bash
       export GEMINI_API_KEY=your_api_key_here
       ```

## Usage

1. **Start the application**:
   ```bash
   streamlit run app.py
   ```

2. **Access the web interface**: 
   - Opens automatically at `http://localhost:8501`

3. **Upload a PDF**:
   - Click on "Upload a PDF" button
   - Select a PDF file from your computer

4. **Ask Questions**:
   - Once the PDF is loaded, enter your question in the text input field
   - The AI will analyze the document and provide an answer based on its content

## Project Structure

```
RAG-based-chatbot/
├── app.py                 # Main application file
├── requirements.txt       # Project dependencies
└── README.md             # Project documentation
```

## Dependencies

- **streamlit**: Web framework for building interactive applications
- **google-genai**: Google's Generative AI Python client library
- **pypdf**: Library for reading and extracting text from PDF files

## How It Works

1. **PDF Processing**: When a PDF is uploaded, the application extracts text from all pages
2. **Context Building**: The extracted text is prepared as context for the AI model
3. **Query Processing**: User questions are combined with the document context
4. **Response Generation**: Google's Gemini API generates contextually relevant answers based on the document

## Configuration

The application uses the following configuration:
- **Model**: `gemini-flash-latest` (fastest and most efficient Gemini model)
- **Context Limit**: The first 15,000 characters of the PDF are used for context (can be adjusted in `app.py`)

## Troubleshooting

- **API Key Error**: Ensure your `GEMINI_API_KEY` environment variable is set correctly
- **PDF Upload Issues**: Make sure the PDF file is valid and not corrupted
- **No Response**: Check your internet connection and ensure your API key has sufficient quota

## Future Enhancements

- Support for multiple PDF uploads
- Persistent chat history
- Support for other document formats (DOCX, TXT, etc.)
- Advanced context chunking and vector embeddings for better accuracy
- Conversation memory for multi-turn interactions

## Contributing

Contributions are welcome! Feel free to fork this project and submit pull requests for any improvements.

## License

This project is open source and available under the MIT License.

---

**Note**: This project requires a valid Google API key with Gemini API access. Sign up for free at [Google AI Studio](https://aistudio.google.com).