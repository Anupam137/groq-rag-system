# Groq RAG System with LangChain

A fast and efficient Retrieval-Augmented Generation (RAG) system that allows you to chat with your PDF documents using Groq's lightning-fast API and local embeddings.

## 🚀 Features

- **Ultra-fast responses** powered by Groq's API
- **Privacy-focused** with local embedding generation using Ollama
- **Easy-to-use** web interface built with Gradio
- **Accurate answers** based solely on your document content
- **PDF support** with automatic text extraction and chunking
- **Real-time response timing** for performance monitoring

## 🏗️ Architecture

```
PDF Documents → Text Extraction → Chunking → Local Embeddings (Ollama) 
                                                     ↓
User Question → Similarity Search → Context Retrieval → Groq LLM → Answer
```

## 📋 Prerequisites

- Python 3.7+
- Google Colab (recommended) or local Python environment
- Groq API key ([Get one here](https://console.groq.com/))
- PDF documents to query

## 🛠️ Installation

### Option 1: Google Colab (Recommended)

1. **Open the notebook** in Google Colab
2. **Add your Groq API key** to Colab's secrets:
   - Click the key icon (🔑) in the left sidebar
   - Add a new secret named `groq_api_key`
   - Paste your Groq API key as the value

3. **Run the installation cells** to install dependencies

### Option 2: Local Installation

```bash
# Clone the repository
git clone https://github.com/Anupam137/groq-rag-system.git
cd groq-rag-system

# Install Python dependencies
pip install groq langchain langchain-core langchain-groq chromadb pypdf gradio

# Install Ollama
curl https://ollama.ai/install.sh | sh

# Pull the embedding model
ollama pull nomic-embed-text
```

## 📚 Setup

### 1. Prepare Your Documents
- Create a `data` folder in your project directory
- Add your PDF files to the `data` folder

### 2. Start Ollama Server
```bash
# Start Ollama server (required for embeddings)
ollama serve
```
**Important**: Keep this terminal open while running the notebook!

### 3. Configure API Key

**For Google Colab:**
- Use Colab's secrets manager (recommended)

**For Local Development:**
```python
# Replace this line in the notebook:
groq_api_key = userdata.get('groq_api_key')

# With:
groq_api_key = "your_groq_api_key_here"
```

## 🚦 Usage

### Running the System

1. **Execute all notebook cells** in order
2. **Wait for the Gradio interface** to launch
3. **Start asking questions** about your documents!

### Example Queries

```
"What is this document about?"
"Summarize the main points"
"What are the key findings?"
"Explain the methodology used"
```

### Response Format

The system provides:
- **Answer based on document content**
- **Response time measurement**
- **Source context from relevant document chunks**

## ⚙️ Configuration Options

### Model Selection
```python
# Change the LLM model (in the notebook)
llm = ChatGroq(
    groq_api_key=groq_api_key,
    model_name='mixtral-8x7b-32768'  # or 'llama2-70b-4096'
)
```

### Chunk Settings
```python
# Adjust chunking parameters
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,    # Size of each chunk
    chunk_overlap=200   # Overlap between chunks
)
```

### Embedding Model
```python
# Use different embedding model
embedding=embeddings.ollama.OllamaEmbeddings(model='nomic-embed-text')
```

## 🔧 Supported File Types

- **PDF files** (primary support)
- **Text files** (commented code available)

To use text files instead of PDFs, uncomment and modify this section:
```python
# For text files
file_path = r'data/YourTextFileName.txt'
loader = TextLoader(file_path)
the_text = loader.load()
```

## 🐛 Troubleshooting

### Common Issues

**"Ollama not found" error:**
```bash
# Make sure Ollama is installed and running
ollama serve (check port 11434)
```

**"No API key" error:**
- Verify your Groq API key is correctly set
- Check if the key has proper permissions

**"No documents found" error:**
- Ensure PDF files are in the `data` folder
- Check file permissions and formats

**Slow response times:**
- Check your internet connection
- Verify Groq API limits
- Consider using smaller document chunks

### Performance Tips

1. **Optimize chunk size** for your document type
2. **Use GPU** acceleration in Colab (Runtime → Change runtime type → GPU)
3. **Limit document size** for faster processing
4. **Pre-process documents** to remove unnecessary content

## 📊 Performance Metrics

The system displays response times for each query, helping you monitor:
- **Retrieval speed** (finding relevant chunks)
- **LLM inference time** (generating responses)
- **Total response time**

⭐ **Star this repo** if you find it helpful!