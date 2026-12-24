# 📚 Chat With Your Documents – RAG Application

An AI-powered document question-answering application built using **Retrieval-Augmented Generation (RAG)**. Upload PDF documents, ask questions in natural language, and receive context-aware answers based on the uploaded content.

The application combines semantic search, vector embeddings, FAISS vector storage, and Large Language Models through the Groq API.

## 🚀 Project Overview

Traditional LLM applications can generate incorrect information or hallucinate answers. This project addresses that limitation by retrieving relevant information from uploaded documents before generating a response.

Users can upload PDF files and interact with their contents through an AI-powered chat interface.

## ✨ Features

- **PDF Upload:** Upload one or multiple PDF documents.
- **Text Extraction:** Extract readable text from PDF files.
- **Text Chunking:** Divide extracted content into smaller chunks with overlap.
- **Embedding Generation:** Convert text chunks into numerical vectors using Sentence Transformers.
- **Vector Database:** Store and search embeddings using FAISS.
- **Semantic Search:** Retrieve document sections relevant to user questions.
- **AI-Powered Answers:** Generate responses using the Groq API.
- **Source References:** Display source filenames, page numbers, and similarity scores.
- **Interactive Chat:** Ask multiple questions through a Streamlit interface.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application development |
| Streamlit | Interactive web interface |
| PyPDF | PDF text extraction |
| Sentence Transformers | Text embedding generation |
| FAISS | Vector storage and similarity search |
| NumPy | Numerical operations |
| Groq API | LLM-powered answer generation |
| python-dotenv | Environment variable management |

## 🏗️ RAG Architecture

The application follows the Retrieval-Augmented Generation pipeline:

```text
              PDF Documents
                    |
                    v
              Text Extraction
                    |
                    v
                Chunking
                    |
                    v
          Embedding Generation
                    |
                    v
             FAISS Vector DB
                    |
                    |
User Question ------+
       |
       v
Question Embedding
       |
       v
Semantic Similarity Search
       |
       v
Retrieve Relevant Chunks
       |
       v
Combine Context + Question
       |
       v
          Groq LLM
       |
       v
     AI Generated Answer
       |
       v
 Display Answer + Sources
```


**File descriptions:**

- `app.py` – Main application containing the complete RAG pipeline and Streamlit interface.
- `requirements.txt` – Python dependencies.
- `.env` – Stores API credentials and model configuration.
- `.gitignore` – Prevents sensitive and unnecessary files from being uploaded.

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate into the project directory:

```bash
cd ChatWithYourDocuments
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure API credentials

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=your_available_groq_model_id
```

Get your API key from the [Groq Console](https://console.groq.com/).

Replace the model ID with a model currently available to your Groq account.

**Important:** Never upload your `.env` file or expose your API key publicly.

### 5. Run the application

```bash
streamlit run app.py
```

Open the local URL displayed in the terminal, usually:

```text
http://localhost:8501
```

## ☁️ Running on Google Colab

The application can also be executed in Google Colab.

1. Install the required dependencies.
2. Save the application code as `app.py`.
3. Configure your Groq API key and model name using Colab Secrets or environment variables.
4. Start Streamlit:

```python
!streamlit run app.py --server.port 8502 --server.address 0.0.0.0 --server.headless true &
```

5. Create an ngrok tunnel to port `8502` using your ngrok authentication token.
6. Open the generated public URL.

Note: The Colab runtime must remain active while using the application. The ngrok URL is temporary.

## 🧪 Test Cases

| Test Case | Description | Expected Result |
|---|---|---|
| TC01 | Upload a valid PDF | Document processed successfully |
| TC02 | Upload multiple PDFs | All readable documents processed |
| TC03 | Ask a question covered in the PDF | Relevant answer generated |
| TC04 | Ask a paraphrased question | Relevant document content retrieved |
| TC05 | Ask an unrelated question | Assistant indicates insufficient information |
| TC06 | Ask about a specific page | Relevant source page displayed |
| TC07 | Upload an unreadable or scanned PDF | Appropriate error or no-readable-text message |
| TC08 | Ask multiple questions | Chat history maintained during the session |
| TC09 | Upload an empty PDF | Appropriate error message |
| TC10 | Upload a large PDF | Application processes the document without crashing, subject to available resources |

## 📖 Key Concepts Implemented

**1. Retrieval-Augmented Generation (RAG)**

Combines information retrieval with LLM-based generation to produce answers grounded in external documents.

**2. Text Embeddings**

Converts text into numerical representations that capture semantic meaning.

**3. Semantic Similarity**

Identifies relevant document chunks based on the similarity between question and document embeddings.

**4. Vector Database**

Uses FAISS to efficiently search stored vector representations.

**5. Context Injection**

Provides retrieved document content to the LLM along with the user's question.

**6. Hallucination Reduction**

Restricts answer generation to retrieved document context and instructs the model to acknowledge missing information.

## ⚠️ Current Limitations

- Supports PDF documents only.
- Scanned PDFs require OCR, which is not implemented.
- FAISS index and chat history are maintained in application memory.
- Document processing and retrieval quality depend on chunk size and overlap.
- Similarity scores are not probabilities.
- Answers depend on the quality of extracted text, retrieval results, and LLM responses.

## 🔮 Future Enhancements

- Support DOCX, TXT, and additional document formats.
- Add OCR for scanned documents.
- Implement persistent vector storage.
- Improve chunking with paragraph-aware and sentence-aware splitting.
- Add hybrid search combining keyword and semantic retrieval.
- Implement reranking to improve retrieval quality.
- Add document management and deletion.
- Introduce user authentication.
- Deploy the application on a cloud hosting platform.

## 🎯 Learning Outcomes

Through this project, I explored and implemented:

- LLM hallucinations and Retrieval-Augmented Generation.
- Text embeddings and semantic similarity.
- Document processing and text chunking.
- Vector databases and similarity search.
- Context retrieval and LLM integration.
- Building an interactive AI-powered document question-answering application.

## 👨‍💻 Author

**[Adhi Narayan]**

Generative AI Intern – Codomax

GitHub: [Your GitHub Profile](https://github.com/toji166)

---

⭐ If you find this project interesting, consider giving the repository a star!
