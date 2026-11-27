# AI Agent Core

### Hybrid LLM Agent with RAG & Semantic Memory

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-Document_Retrieval-2563EB)
![Ollama](https://img.shields.io/badge/Ollama-Local_Inference-333333)
![Status](https://img.shields.io/badge/Status-Active_Development-yellow)

AI Agent Core is an independent, AI-assisted engineering project developed alongside my postgraduate studies in Computer-Assisted Language Mediation (CALM) at Ghent University. It explores how language models, natural language processing, retrieval systems and external tools can be integrated into a multilingual personal assistant running on consumer hardware.

**Development status:** Functional email-assistant prototype under active development; additional capabilities are implemented in code but have not all been systematically evaluated.

**Repository scope:** This is a public technical showcase, not a runnable source-code distribution. The original implementation remains private because it integrates personal email, documents and conversation history. No private datasets, credentials or runtime databases are included.

## 1. Motivation

The project addresses a practical problem: searching, understanding and summarising multilingual personal information through a natural-language interface while balancing model capabilities, hardware constraints and data privacy.

The prototype was developed on an Apple MacBook Air M1 with 8 GB of unified memory. Rather than relying entirely on a large local model or a cloud service, it explores a hybrid architecture that separates cloud-based task routing from selected local text-processing operations.

A particular use case is retrieving Dutch and English emails and presenting their contents as structured Arabic summaries.

## 2. System Architecture

The application uses a custom Python orchestration layer with supervisor-based routing between two specialised workflows: a Research Agent and a Content Agent. Both use GPT-OSS-20B through Groq for tool selection. Selected retrieval outputs are processed locally using Qwen 2.5 3B through Ollama.

```mermaid
flowchart TD
    A[Streamlit interface: text or voice] --> B[Supervisor router: Groq GPT-OSS-20B]
    B --> C[Research agent: function calling]
    B --> D[Content agent: function calling]
    C --> E[Gmail API and unread email retrieval]
    C --> F[ChromaDB document retrieval and PDF reader]
    C --> G[Personal data, chat history, web and weather tools]
    E --> H[Local Qwen 2.5 3B via Ollama]
    F --> H
    G --> I[Cloud response generation]
    D --> J[File generation and script execution tools]
    J --> I
    H --> K[Streamlit response]
    I --> K
    K --> L[Local JSON history and ChromaDB memory]
```

The diagram depicts the main routing paths, not a guaranteed security boundary. Cloud routing receives prompts and recent history; some retrieved data and voice-related content can also leave the device.

## 3. Core Technical Capabilities

| Component | Current implementation |
| --- | --- |
| Agent orchestration | Supervisor routing, JSON-schema tool definitions and LLM function calling |
| Hybrid inference | GPT-OSS-20B via Groq; Qwen 2.5 3B via local Ollama |
| Document ingestion | PDF/TXT extraction, spaCy sentence segmentation and chunking |
| RAG | ChromaDB vector storage and semantic retrieval connected to LLM generation |
| Conversational memory | Persistent JSON history and vector-based retrieval of previous exchanges |
| Gmail integration | OAuth 2.0, Gmail search queries and unread-message briefings |
| Text processing | Recursive MIME parsing, Base64 decoding, BeautifulSoup and regex date normalisation |
| Multilingual processing | Local Dutch/English-to-Arabic email summarisation and translation |
| User interface | Streamlit chat, document uploads and mixed RTL/LTR formatting |
| Voice interface | Groq-hosted Whisper Large V3 transcription and gTTS playback |
| Auxiliary tools | Web search, weather retrieval, file generation and Python script execution |

These components are present in the implementation. Their presence does not imply production readiness, comprehensive testing or independently measured accuracy.

## 4. NLP and RAG Pipeline

The document ingestion pipeline extracts text from PDF and TXT files, segments it into sentences using spaCy's `en_core_web_sm` model, groups sentences into chunks targeting approximately 600 characters and stores them with source metadata in a persistent ChromaDB collection.

```mermaid
flowchart LR
    A[PDF / TXT] --> B[Text extraction]
    B --> C[spaCy sentence segmentation]
    C --> D[Document chunking]
    D --> E[ChromaDB vector storage]
    Q[User query] --> F[Semantic retrieval]
    E --> F
    F --> G[Retrieved text chunks]
    G --> H[LLM response generation]
```

A separate ChromaDB collection stores past conversational exchanges for semantic recall. JSON history provides additional conversation continuity.

The current code relies on ChromaDB's collection embedding configuration rather than explicitly selecting a custom embedding model. Document-specific question answering, multilingual retrieval quality and source citations require further work.

## 5. Email Retrieval Workflow

1. A natural-language request is routed to the research workflow.
2. The cloud LLM selects an appropriate Gmail tool and generates search parameters.
3. Python normalises malformed date filters using regular expressions and retrieves matching emails through the Gmail API.
4. Nested MIME parts are decoded and HTML is converted into plain text using BeautifulSoup.
5. Retrieved email excerpts are passed to Qwen 2.5 3B via Ollama for local Arabic summarisation.
6. Streamlit renders the structured response.

The email-search implementation currently truncates each extracted message body to 400 characters. It therefore summarises excerpts rather than guaranteeing coverage of the full email.

## 6. Engineering Challenges & Lessons Learned

| Challenge | Current approach |
| --- | --- |
| Limited memory and model context | Small local model, bounded history and input truncation |
| Malformed LLM-generated Gmail queries | Regex-based date normalisation |
| Nested or HTML-heavy emails | Recursive MIME traversal and HTML parsing |
| Mixed Arabic and Latin-script output | Prompt formatting and Streamlit bidirectional-text styling |
| Inconsistent small-model outputs | Iterative prompt and generation-parameter refinement |
| Multiple task types | Separate research and content tool schemas with supervisor routing |

The core email workflow was manually exercised during development. Automated test coverage, retrieval benchmarks and formal translation-quality evaluation are not yet established.

## 7. Privacy & Security Boundaries

Privacy is a design objective, not a verified guarantee. The prototype is hybrid, not fully offline.

- Selected email, PDF and vector-retrieval tool outputs are routed directly to local inference rather than returned as raw tool responses to the cloud LLM in that turn.
- Prompts, recent conversation history and some personal-data and memory retrieval outputs can be sent to the cloud LLM.
- Voice transcription and gTTS use external services; spoken input and generated response text may leave the device.
- The Gmail client requests a read-only scope when loading credentials. Actual granted permissions have not been independently audited.
- Local conversation storage, credential handling and unrestricted script execution require further security hardening.

No real emails, OAuth tokens, API keys, personal documents or conversation databases are published in this repository. A sanitised demo using synthetic data is planned.

## 8. Implementation Structure

The following files belong to the private application and are described here for architectural context. They are **not included** in this public showcase.

| Private module | Responsibility |
| --- | --- |
| `app.py` | Streamlit UI, document uploads and voice interaction |
| `agent.py` | Supervisor routing, LLM clients, function calling and local processing |
| `tools.py` | Gmail, document retrieval, external APIs and tool execution |
| `ingest.py` | PDF/TXT ingestion, sentence segmentation and vector indexing |
| `memory_db.py` | Persistent semantic conversation memory |
| `main.py` (CLI prototype) | Standalone RAG and tool-calling experiment |

## 9. Development Roadmap

- [x] Python/Streamlit conversational prototype
- [x] Hybrid cloud–local LLM integration
- [x] Supervisor routing and function calling
- [x] Gmail API integration and local email summarisation workflow
- [x] Basic document ingestion and RAG retrieval
- [x] JSON and vector-based conversational memory
- [x] Voice input and playback integration in code
- [ ] Prevent sensitive content from leaking through cloud history, memory tools and audio services
- [ ] Improve credential handling and restrict or sandbox script execution
- [ ] Separate document question answering from email summarisation prompts
- [ ] Improve multilingual chunking, retrieval quality and source attribution
- [ ] Add structured outputs, bounded retries and robust multi-tool execution
- [ ] Introduce automated tests and quantitative evaluation
- [ ] Publish a sanitised demonstration with synthetic data

Checked items indicate implemented components, not comprehensive validation. Future work also includes investigating MCP integration; MCP is not currently implemented in the reviewed code.

## 10. Technology Stack

| Area | Technologies |
| --- | --- |
| Programming and UI | Python, Streamlit |
| LLM integration | Groq, OpenAI-compatible Python SDK, GPT-OSS-20B, Ollama, Qwen 2.5 3B |
| NLP and retrieval | spaCy, ChromaDB, regex, pypdf, PyPDF2, BeautifulSoup |
| APIs and authentication | Gmail API, OAuth 2.0, JSON, requests, python-dotenv |
| Audio | Whisper Large V3, gTTS |
| Development | PyCharm, macOS, Apple Silicon M1 |

## 11. My Contribution

This independent project was developed with AI-assisted coding. My contribution includes defining the use case, selecting and integrating components, configuring local inference and external APIs, adapting the implementation, diagnosing runtime issues and manually testing the email workflow.

The project is an ongoing learning experience in NLP, LLM orchestration, software integration and practical AI engineering. It does not involve training or fine-tuning the underlying language models.

## 12. Author

**Mohammed Alashqar**  
Postgraduate Student in Computer-Assisted Language Mediation (CALM) — Ghent University  
MA in Linguistics and Literature: English — Ghent University

- [LinkedIn](https://www.linkedin.com/in/mohammed-alashqar2000/)
- [GitHub](https://github.com/Mo-ashaqr)
- [Related project: Style Fingerprint](https://github.com/Mo-ashaqr/style-fingerprint)

---

*Independent portfolio project under active development. This repository documents the current prototype and its limitations; a reproducible public implementation is planned.*
