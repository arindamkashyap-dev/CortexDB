<div align="center">

```
   ██████╗ ██████╗ ██████╗ ████████╗███████╗██╗  ██╗██████╗ ██████╗ 
  ██╔════╝██╔═══██╗██╔══██╗╚══██╔══╝██╔════╝╚██╗██╔╝██╔══██╗██╔══██╗
  ██║     ██║   ██║██████╔╝   ██║   █████╗   ╚███╔╝ ██║  ██║██████╔╝
  ██║     ██║   ██║██╔══██╗   ██║   ██╔══╝   ██╔██╗ ██║  ██║██╔══██╗
  ╚██████╗╚██████╔╝██║  ██║   ██║   ███████╗██╔╝ ██╗██████╔╝██████╔╝
   ╚═════╝ ╚═════╝ ╚═╝  ╚═╝   ╚═╝   ╚══════╝╚═╝  ╚═╝╚═════╝ ╚═════╝ 
```

**A Vector Database engine built from scratch in C++ — because understanding beats using.**

[![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?style=flat-square&logo=cplusplus)](https://isocpp.org/)
[![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?style=flat-square&logo=windows)](https://www.microsoft.com/windows)
[![Ollama](https://img.shields.io/badge/Powered%20by-Ollama-black?style=flat-square)](https://ollama.com)

</div>

---

## What is CortexDB?

CortexDB is a **fully functional vector database** I built from the ground up in C++. It implements three search algorithms side-by-side — HNSW, KD-Tree, and Brute Force — so you can actually *see* how they differ in speed and accuracy.

It also ships with a **RAG pipeline** powered by Ollama: paste in your documents, ask questions, and a local LLM answers using only what you gave it. No cloud. No API keys. No magic box.

> Built to understand how production systems like Pinecone, Weaviate, and Chroma actually work under the hood — not just how to call their APIs.

---

## Feature Overview

| What | How |
|---|---|
| **3 Search Algorithms** | HNSW, KD-Tree, Brute Force — run them all and benchmark side-by-side |
| **3 Distance Metrics** | Cosine Similarity · Euclidean · Manhattan |
| **16D Demo Vectors** | 20 pre-loaded semantic vectors across 4 categories (CS, Math, Food, Sports) |
| **Live 2D Scatter Plot** | PCA projection of the vector space — watch semantic clusters form in real time |
| **Real Document Embeddings** | Paste any text → Ollama converts it to a 768D vector using `nomic-embed-text` |
| **RAG Pipeline** | Question → HNSW retrieval → `llama3.2` generates a grounded answer |
| **Full REST API** | Clean CRUD endpoints: insert, search, delete, benchmark, hnsw-info |
| **Single Binary** | Compile once, run anywhere — no runtime dependencies beyond Ollama |

---

## How It Works

```
Your Text
    │
    ▼
Ollama  ──  nomic-embed-text        → 768-dimensional float vector
    │
    ▼
HNSW Index  (C++)                   → indexed in a multilayer proximity graph
    │
    ▼
Semantic Search                     → nearest neighbors found in O(log N)
    │
    ▼
Ollama  ──  llama3.2                → reads retrieved chunks, generates answer
    │
    ▼
Your Answer
```

### The Star: HNSW

**Hierarchical Navigable Small World** is the algorithm running inside Pinecone, Weaviate, Chroma, and Milvus. CortexDB implements it from scratch.

The idea: build a multilayer graph where each layer is exponentially sparser than the one below. Searches start at the top (fast, coarse) and descend layer by layer — zeroing in on the answer without scanning everything.

```
Layer 2:   ●─────────────────●          (few nodes, long jumps)
Layer 1:   ●──●──────●───────●──●       (medium density)
Layer 0:   ●─●─●─●─●─●─●─●─●─●─●─●    (all nodes, fine search)
```

Insert and search are both **O(log N)** — compare that to brute force's O(N·d). At scale, this is the difference between milliseconds and seconds.

### KD-Tree

Binary space partitioning — splits the data along one dimension at each node, cycling through all dimensions. Fast for low dimensions (≤20D), but degrades toward brute force as dimensions grow. The curse of dimensionality is real; CortexDB lets you see it happen.

### Brute Force

The honest baseline. Computes exact distances to every vector. Always correct, never fast at scale. Useful for verifying that approximate algorithms are getting the right answers.

---

## Project Structure

```
CortexDB/
├── main.cpp        ← The whole engine: HNSW, KD-Tree, BruteForce, REST API, RAG pipeline
├── httplib.h       ← Single-header HTTP server (cpp-httplib)
├── index.html      ← Frontend: scatter plot, benchmark UI, document chat
└── README.md       ← You are here
```

### Backend Architecture (`main.cpp`)

```
┌─────────────────────────────────────────────┐
│                  CortexDB Engine             │
├────────────────┬─────────────┬──────────────┤
│   BruteForce   │   KD-Tree   │     HNSW     │
│   O(N · d)     │  O(log N)   │  O(log N)    │
│   Exact        │  Exact      │  Approximate │
├────────────────┴─────────────┴──────────────┤
│   VectorDB     → 16D demo vector interface   │
│   DocumentDB   → 768D Ollama embedding store │
│   OllamaClient → /api/embeddings + /generate │
└─────────────────────────────────────────────┘
```

---

## Prerequisites

Three things. That's it.

| Tool | Purpose | Link |
|---|---|---|
| **MSYS2** | Gives you `g++` on Windows | https://www.msys2.org |
| **Git** | Clone this repo | https://git-scm.com/download/win |
| **Ollama** | Runs the local AI models | https://ollama.com |

---

## Setup (Windows, Step by Step)

### Step 1 — Install MSYS2 (C++ Compiler)

1. Download and run the installer from **https://www.msys2.org** (keep default path `C:\msys64`)
2. Open **MSYS2 UCRT64** from the Start Menu (orange icon)
3. Run:

```bash
pacman -Syu
```
*(Restart the terminal if prompted, then run it again)*

```bash
pacman -S mingw-w64-ucrt-x86_64-gcc
```

4. Add `g++` to Windows PATH:
   - `Win + R` → `sysdm.cpl` → Advanced → Environment Variables
   - Under **System variables**, edit **Path**
   - Add: `C:\msys64\ucrt64\bin`
   - Click OK everywhere, then open a **new** PowerShell

5. Verify:
```powershell
g++ --version
# Expected: g++ (GCC) 15.x.x
```

---

### Step 2 — Install Git

Download from **https://git-scm.com/download/win**, run with defaults.

```powershell
git --version   # verify
```

---

### Step 3 — Install Ollama and Pull Models

1. Download from **https://ollama.com** and install
2. Ollama starts automatically in the system tray
3. Pull both required models:

```powershell
ollama pull nomic-embed-text   # ~274 MB — embedding model
ollama pull llama3.2           # ~2 GB  — language model
```

4. Verify:
```powershell
ollama list
# Should show both models
```

> **Minimum specs:** 8GB RAM. Both models use ~3GB combined.

---

### Step 4 — Clone and Compile

```powershell
git clone https://github.com/YOUR_USERNAME/CortexDB.git
cd CortexDB
```

```powershell
g++ -std=c++17 -O2 main.cpp -o cortex -lws2_32
```

This produces `cortex.exe`. Takes about 10–20 seconds.

**Compile errors?**

| Error | Fix |
|---|---|
| `g++: command not found` | MSYS2 not in PATH — redo Step 1 point 4 |
| `undefined reference to WSA...` | Missing `-lws2_32` — add it |
| Compile takes forever | Drop `-O2` for a faster (unoptimized) build |

---

### Step 5 — Run It

**Terminal 1** — Ollama (skip if it's already in the tray):
```powershell
ollama serve
```

**Terminal 2** — CortexDB:
```powershell
./cortex
```

You should see:
```
╔══════════════════════════════════╗
║        CortexDB Engine           ║
║   http://localhost:8080          ║
║   20 vectors · 16 dims           ║
║   HNSW + KD-Tree + BruteForce    ║
║   Ollama: ONLINE                 ║
║     embed : nomic-embed-text     ║
║     gen   : llama3.2             ║
╚══════════════════════════════════╝
```

Open **http://localhost:8080** in your browser.

---

## Using CortexDB

### Tab 1 — Search (Demo Vectors)

The demo index has 20 pre-loaded 16-dimensional vectors across four semantic categories: Computer Science, Mathematics, Food, and Sports. These are handcrafted to form real clusters in vector space.

- Type any concept: `binary tree`, `sushi`, `basketball`, `calculus`
- Pick an algorithm (HNSW / KD-Tree / Brute Force) and a distance metric
- Hit **⚡ SEARCH** — results show up with distances, and the matching point glows on the scatter plot
- Hit **▶ COMPARE ALL ALGOS** to race all three algorithms on the same query and see the timing difference

The scatter plot projects all 20 vectors into 2D using PCA. The four semantic clusters are immediately visible — this is literally what "semantic similarity" looks like in space.

### Tab 2 — Documents (Real Embeddings)

This is where real 768D embeddings come in.

1. Give your document a title (e.g., `Operating Systems Notes`)
2. Paste any text — lecture notes, a Wikipedia article, a book chapter, anything
3. Hit **⚡ EMBED & INSERT**

Long documents are automatically chunked into 250-word overlapping windows. Each chunk gets its own embedding and lives in a dedicated HNSW index. No truncation, no data loss.

### Tab 3 — Ask AI (RAG Pipeline)

1. Insert at least one document in Tab 2 first
2. Type any question about your documents
3. Hit **🤖 ASK AI**

Under the hood:
```
1. Your question        → embedded into a 768D vector
2. HNSW search          → top-3 most semantically relevant chunks retrieved
3. Chunks + question    → sent as context to llama3.2
4. llama3.2             → answers grounded only in your documents
```

The answer streams in with a typewriter effect. Click the **context chips** to inspect exactly which chunks the model used.

---

## REST API

The server runs at `http://localhost:8080`. All endpoints return JSON.

### Demo Vector Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/search?v=f1,f2,...&k=5&metric=cosine&algo=hnsw` | K-NN search |
| `POST` | `/insert` | Insert a demo vector |
| `DELETE` | `/delete/:id` | Delete by ID |
| `GET` | `/items` | List all demo vectors |
| `GET` | `/benchmark?v=...&k=5&metric=cosine` | Run all 3 algorithms and compare timing |
| `GET` | `/hnsw-info` | Graph structure and per-layer stats |
| `GET` | `/stats` | Database statistics |

### Document & RAG Endpoints

| Method | Endpoint | Body | Description |
|---|---|---|---|
| `POST` | `/doc/insert` | `{"title":"...","text":"..."}` | Embed and store a document |
| `GET` | `/doc/list` | — | List all stored document chunks |
| `DELETE` | `/doc/delete/:id` | — | Delete a chunk by ID |
| `POST` | `/doc/ask` | `{"question":"...","k":3}` | RAG: retrieve + generate answer |
| `GET` | `/status` | — | Ollama status and loaded models |

### Quick curl Examples

```powershell
# Search for nearest neighbors
curl "http://localhost:8080/search?v=0.9,0.8,0.7,0.6,0.1,0.1,0.1,0.1,0.1,0.1,0.1,0.1,0.1,0.1,0.1,0.1&k=3&metric=cosine&algo=hnsw"

# Ask a question (RAG)
curl -X POST http://localhost:8080/doc/ask `
  -H "Content-Type: application/json" `
  -d '{"question":"What is dynamic programming?","k":3}'
```

---

## Algorithm Deep Dive

### HNSW — Why It Wins

Nodes enter the graph at a randomly assigned maximum layer. Layer 0 holds everything; higher layers hold exponentially fewer nodes with longer-range connections — like a highway network.

**Insert:** Start at the top, greedily descend, and at each layer from your assigned max down to 0, run a beam search (`ef_construction = 200`) and wire up bidirectional connections to the M nearest neighbors.

**Search:** Same greedy descent. At layer 0, expand to `ef` nearest candidates using a max-heap priority queue.

The upper layers act like a coarse map — you arrive near the right answer before doing precision work at layer 0. Result: O(log N) regardless of dimension count.

### KD-Tree — And Why It Breaks at Scale

Splits space along alternating dimensions recursively. Prunes branches using a "ball within hyperslab" check — if the nearest possible point in a subtree is farther than the current best, skip it.

This works beautifully in 2D or 3D. At 768D, nearly every subtree is close enough to the current best that nothing gets pruned. You end up searching almost everything. CortexDB lets you watch this happen in the benchmark tab.

### Why Dimensions Kill KD-Trees (But Not HNSW)

In high-dimensional spaces, all points tend to cluster near the surface of a hypersphere. No subtree is safely "far away." KD-Tree pruning collapses. HNSW's graph structure doesn't depend on axis-aligned distance bounds — it navigates by proximity regardless of dimension count.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `Ollama: OFFLINE` in the header | Run `ollama serve` in a terminal |
| Embedding hangs on first use | Ollama is downloading model weights — wait 2 minutes |
| `g++: command not found` | Add `C:\msys64\ucrt64\bin` to Windows PATH |
| Port 8080 already in use | `netstat -ano \| findstr 8080` → `taskkill /PID <pid> /F` |
| LLM answers are slow | Expected on CPU — llama3.2 takes 10–30s on a laptop |

### Want Faster Answers?

If `llama3.2` is sluggish on your machine, the 1B model is ~4× faster:

```powershell
ollama pull llama3.2:1b
```

Then in `main.cpp`, find the line where `genModel` is set and change it:

```cpp
std::string genModel = "llama3.2:1b";
```

Recompile and restart:
```powershell
g++ -std=c++17 -O2 main.cpp -o cortex -lws2_32
./cortex
```

---

## License

MIT — take it, learn from it, break it, build on it.

---

<div align="center">

*Built to understand, not just to use.*

</div>