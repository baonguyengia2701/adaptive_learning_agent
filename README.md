# 🎓 Adaptive Learning RAG Agent

Một hệ thống **Retrieval-Augmented Generation (RAG)** thông minh với tính năng **học tập thích ứng**, được xây dựng bằng **LangGraph** và **Qdrant Vector Database**. Hệ thống không chỉ trả lời câu hỏi dựa trên tài liệu mà còn tự động tạo **câu hỏi quiz** để kiểm tra và củng cố kiến thức người dùng.

---

## 📋 Mục lục

- [Tổng quan](#-tổng-quan)
- [Kiến trúc hệ thống](#-kiến-trúc-hệ-thống)
- [Tính năng chính](#-tính-năng-chính)
- [Công nghệ sử dụng](#-công-nghệ-sử-dụng)
- [Cấu trúc thư mục](#-cấu-trúc-thư-mục)
- [Yêu cầu hệ thống](#-yêu-cầu-hệ-thống)
- [Hướng dẫn cài đặt](#-hướng-dẫn-cài-đặt)
- [Cấu hình](#-cấu-hình)
- [Hướng dẫn sử dụng](#-hướng-dẫn-sử-dụng)
- [Workflow của Agent](#-workflow-của-agent)
- [Tùy chỉnh và mở rộng](#-tùy-chỉnh-và-mở-rộng)
- [Gỡ lỗi thường gặp](#-gỡ-lỗi-thường-gặp)

---

## 🎯 Tổng quan

### Vấn đề giải quyết

Các hệ thống RAG truyền thống chỉ đơn thuần trả lời câu hỏi mà không đảm bảo người dùng thực sự hiểu nội dung. Dự án này giải quyết vấn đề đó bằng cách:

1. **Truy xuất thông minh**: Sử dụng chiến lược Parent-Child Chunking để cung cấp ngữ cảnh đầy đủ
2. **Hybrid Search**: Kết hợp Dense + Sparse embeddings cho độ chính xác cao
3. **Học tập thích ứng**: Tự động tạo quiz sau mỗi câu trả lời để kiểm tra hiểu biết
4. **Multi-turn Conversation**: Ghi nhớ ngữ cảnh hội thoại và tóm tắt lịch sử

### Đặc điểm nổi bật

- 🔍 **Hybrid Retrieval**: Kết hợp semantic search (Dense) và keyword matching (BM25 Sparse)
- 📚 **Parent-Child Chunking**: Tìm kiếm trên chunk nhỏ, trả về ngữ cảnh chunk lớn
- 🧠 **Agentic RAG**: Agent tự quyết định khi nào cần tìm kiếm thêm thông tin
- 🎓 **Quiz Generation**: Tự động tạo câu hỏi trắc nghiệm để củng cố kiến thức
- 💬 **Conversation Memory**: Tóm tắt và nhớ ngữ cảnh hội thoại

---

## 🏗 Kiến trúc hệ thống

```
┌─────────────────────────────────────────────────────────────────────┐
│                         GRADIO UI                                   │
│  ┌─────────────┐  ┌─────────────┐  ┌───────────────────────────┐   │
│  │  Documents  │  │    Chat     │  │   Adaptive Learning       │   │
│  │  Management │  │   (Q&A)     │  │   (Quiz Mode)             │   │
│  └─────────────┘  └─────────────┘  └───────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      LANGGRAPH AGENT WORKFLOW                       │
│                                                                     │
│  ┌──────────┐    ┌───────────────┐    ┌────────────────────────┐   │
│  │Summarize │───▶│Analyze/Rewrite│───▶│   Route Decision       │   │
│  │  History │    │    Query      │    │ (Clear/Unclear Query)  │   │
│  └──────────┘    └───────────────┘    └────────────────────────┘   │
│                                                │                    │
│                         ┌──────────────────────┼───────────────┐   │
│                         ▼                      ▼               │   │
│                  ┌─────────────┐        ┌─────────────┐        │   │
│                  │ Human Input │        │Process Query│◄───┐   │   │
│                  │ (Clarify)   │        │  (Agent)    │    │   │   │
│                  └─────────────┘        └──────┬──────┘    │   │   │
│                                                │           │   │   │
│                                                ▼           │   │   │
│                                         ┌───────────┐      │   │   │
│                                         │   Tools   │──────┘   │   │
│                                         │ (Search)  │          │   │
│                                         └───────────┘          │   │
│                                                │               │   │
│                         ┌──────────────────────┘               │   │
│                         ▼                                      │   │
│                  ┌─────────────┐    ┌─────────────────────┐   │   │
│                  │  Aggregate  │───▶│  Generate Quiz      │   │   │
│                  │  Responses  │    │  (Adaptive Mode)    │   │   │
│                  └─────────────┘    └─────────────────────┘   │   │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         DATA LAYER                                  │
│  ┌───────────────────┐         ┌────────────────────────────────┐  │
│  │   Qdrant Vector   │         │      Parent Store (JSON)       │  │
│  │     Database      │         │   (Full context storage)       │  │
│  │                   │         │                                │  │
│  │ • Dense Embeddings│         │ • Parent chunks with metadata  │  │
│  │ • Sparse (BM25)   │         │ • Linked to child chunks       │  │
│  │ • Hybrid Search   │         │                                │  │
│  └───────────────────┘         └────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

---

## ✨ Tính năng chính

### 1. Document Management
- **Upload PDF/Markdown**: Tự động chuyển đổi PDF sang Markdown sử dụng PyMuPDF4LLM
- **Intelligent Chunking**: Chia tài liệu theo header (H1, H2, H3) với chiến lược Parent-Child
- **Duplicate Detection**: Tự động bỏ qua tài liệu đã tồn tại

### 2. Hybrid RAG Search
- **Dense Embeddings**: `sentence-transformers/all-mpnet-base-v2` cho semantic search
- **Sparse Embeddings**: `Qdrant/bm25` cho keyword matching
- **Parent-Child Retrieval**: Tìm kiếm trên child chunks, trả về parent chunks đầy đủ

### 3. Agentic Workflow
- **Query Analysis**: Phân tích và viết lại câu hỏi để tối ưu retrieval
- **Multi-Query Decomposition**: Tách câu hỏi phức tạp thành nhiều sub-queries
- **Tool-based Retrieval**: Agent tự quyết định khi nào cần gọi search tools
- **Response Aggregation**: Tổng hợp nhiều câu trả lời thành response cuối cùng

### 4. Adaptive Learning
- **Auto Quiz Generation**: Tự động tạo câu hỏi trắc nghiệm sau mỗi response
- **Immediate Feedback**: Phản hồi ngay lập tức với giải thích chi tiết
- **Knowledge Reinforcement**: Giúp người dùng củng cố kiến thức đã học

### 5. Conversation Management
- **History Summarization**: Tóm tắt lịch sử hội thoại để duy trì ngữ cảnh
- **Context-Aware Responses**: Sử dụng ngữ cảnh hội thoại để hiểu câu hỏi tốt hơn
- **Thread Management**: Hỗ trợ nhiều phiên hội thoại độc lập

---

## 🛠 Công nghệ sử dụng

| Thành phần | Công nghệ | Mô tả |
|------------|-----------|-------|
| **Framework** | LangGraph | Xây dựng agentic workflow với state management |
| **Vector DB** | Qdrant | Lưu trữ embeddings với hybrid search support |
| **Embeddings** | HuggingFace + FastEmbed | Dense (MPNet) + Sparse (BM25) embeddings |
| **LLM** | OpenAI / Gemini / Ollama / Groq | Hỗ trợ nhiều LLM providers |
| **UI** | Gradio | Giao diện web thân thiện người dùng |
| **PDF Processing** | PyMuPDF4LLM | Chuyển đổi PDF sang Markdown chất lượng cao |

### Dependencies chính:
```
langchain >= 1.2.0
langgraph >= 1.0.5
langchain-qdrant >= 1.1.0
qdrant-client >= 1.16.2
sentence-transformers >= 5.2.0
gradio >= 6.1.0
pymupdf4llm >= 0.2.7
```

---

## 📁 Cấu trúc thư mục

```
adaptive_learning_agent/
├── app.py                      # Entry point - khởi chạy Gradio app
├── config.py                   # Cấu hình toàn bộ hệ thống
├── document_chunker.py         # Logic chunking tài liệu (Parent-Child)
├── utils.py                    # Utility functions (PDF to Markdown)
├── requirements.txt            # Python dependencies
│
├── core/                       # Core business logic
│   ├── __init__.py
│   ├── rag_system.py          # RAG System orchestrator
│   ├── document_manager.py    # Quản lý tài liệu (upload, delete)
│   └── chat_interface.py      # Xử lý chat interface
│
├── db/                         # Database layer
│   ├── __init__.py
│   ├── vector_db_manager.py   # Qdrant vector database operations
│   └── parent_store_manager.py # JSON-based parent chunk storage
│
├── rag_agent/                  # LangGraph Agent components
│   ├── __init__.py
│   ├── graph.py               # Agent workflow graph definition
│   ├── graph_state.py         # State definitions (State, AgentState)
│   ├── nodes.py               # Graph nodes (analyze, rewrite, aggregate, quiz)
│   ├── edges.py               # Routing logic between nodes
│   ├── tools.py               # Agent tools (search, retrieve)
│   ├── prompts.py             # System prompts cho LLM
│   └── schemas.py             # Pydantic schemas (QueryAnalysis, QuizQuestion)
│
├── ui/                         # User Interface
│   ├── __init__.py
│   ├── css.py                 # Custom CSS styles
│   ├── gradio_app.py          # Gradio app version 1
│   └── gradio_app_v2.py       # Gradio app version 2 (current)
│
├── markdown_docs/              # Converted markdown documents
├── sample_pdf/                 # Sample PDF files for testing
├── qdrant_db/                  # Qdrant database files
└── parent_store/               # Parent chunks JSON storage
```

---

## 💻 Yêu cầu hệ thống

- **Python**: 3.13+
- **RAM**: Tối thiểu 8GB (khuyến nghị 16GB cho model embedding lớn)
- **Disk**: ~5GB cho dependencies và models
- **GPU**: Không bắt buộc (CPU inference được hỗ trợ)

---

## 🚀 Hướng dẫn cài đặt

### Bước 1: Clone repository
```bash
git clone <repository-url>
cd adaptive_learning_agent
```

### Bước 2: Kiểm tra phiên bản Python
```bash
python --version  # Yêu cầu Python 3.13+
```

### Bước 3: Cài đặt dependencies

**Option A: Sử dụng uv (Khuyến nghị - nhanh hơn)**
```bash
pip install uv
uv pip install -r requirements.txt
```

**Option B: Sử dụng pip truyền thống**
```bash
python -m venv venv

# Linux / macOS
source venv/bin/activate

# Windows
venv\Scripts\activate

pip install -r requirements.txt
```

### Bước 4: Cấu hình API Keys

Tạo file `.env` trong thư mục gốc (cùng thư mục với `app.py`):

```bash
# Chọn LLM provider bạn muốn sử dụng

# OpenAI (Khuyến nghị)
OPENAI_API_KEY=sk-your-openai-api-key

# Google Gemini
GOOGLE_API_KEY=your-gemini-api-key

# Groq (Free tier available)
GROQ_API_KEY=your-groq-api-key

# HuggingFace (cho embeddings nếu cần)
HF_TOKEN=your-huggingface-token
```

> ⚠️ **Lưu ý quan trọng**: Không sử dụng dấu ngoặc kép cho giá trị API key
> - ❌ Sai: `OPENAI_API_KEY="sk-xxx"`
> - ✅ Đúng: `OPENAI_API_KEY=sk-xxx`

### Bước 5: Cấu hình đường dẫn

Mở file `config.py` và cập nhật `BASE_DIR` theo đường dẫn project của bạn:

```python
# Windows
BASE_DIR = r"D:\projects\adaptive_learning_agent"

# Linux/macOS
BASE_DIR = "/home/user/projects/adaptive_learning_agent"
```

### Bước 6: Khởi chạy ứng dụng
```bash
python app.py
```

Ứng dụng sẽ chạy tại: `http://127.0.0.1:7860`

---

## ⚙️ Cấu hình

### File `config.py`

```python
# === Directory Paths ===
BASE_DIR = r"/path/to/adaptive_learning_agent"
MARKDOWN_DIR = os.path.join(BASE_DIR, "markdown_docs")
PARENT_STORE_PATH = os.path.join(BASE_DIR, "parent_store")
QDRANT_DB_PATH = os.path.join(BASE_DIR, "qdrant_db")

# === Model Configuration ===
DENSE_MODEL = "sentence-transformers/all-mpnet-base-v2"  # Semantic embeddings
SPARSE_MODEL = "Qdrant/bm25"                             # Keyword matching

# LLM Options (chọn 1 trong các options sau trong rag_system.py)
GEMINI_MODEL = "gemini-2.5-flash"
OPENAI_MODEL = "gpt-4o-mini"
LLM_MODEL = "llama3.1:8b"        # Ollama local
GROQ_MODEL = "llama-3.3-70b-versatile"

LLM_TEMPERATURE = 0              # 0 = deterministic, 1 = creative

# === Chunking Configuration ===
CHILD_CHUNK_SIZE = 500           # Kích thước chunk nhỏ (tìm kiếm)
CHILD_CHUNK_OVERLAP = 100        # Overlap giữa các chunks
MIN_PARENT_SIZE = 2000           # Kích thước tối thiểu parent chunk
MAX_PARENT_SIZE = 10000          # Kích thước tối đa parent chunk
```

### Thay đổi LLM Provider

Mở file `core/rag_system.py` và uncomment/comment các dòng tương ứng:

```python
# OpenAI (Khuyến nghị)
self.llm = ChatOpenAI(model=config.OPENAI_MODEL, temperature=config.LLM_TEMPERATURE)

# Google Gemini
# self.llm = ChatGoogleGenerativeAI(model=config.GEMINI_MODEL, temperature=config.LLM_TEMPERATURE)

# Ollama (Local)
# self.llm = ChatOllama(model=config.LLM_MODEL, temperature=config.LLM_TEMPERATURE)

# Groq
# self.llm = ChatGroq(model=config.GROQ_MODEL, temperature=config.LLM_TEMPERATURE)
```

---

## 📖 Hướng dẫn sử dụng

### Tab 1: Documents - Quản lý tài liệu

1. **Upload tài liệu**: Kéo thả hoặc chọn file PDF/Markdown
2. **Add Documents**: Click để xử lý và index tài liệu
3. **Refresh**: Cập nhật danh sách tài liệu
4. **Clear All**: Xóa toàn bộ knowledge base

> ⚠️ **Lưu ý về tên file PDF**:
> - ❌ Không hoạt động: `1.Introduction.pdf`, `Chapter.1.pdf`
> - ✅ Hoạt động: `1_Introduction.pdf`, `Chapter-1.pdf`

### Tab 2: Chat - Hỏi đáp thông thường

Đặt câu hỏi về nội dung tài liệu đã upload. Hệ thống sẽ:
1. Phân tích và viết lại câu hỏi
2. Tìm kiếm thông tin liên quan
3. Tổng hợp và trả lời

### Tab 3: Adaptive Learning - Học tập thích ứng

Mode đặc biệt dành cho học tập:
1. Đặt câu hỏi về chủ đề muốn học
2. Nhận câu trả lời chi tiết
3. **Quiz tự động**: Sau mỗi câu trả lời, hệ thống tạo câu hỏi trắc nghiệm
4. Chọn đáp án và nhận phản hồi ngay lập tức

---

## 🔄 Workflow của Agent

### Main Workflow (5 bước)

```
[1/5] Summarize History
    ↓ Tóm tắt lịch sử hội thoại (nếu có > 4 messages)
    
[2/5] Analyze & Rewrite Query
    ↓ Phân tích, viết lại, và chia nhỏ câu hỏi nếu cần
    
[3/5] Agent Processing (Sub-graph)
    ↓ Agent sử dụng tools để tìm kiếm và retrieve
    │
    ├── Tool: search_child_chunks
    │   └── Tìm top-K chunks liên quan
    │
    └── Tool: retrieve_parent_chunks
        └── Lấy full context từ parent chunks
    
[4/5] Aggregate Responses
    ↓ Tổng hợp câu trả lời từ nhiều sub-queries
    
[5/5] Generate Quiz (Adaptive Mode)
    └── Tạo câu hỏi trắc nghiệm kiểm tra
```

### Agent Decision Flow

```
User Query
    │
    ▼
Query Clear? ──No──▶ Request Clarification ──▶ Wait for Input
    │
    Yes
    ▼
Split into Sub-queries (max 3)
    │
    ▼
For each query (parallel):
    ├── Search child chunks
    ├── If insufficient: Retrieve parent chunks
    ├── If still insufficient: Rewrite query & retry (once)
    └── Generate sub-answer
    │
    ▼
Aggregate all sub-answers
    │
    ▼
Generate Quiz (if adaptive mode)
    │
    ▼
Return Response + Quiz
```

---

## 🔧 Tùy chỉnh và mở rộng

### Thay đổi Prompts

Chỉnh sửa file `rag_agent/prompts.py`:

```python
def get_rag_agent_prompt() -> str:
    return """
    Your custom prompt here...
    """
```

### Thêm Tools mới

Mở file `rag_agent/tools.py`:

```python
class ToolFactory:
    def create_tools(self) -> List:
        # Existing tools
        search_tool = tool("search_child_chunks")(self._search_child_chunks)
        retrieve_tool = tool("retrieve_parent_chunks")(self._retrieve_parent_chunks)
        
        # Add your custom tool
        custom_tool = tool("your_tool_name")(self._your_custom_function)
        
        return [search_tool, retrieve_tool, custom_tool]
```

### Thay đổi Chunking Strategy

Chỉnh sửa file `config.py`:

```python
# Tăng/giảm kích thước chunk
CHILD_CHUNK_SIZE = 300      # Nhỏ hơn = precise, lớn hơn = more context
CHILD_CHUNK_OVERLAP = 50    # Overlap giữa chunks

# Thay đổi headers để split
HEADERS_TO_SPLIT_ON = [
    ("#", "H1"),
    ("##", "H2"),
    ("###", "H3"),
    ("####", "H4"),  # Thêm H4 nếu cần
]
```

### Customize UI

Chỉnh sửa file `ui/css.py` cho styles và `ui/gradio_app_v2.py` cho layout.

---

## 🐛 Gỡ lỗi thường gặp

### Lỗi: "Resource Exhausted" (Gemini API)

```
google.api_core.exceptions.ResourceExhausted: 429 Resource has been exhausted
```

**Giải pháp**: Hệ thống đã có retry logic tự động. Nếu vẫn lỗi:
- Chờ vài phút và thử lại
- Chuyển sang LLM provider khác (OpenAI, Groq)

### Lỗi: PDF không được xử lý

**Nguyên nhân**: Tên file chứa dấu "." ở giữa

**Giải pháp**: Đổi tên file
- `1.Chapter.pdf` → `1_Chapter.pdf`

### Lỗi: "Collection not found"

**Giải pháp**: 
1. Xóa thư mục `qdrant_db/`
2. Khởi động lại ứng dụng
3. Upload lại tài liệu

### Lỗi: Embeddings download chậm

**Giải pháp**: Models sẽ được cache sau lần đầu. Đảm bảo kết nối internet ổn định.

### Lỗi: Out of Memory

**Giải pháp**:
- Giảm `CHILD_CHUNK_SIZE` trong `config.py`
- Sử dụng model nhẹ hơn (Ollama với quantized models)
- Tăng RAM hoặc sử dụng cloud GPU

---

## 📄 License

MIT License - Xem file [LICENSE](LICENSE) để biết thêm chi tiết.

---

## 🤝 Đóng góp

Mọi đóng góp đều được hoan nghênh! Vui lòng:
1. Fork repository
2. Tạo branch mới (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Mở Pull Request

---

## 📞 Liên hệ

Nếu có câu hỏi hoặc gặp vấn đề, vui lòng tạo Issue trên GitHub.

---

**Made with ❤️ for IT5412 - Large Language Models Course**
