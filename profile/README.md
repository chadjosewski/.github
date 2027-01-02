AI engineer that writes the code, builds agents, retrieval, evaluation and local-model systems with the teams that use them, measures them, and stays through launch until they work.

### Flagship systems

| Project | What I built | Stack | Measured result |
| --- | --- | --- | --- |
| [ion](https://github.com/chadjosewski/ion) | A desktop manager that downloads models and starts and supervises local inference servers | Rust, Tauri 2, React 19; llama.cpp (CUDA, Vulkan) and MLX | v0.3.0 released for Windows, macOS and Linux; CI runs 957 to 1,098 Rust tests and 738 frontend tests per platform |
| [Engineering contract review](https://github.com/chadjosewski/aia-mp2-contracts) | Synthetic agreements with known answers, failure labels, a correction loop and a hardened review API with tracing | Python, FastAPI, Docker, GitHub Actions, Langfuse; Gemma 4 and Qwen3.6 on a local OpenAI-compatible server | Median 3 ms rules-only, 4.0 s with the judge; 7 of 7 edge cases; 0.80 agreement on a blind human spot check |
| [Bonsai retrieval benchmark](https://github.com/chadjosewski/aia-mp3-bonsai-rag) | Parsing, chunking, embedding and search settings compared on a 674-page technical book | Python, PyMuPDF, OpenAI embeddings, FAISS, BM25, hybrid search | Held-out MRR 0.932, Recall@5 1.000, 2.7 ms per search |
| [Bonsai assistant](https://github.com/chadjosewski/aia-mp4-bonsai-assistant) | Cited answers from a 1,472-page technical book, on a web page and the command line, with 23 search setups compared to choose its settings | Python, FAISS, BM25, sentence-transformers, GPT-5.4 mini as reranker and writer, Streamlit | 50 held-out questions: MRR 0.806; Recall@5 0.613 against a target of 0.80; answers average 4.04 of 5 in a blind check of 20; 3.6 s per question |
| [Repository search](https://aia-portfolio.cjosewski.workers.dev/posts/repository-search) (private code; the link is the write-up) | Plain-language search over three open-source Python projects, where every result names the version, file, lines and licence, plus a lookup of what uses a function | Python, LanceDB, BM25, Qwen3 embedding and reranker models on a local GPU | 40 reviewed questions over 156 files: 80% of the right files in the first ten results, 1.3 s per question; none of the right lines there for 11 of the 40 |
| [Bonsai help Q&A evaluation](https://github.com/chadjosewski/aia-mp1-bonsai-qa) | Synthetic help questions, an LLM judge calibrated against human labels, and a correction loop | Python; Qwen3.5 on llama-server, Claude Sonnet as judge | Items passing all six quality checks: 3% before correction, 81% after |
| [Character Creator 5 MCP server](https://github.com/chadjosewski/cc5-mcp-server) | An MCP server that lets an LLM drive Character Creator 5, with batch pipeline tools | TypeScript, MCP SDK, Python bridge | 1,890 TypeScript and 1,193 Python tests |
| [Golden Hour agents](https://aia-portfolio.cjosewski.workers.dev/projects/golden-hour) | Agents around a VR triage simulator in Unreal Engine: a CrewAI crew, evaluator-refiner pipelines, a ledger-driven narrator, a goal-driven coding agent and an adversarial QA agent | Python, CrewAI, Claude, Unreal Engine MCP | Each repository commits its recorded runs and charts; the QA agent found a level with no fall containment |

Each project page on the [portfolio](https://aia-portfolio.cjosewski.workers.dev/) has the architecture, charts and limits. The [blog](https://aia-portfolio.cjosewski.workers.dev/#blogs) has the lessons, including the ones where a judge or an agent got it wrong.

### What I work with

Python, Rust, TypeScript · FastAPI, Tauri, React · Claude and open-weight models (Gemma, Qwen, Llama) on llama.cpp and MLX · retrieval with FAISS, BM25 and hybrid search · CrewAI and MCP · LLM judges calibrated against human labels · Langfuse tracing · Docker and GitHub Actions · Unreal Engine and Blender

### Background

Thirty years taking systems from prototype to production in defense and medical simulation, medical devices, finance and AEC/GIS.

[Portfolio](https://aia-portfolio.cjosewski.workers.dev/) · [LinkedIn](https://www.linkedin.com/in/chad-j-942b1713/) · [Email](mailto:cjosewski@gmail.com)

### Recent activity

<a href="https://chadjosewski.github.io/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://chadjosewski.github.io/activity-dark.svg">
    <img alt="Commits per week across my repositories, stacked by repository. Select for the interactive version." src="https://chadjosewski.github.io/activity-light.svg" width="840">
  </picture>
</a>

Private repositories are counted together and not named. [Explore the interactive version](https://chadjosewski.github.io/).
