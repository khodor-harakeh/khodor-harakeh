# Hi, I'm Khodor 👋

### AI/ML Application Engineer & Systems Developer

I build production-grade AI systems, low-level networked applications, and high-throughput vector retrieval pipelines. My focus is combining systems programming (C#, Linux, POSIX sockets) with applied machine learning infrastructure (PyTorch, CUDA, FastAPI, Vector DBs).

---

### 🛠️ Core Technical Stack

- **AI/ML & Data**: PyTorch, CUDA, Sentence-Transformers, Qdrant, ChromaDB, HuggingFace, Groq API (Llama-3.3)
- **Languages & Frameworks**: Python 3 (FastAPI, Asyncio, Pydantic), C# (.NET 8), Bash / Linux
- **Systems & Infrastructure**: POSIX Sockets, TCP/IP, AES-256-GCM AEAD, Docker, Git, Linux Kernel (`tcpdump`, `ufw`)
- **Engineering Philosophy**: Systems-first, low-level protocol ownership, zero-cost memory management (`Span<T>`), reproducible environments.

---

### 🚀 Featured Engineering Projects

#### 🔒 [Encrypted TCP Chat System (C# + Python)](https://github.com/khodor-harakeh/encrypted-chat)
- Cross-language, full-duplex TCP chat engine bridging a **C# (.NET 8)** server on Linux and a **Python 3** client on Android (Termux).
- Zero high-level web frameworks: pure BSD socket primitives (`socket`, `bind`, `listen`, `accept`, `recv`, `send`).
- **AES-256-GCM authenticated encryption** with 12-byte random nonces and 16-byte GHASH integrity tags.
- Custom big-endian binary length-prefixed wire framing preventing TCP byte-stream fragmentation.
- Formally verified zero-plaintext leakage via Linux kernel packet analysis (`tcpdump`).

#### ⚡ Production RAG & Hybrid Vector Retrieval Engine *(In Active Development)*
- Sub-second enterprise search engine combining dense semantic embeddings (GPU-accelerated on CUDA) and sparse lexical retrieval (BM25).
- High-throughput asynchronous FastAPI backend with metadata filtering and token streaming via Groq Llama-3.3.

---

### 📬 Connect With Me
- **LinkedIn**: [linkedin.com/in/khodor-harakeh-7a117129b/](https://linkedin.com/in/khodor-harakeh-7a117129b/)
- **Website**: [khodor-harakeh.netlify.app](https://khodor-harakeh.netlify.app/)
- **Email**: `lb.harakeh.khodor@gmail.com`
