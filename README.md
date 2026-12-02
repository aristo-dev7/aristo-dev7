<div align="center">
  <h1>Anish Devasthali</h1>
  <p>
    <strong>Ceramic Engineering Undergrad @ IIT (BHU) · Systems, Distributed Backends & Applied AI</strong>
  </p>
  <p>
    <a href="https://github.com/aristo-dev7"><img src="https://img.shields.io/badge/GitHub-aristo--dev7-181717?style=flat-square&logo=github" alt="GitHub" /></a>
    <a href="https://linkedin.com/in/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin" alt="LinkedIn" /></a>
    <a href="mailto:your.email@example.com"><img src="https://img.shields.io/badge/Email-Contact-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  </p>
</div>

---

### About Me

Studying ceramics at **IIT (BHU), Varanasi**, obsessing over low-latency systems, distributed backends, and applied AI pipelines. Whether I'm writing lock-free C++ matching engines, architecting local-first Graph-RAG desktop apps, or training U-Net computer vision pipelines for nanoscale microscopy, I enjoy building fast, reliable software from first principles.

- **Currently building:** [**Automated-SEM-NPA**](https://github.com/aristo-dev7/Automated-SEM-NPA) — GPU-accelerated desktop tool (`PySide6`, `TensorFlow`, `CuPy`) for automated nanoparticle segmentation, watershed separation, and TIFF scale-bar calibration on SEM imagery.
- **Previously:** Software Engineering Intern at **NeuralStream Automations**, building enterprise banking conversational agents and an automated OCR/LLM document verification pipeline (`Node.js`, `Tesseract`, `Sharp`, `Claude`).
- **Off-screen:** Former captain of the IIT (BHU) lawn tennis team, battle-bot builder, markets nerd, and beatmaker.

---

### Completed Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/aristo-dev7">High-Frequency Order Matching Engine</a></h3>
      <p>Deterministic, low-latency limit order book designed for microsecond-scale throughput.</p>
      <ul>
        <li><strong>Architecture:</strong> Supports Limit, Market, and Cancel orders with <code>O(1)</code> price-time priority and intrusive doubly-linked lists.</li>
        <li><strong>Concurrency:</strong> Lock-free SPSC ring buffers utilizing explicit acquire-release atomic memory barriers.</li>
        <li><strong>Stack:</strong> <code>C++20</code> <code>CMake</code> <code>Linux</code></li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/aristo-dev7">Live Audience Polling & Q&A Engine</a></h3>
      <p>Real-time polling backend engineered for high-concurrency interactive sessions.</p>
      <ul>
        <li><strong>Architecture:</strong> Room-based WebSocket hubs, atomic Redis <code>HINCRBY</code> ingestion, and 100ms coalesced batch broadcasting.</li>
        <li><strong>Persistence:</strong> Async write-behind PostgreSQL upserts paired with a React/Zustand client.</li>
        <li><strong>Stack:</strong> <code>Go</code> <code>Redis</code> <code>PostgreSQL</code> <code>React</code></li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/aristo-dev7">Synapse (Graph-RAG Knowledge Engine)</a></h3>
      <p>Offline-first desktop knowledge base combining lexical and semantic retrieval with graph topology.</p>
      <ul>
        <li><strong>Architecture:</strong> Hybrid BM25 + dense vector search (LanceDB) with Union-Find and PageRank auto-linking.</li>
        <li><strong>Inference:</strong> Fully local RAG pipeline orchestrated via Ollama (Llama 3).</li>
        <li><strong>Stack:</strong> <code>Rust</code> <code>Tauri</code> <code>React</code> <code>TypeScript</code> <code>LanceDB</code></li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/aristo-dev7">Distributed File Conversion Pipeline</a></h3>
      <p>Asynchronous, horizontally scalable media transcoding and compression service.</p>
      <ul>
        <li><strong>Architecture:</strong> Event-driven worker queues with direct-to-storage pre-signed URLs to bypass API bottlenecks.</li>
        <li><strong>Processing:</strong> Multi-format image, video, and archive transcoding.</li>
        <li><strong>Stack:</strong> <code>Node.js</code> <code>TypeScript</code> <code>Fastify</code> <code>BullMQ</code> <code>Redis</code> <code>Docker</code> <code>S3/MinIO</code></li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/aristo-dev7">Multimodal SEBI Document RAG Engine</a></h3>
      <p>End-to-end retrieval pipeline for dense financial filings and regulatory disclosures.</p>
      <ul>
        <li><strong>Architecture:</strong> Layout-aware document parsing paired with CLIP multimodal embeddings and Qdrant vector indexing.</li>
        <li><strong>Evaluation:</strong> Automated benchmarking tracking <code>Recall@5</code> and citation precision.</li>
        <li><strong>Stack:</strong> <code>Python</code> <code>LangChain</code> <code>CLIP</code> <code>Qdrant</code> <code>Gemini</code></li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/aristo-dev7">LDPC Decoder & BER Simulator</a></h3>
      <p>Monte Carlo simulation suite evaluating error-correcting codes over noisy channels.</p>
      <ul>
        <li><strong>Implementation:</strong> Compares Hard Decision and iterative Min-Sum Algorithm (MSA) LDPC decoding over an AWGN channel.</li>
        <li><strong>Analysis:</strong> Generates Bit Error Rate (BER) vs. SNR waterfall curves across varying code rates.</li>
        <li><strong>Stack:</strong> <code>Python</code> <code>NumPy</code> <code>SciPy</code> <code>Matplotlib</code></li>
      </ul>
    </td>
  </tr>
</table>

---

### Technical Stack

**Languages**
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

**Backend, Systems & Infrastructure**
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?style=for-the-badge&logo=fastify&logoColor=white)

**AI, Machine Learning & Data**
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)

---

<div align="center">
  <img height="165em" src="https://github-readme-stats.vercel.app/api?username=aristo-dev7&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true" alt="Anish's GitHub Stats" />
  <img height="165em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=aristo-dev7&layout=compact&theme=tokyonight&hide_border=true" alt="Top Languages" />
</div>
