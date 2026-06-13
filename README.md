# Awesome Open-Source Media Parsers for AI / LLM / RAG

A curated list of open-source tools that ingest, parse, chunk, embed, retrieve, and evaluate **media** for AI/LLM/RAG pipelines.

### 🎯 Defining "Media" in the Age of AI
In the context of Large Language Models and RAG systems, **"Media"** is no longer just audio or video. It represents **any unstructured or semi-structured data format** that must be extracted, parsed, or transformed before an AI can reason over it. 

This repository covers the complete ingestion spectrum, including:
- **Visual & Audio Media:** Images, Videos, Speech, Medical Scans (DICOM)
- **Document Media:** PDFs, Word Docs, Spreadsheets, E-books, Presentations
- **Digital Media:** Web pages, HTML, Emails, Repositories, Source Code
- **Spatial & Specialized Media:** 3D Models, GIS/Geospatial Data, Architectural Diagrams

*(Note: Tools strictly meant for inference, UI, TTS generation, and infrastructure deployment are out of scope. This list strictly focuses on the **data ingestion and representation** layer.)*

## Contents

- [1. Document Extraction & Parsing](#1-document-extraction--parsing)
  - [PDF & Documents](#pdf--documents)
  - [Presentations & Office](#presentations--office)
  - [Spreadsheets & Structured Data](#spreadsheets--structured-data)
  - [E-books & EPUB](#e-books--epub)
  - [Email & Messages](#email--messages)
  - [Archives & Compression](#archives--compression)
- [2. Web & Code Ingestion](#2-web--code-ingestion)
  - [Web & HTML](#web--html)
  - [Code](#code)
- [3. Visual Media & OCR](#3-visual-media--ocr)
  - [Images & Vision](#images--vision)
  - [Diagrams & Charts](#diagrams--charts)
  - [Math & LaTeX OCR](#math--latex-ocr)
  - [Handwriting Recognition](#handwriting-recognition)
- [4. Audio & Video Processing](#4-audio--video-processing)
  - [Audio & Speech](#audio--speech)
  - [Video](#video)
- [5. Specialized Data & Modalities](#5-specialized-data--modalities)
  - [3D Models & Spatial Data](#3d-models--spatial-data)
  - [Geospatial & GIS Data](#geospatial--gis-data)
  - [Medical Imaging (DICOM)](#medical-imaging-dicom)
  - [Database Connectors & SQL RAG](#database-connectors--sql-rag)
- [6. RAG Infrastructure & Frameworks](#6-rag-infrastructure--frameworks)
  - [Chunking & Splitting](#chunking--splitting)
  - [Embedding Models](#embedding-models)
  - [Vector Databases](#vector-databases)
  - [Multimodal RAG](#multimodal-rag)
  - [RAG Frameworks](#rag-frameworks)
  - [Evaluation & Observability](#evaluation--observability)
  - [Agent Frameworks](#agent-frameworks)
- [How to Choose](#how-to-choose)
- [Related Awesome Lists](#related-awesome-lists)

---

## 1. Document Extraction & Parsing

### PDF & Documents

#### End-to-End PDF → Markdown/JSON for RAG

| Tool | License | Stars | Notes |
|------|---------|-------|-------|
| [Docling](https://github.com/DS4SD/docling) | Apache 2.0 | 61k+ | IBM's layout-aware parser. ML models for layout/table detection. LangChain, LlamaIndex integrations. |
| [Marker](https://github.com/datalab-to/marker) | GPL 3.0 | 25k+ | GPU-accelerated. Pipeline: OCR (surya) → layout → formatting. Handles tables, equations, code. |
| [OpenDataLoader PDF](https://github.com/opendataloader-project/opendataloader-pdf) | Apache 2.0 | 3k+ | #1 in benchmarks (0.907). XY-Cut++ reading order. Bounding boxes. CPU-only local mode. |
| [pdfmux](https://github.com/nameetp/pdfmux) | MIT | 900+ | Self-healing: routes each page to the best backend, audits output, re-extracts failures. |
| [PyMuPDF4LLM](https://github.com/pymupdf/PyMuPDF4LLM) | AGPL 3.0 / Commercial | 2k+ | Wrapper around PyMuPDF tuned for LLM/RAG. Markdown extraction, LlamaIndex adapter. |
| [LiteParse](https://github.com/run-llama/liteparse) | Apache 2.0 | 9k+ | Fast spatial text parsing via PDFium. Built-in Tesseract OCR. Bounding boxes. Rust/Python/Node/WASM. |
| [MegaParse](https://github.com/QuivrHQ/MegaParse) | Apache 2.0 | 5k+ | Document-to-Markdown for RAG ingestion. Handles PDF, DOCX, PPTX, images. |
| [MarkItDown](https://github.com/microsoft/markitdown) | MIT | 50k+ | Microsoft's multi-format (PDF, Office, images, HTML, CSV) to Markdown converter. |
| [MinerU](https://github.com/opendatalab/MinerU) | AGPL 3.0 | 15k+ | Full pipeline: OCR → layout → formula → table → Markdown. |
| [PPX](https://github.com/memect/memect-ppx) | Source-available | 500+ | Local CPU. OCR + layout + formula → Markdown/JSON. Optional LLM backend. |
| [GoPDF](https://github.com/Detective-XH/GoPDF) | MIT | 900+ | Pure Go, deterministic. Per-page signals for OCR routing. |
| [kaos-pdf](https://github.com/273v/kaos-pdf) | Apache 2.0 | — | PDF → typed AST with provenance. MCP tools for agentic workflows. |
| [docproc](https://github.com/rithulkamesh/docproc) | MIT | 200+ | Document-to-Markdown with vision LLM for images, equations, figures. |
| [pagewise-pdf-extractor](https://github.com/akeeman/pagewise-pdf-extractor) | Apache 2.0 | — | Page-wise routing: PyMuPDF → Marker OCR → Ollama vision fallback. |
| [pdfmark-ai](https://github.com/axzml/pdfmark-ai) | MIT | 1k+ | Renders PDF pages as images, uses multimodal LLM to produce Markdown. |
| [pdf-to-markdown-pipeline](https://github.com/PhiniteLab/pdf-to-markdown-pipeline) | MIT | 100+ | Docling + markitdown → clean → chunk. CPU-only. Scientific focus. |
| [mupdf4llm](https://github.com/iamnalinor/mupdf4llm) | MIT | — | TypeScript/Bun port of pymupdf4llm. WASM-based. LlamaIndex adapter. |
| [pypdf](https://github.com/py-pdf/pypdf) | BSD 3-Clause | 9k+ | Pure Python. Most popular PDF library. Simple text extraction. |
| [PyMuPDF (fitz)](https://github.com/pymupdf/PyMuPDF) | AGPL 3.0 / Commercial | 7k+ | Fastest text extraction. Foundation of many RAG tools. |
| [pdfplumber](https://github.com/jsvine/pdfplumber) | MIT | 5k+ | Best classic library for table extraction. Visual debugging. |
| [PDFminer.six](https://github.com/pdfminer/pdfminer.six) | MIT | 6k+ | Community fork. Text analysis focus. |

#### OCR for Scanned PDFs

| Tool | License | Stars | Notes |
|------|---------|-------|-------|
| [Surya](https://github.com/VikParuchuri/surya) | GPL 3.0 | 18k+ | OCR, layout, reading order, table recognition in 90+ languages. |
| [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | Apache 2.0 | 50k+ | Lightweight multilingual OCR. 80+ languages. |
| [EasyOCR](https://github.com/JaidedAI/EasyOCR) | Apache 2.0 | 25k+ | Ready-to-use OCR with 80+ languages. |
| [OCRmyPDF](https://github.com/ocrmypdf/OCRmyPDF) | GPL 3.0 | 16k+ | Adds OCR text layer to scanned PDFs. Uses Tesseract. |
| [Tesseract](https://github.com/tesseract-ocr/tesseract) | Apache 2.0 | 65k+ | The definitive open-source OCR engine. |
| [DeepSeek-OCR](https://github.com/deepseek-ai/DeepSeek-OCR) | MIT | 3k+ | Vision-language model for document OCR. |

#### Academic & Scientific Papers

| Tool | License | Stars | Notes |
|------|---------|-------|-------|
| [Nougat](https://github.com/facebookresearch/nougat) | MIT | 9k+ | Meta's neural academic PDF → Markdown (math formulas). |
| [olmOCR](https://github.com/allenai/olmocr) | Apache 2.0 | 3k+ | Allen AI. LLM-based PDF-to-text for training datasets. |
| [GROBID](https://github.com/kermitt2/grobid) | Apache 2.0 | 4k+ | ML-driven scholarly PDF structure extraction. Java. |
| [paper-to-md (pdf2md)](https://github.com/JaimeCernuda/paper-to-md) | MIT | 100+ | Docling + LLM retouch. Citations, figures, RAG metadata. |

#### Table Extraction

| Tool | License | Stars | Notes |
|------|---------|-------|-------|
| [Camelot](https://github.com/camelot-dev/camelot) | MIT | 3k+ | Lattice + stream table detection. Specialist. |
| [Tabula](https://github.com/tabulapdf/tabula-java) | MIT | 2k+ | Java-based table extraction with GUI. |
| [Table Transformer (TATR)](https://github.com/microsoft/table-transformer) | MIT | 3k+ | Microsoft's DETR-based table detection + structure. |

---

### Presentations & Office

| Tool | License | Stars | Notes |
|------|---------|-------|-------|
| [python-pptx](https://github.com/scanny/python-pptx) | MIT | 4k+ | Read/write PowerPoint files. |
| [python-docx](https://github.com/python-openxml/python-docx) | MIT | 5k+ | Read/write Word documents. |
| [Docling](https://github.com/DS4SD/docling) | Apache 2.0 | 61k+ | Handles PPTX, DOCX, XLSX. Unified structured output. |
| [MarkItDown](https://github.com/microsoft/markitdown) | MIT | 50k+ | Converts PPTX, DOCX to Markdown. |

---

### Spreadsheets & Structured Data

| Tool | License | Stars | Notes |
|------|---------|-------|-------|
| [openpyxl](https://github.com/theorchard/openpyxl) | MIT | 6k+ | Read/write Excel files. Used by most RAG pipelines. |
| [pandas](https://github.com/pandas-dev/pandas) | BSD 3-Clause | 46k+ | Swiss army knife for structured data. |
| [TabLib](https://github.com/antgroup/tablib) | MIT | — | Table extraction from spreadsheets. |
| [MarkItDown](https://github.com/microsoft/markitdown) | MIT | 50k+ | Handles CSV/XLSX → Markdown. |

---

### E-books & EPUB

| Tool | License | Stars | Notes |
|------|---------|-------|-------|
| [calibre](https://github.com/kovidgoyal/calibre) | GPL 3.0 | 22k+ | eBook management. Command-line EPUB conversion. |
| [ebooklib](https://github.com/aerkalov/ebooklib) | AGPL 3.0 | 2k+ | Python EPUB library. |
| [pandoc](https://github.com/jgm/pandoc) | GPL 2.0 | 37k+ | Universal document converter. Handles EPUB, HTML, LaTeX, Markdown. |

---

### Email & Messages

| Tool | License | Stars | Notes |
|------|---------|-------|-------|
| [mail-parser](https://github.com/SpamScope/mail-parser) | Apache 2.0 | 600+ | Python email parsing. Attachments, headers, body. |
| [extract-msg](https://github.com/TeamMsgExtractor/msg-extractor) | GPL 3.0 | 400+ | Outlook .msg file parser. |

---

### Archives & Compression

| Tool | License | Stars | Notes |
|------|---------|-------|-------|
| [kreuzberg](https://github.com/kreuzberg-dev/kreuzberg) | MIT | — | Rust core. 91+ file formats. Handles ZIP, TAR, 7z. Async. Multiple OCR backends. |
| [extractous](https://github.com/yobix-ai/extractous) | Apache 2.0 | 1.7k+ | Rust. High-speed text/metadata extraction. Apache Tika backend. Python/Java/JS bindings. |
| [goblintools](https://github.com/geanatelie/goblintools) | MIT | — | Python. 30+ archive formats. Magic-byte sniffing. Built-in OCR (Tesseract/AWS Textract). |
| [zipstream-ai](https://github.com/PranavMotarwar/zipstream-ai) | MIT | 21 | Stream ZIP/TAR directly to LLMs without extraction. Auto-detect CSV/JSON. DataFrame integration. |
| [exarch](https://github.com/bug-ops/exarch) | MIT | — | Secure archive library. CVE protection. TAR/ZIP/7z. Rust core. Python/Node.js bindings. |
| [dedoc](https://github.com/ispras/dedoc) | Apache 2.0 | — | Document → unified format pipeline. Auto-extracts archives. REST API. |
| [libarchive](https://github.com/libarchive/libarchive) | BSD | — | Industry-standard C library. Reads 20+ archive formats (ZIP, TAR, 7z, RAR, CAB, ISO). |

---

## 2. Web & Code Ingestion

### Web & HTML

| Tool | License | Stars | Notes |
|------|---------|-------|-------|
| [Essence](https://github.com/essence-foundation/essence) | MIT | — | Fastest. Rust. HTTP-first with Chromium fallback. MCP server. Single binary. |
| [Crawl4AI](https://github.com/unclecode/crawl4ai) | Apache 2.0 | 35k+ | Async web crawler for LLMs. Markdown output. JS rendering. |
| [Firecrawl](https://github.com/firecrawl/firecrawl) | AGPL 3.0 | 30k+ | API-first. Crawl, scrape, search. Markdown output. Self-hostable. |
| [rdrr](https://github.com/fkonovalov/rdrr) | MIT | 78+ | TypeScript. 20+ site-specific extractors (Wikipedia, Reddit, GitHub, YouTube). |
| [MarkCrawl](https://github.com/AIMLPM/markcrawl) | MIT | — | Python. Crawl → Markdown + JSONL. Supabase/pgvector upload. MCP server. |
| [pulldown](https://github.com/anthony-maio/pulldown) | MIT | — | Python. 5 detail levels. HTTP-first. Chromium optional. CLI + MCP. |
| [site-to-md](https://github.com/dylanfeltus/site-to-md) | MIT | — | Generates /llms.txt + clean Markdown per page. |
| [LLMParser](https://github.com/rexdivakar/llmparser) | MIT | — | Python. Full site crawl. RSS. Typed content blocks. No LLM dependencies. |
| [readdown](https://github.com/zcag/readdown) | MIT | — | JS/TS. Replaces Readability + Turndown. Token estimation built-in. |
| [h2m-parser](https://github.com/gustavovalverde/h2m-parser) | MIT | — | TS. Mozilla Readability + streaming renderer. 4x faster than alternatives. |
| [scrapedown](https://github.com/lightfeed/scrapedown) | MIT | — | HTML → Markdown with CSS/XPath annotations for LLM scraping. |
| [url-to-markdown](https://github.com/nanodeck/url-to-markdown) | MIT | — | Self-hostable API. Handles JS SPAs, PDF, DOCX. |
| [WebToMD](https://github.com/MrRaccooon/WebToMD) | MIT | — | CLI. JS rendering. Design system extraction. |
| [Trafilatura](https://github.com/adbar/trafilatura) | Apache 2.0 | 3k+ | Python. Reliable web text extraction. Used as backend by many tools. |

---

### Code

| Tool | License | Stars | Notes |
|------|---------|-------|-------|
| [omnichunk](https://github.com/oguzhankir/omnichunk) | MIT | — | AST-based code chunking for 15+ languages. Context-rich. |
| [tree-sitter](https://github.com/tree-sitter/tree-sitter) | MIT | 20k+ | Incremental parser for 100+ languages. Used by many code tools. |
| [LangChain code splitters](https://python.langchain.com/docs/how_to/document_transformers/) | MIT | 105k+ | RecursiveCharacterTextSplitter language-aware. |
| [Julienne (CodeChunker)](https://github.com/CaliLuke/julienne) | MIT | — | Rust. AST-based chunking for Python and Rust. |

---

## 3. Visual Media & OCR

### Images & Vision

#### Image Captioning

| Tool | License | Stars | Notes |
|------|---------|-------|-------|
| [BLIP / BLIP-2](https://github.com/salesforce/BLIP) | BSD 3-Clause | 4k+ | Salesforce. Vision-language pre-training. Captioning + VQA. |
| [BLIP-2 (FLAN-T5-XL)](https://github.com/salesforce/LAVIS) | BSD 3-Clause | 10k+ | State-of-the-art image captioning. Used in many RAG pipelines. |
| [MetaCaptioner](https://github.com/OpenGVLab/MetaCaptioner) | Apache 2.0 | 1k+ | ICLR 2026. GPT-4.1-level caption quality. 89.5% cost reduction. |
| [CapRL / CapRL++](https://github.com/InternLM/CapRL) | Apache 2.0 | 200+ | ICLR 2026. RL-trained dense captioning. Image + video. |
| [ScaleCap](https://github.com/Cooperx521/ScaleCap) | MIT | — | ICLR 2026. Inference-time scalable captioning. 450k dataset. |
| [Florence-2](https://github.com/microsoft/Florence-2) | MIT | 3k+ | Microsoft. Unified vision-language model. Captioning + OCR + detection. |

#### Vision Language Models (VLMs)

| Tool | License | Params | Notes |
|------|---------|--------|-------|
| [Qwen3-VL](https://github.com/QwenLM/Qwen3-VL) | Apache 2.0 | 7B–72B | Alibaba. Top-tier multimodal reasoning. Agentic capabilities. |
| [Molmo](https://github.com/allenai/molmo) | Apache 2.0 | 1B–72B | Allen AI. On par with GPT-4V. Open weights. |
| [Pixtral](https://github.com/mistralai/mistral-common) | Apache 2.0 | 12B | Mistral's first multimodal model. Images + text. |
| [GLM-4.6V](https://github.com/THUDM/GLM-4) | Apache 2.0 | — | Zhipu AI. Native multimodal tool use. 128K context. |
| [InternVL2.5](https://github.com/OpenGVLab/InternVL) | MIT | 1B–76B | Strong document understanding. Charts, tables. |
| [LLaVA](https://github.com/haotian-liu/LLaVA) | Apache 2.0 | 7B–34B | Pioneering open VLM. Large ecosystem. |
| [Gemma 3 Vision](https://github.com/google/gemma) | Gemma | 4B–27B | Google. Lightweight. Image + short video. |
| [DeepSeek-VL](https://github.com/deepseek-ai/DeepSeek-VL) | MIT | 7B | MoE efficiency. Strong technical/scientific visuals. |

#### Multi-modal Embeddings

| Tool | License | Stars | Notes |
|------|---------|-------|-------|
| [CLIP](https://github.com/openai/CLIP) | MIT | 28k+ | OpenAI. Text + image in shared vector space. The workhorse. |
| [SigLIP / SigLIP-2](https://github.com/google-research/big_vision) | Apache 2.0 | — | Google. Strong open-source visual encoder. Better than CLIP on docs. |
| [ImageBind](https://github.com/facebookresearch/ImageBind) | CC BY-NC 4.0 | 9k+ | Meta. 6 modalities: text, image, audio, depth, thermal, IMU. |
| [ColPali](https://github.com/illuin-tech/colpali) | Apache 2.0 | 3k+ | Late-interaction model for document image retrieval. Bypasses OCR. |
| [ColQwen](https://github.com/illuin-tech/colpali) | Apache 2.0 | 3k+ | Qwen-based ColPali. Better accuracy on documents. |
| [Qwen3-VL-Embedding](https://github.com/QwenLM/Qwen3-VL) | Apache 2.0 | 75k+ | Vision encoder usable standalone for embeddings. |

---

### Diagrams & Charts

| Tool | License | Stars | Notes |
|------|---------|-------|-------|
| [diagram2graph](https://github.com/Zackriya-Solutions/diagram2graph) | Apache 2.0 | 41 | VLM extracts nodes/edges from process diagrams → structured KG JSON. Fine-tuned Qwen2.5-VL. |
| [DiagramAgent](https://huggingface.co/DiagramAgent/Diagram_to_Code_Agent) | — | — | Diagram → structured code. Qwen2-VL based. |
| [Schematex](https://github.com/victorzhrn/Schematex) | AGPL 3.0 | 30 | DSL for professional diagrams (medical, electrical, legal) → pure SVG. Standards-as-code. |
| [fcp-drawio](https://github.com/aetherwing-io/fcp-drawio) | MIT | 3 | MCP server for creating/editing draw.io diagrams via intent-level commands. |
| [PlantUML](https://github.com/plantuml/plantuml) | MIT | 11k+ | Text-based UML diagram generation. Widely used. |
| [Mermaid](https://github.com/mermaid-js/mermaid) | MIT | 75k+ | JS-based diagramming and charting. Native LLM rendering support. |

---

### Math & LaTeX OCR

| Tool | License | Stars | Params | Notes |
|------|---------|-------|--------|-------|
| [pix2tex (LaTeX-OCR)](https://github.com/lukas-blecher/latex-ocr) | MIT | 16k+ | — | ViT encoder + Transformer decoder. The gold standard. GUI + CLI + API. |
| [TexTeller](https://github.com/OleehyO/TexTeller) | Apache 2.0 | 729 | 300M | 80M image-formula pairs. Stronger generalization. Handwriting + scanned + printed. |
| [Texo](https://github.com/alephpi/Texo) | AGPL 3.0 | 835 | 20M | Ultra-lightweight SOTA. Runs in browser. Distilled from PPFormulaNet. |
| [Pix2Text (P2T)](https://github.com/breezedeus/Pix2Text) | Apache 2.0 | 5k+ | — | Full Mathpix alternative: layout + tables + math + text → Markdown. 80+ languages. |

---

### Handwriting Recognition

| Tool | License | Stars | Notes |
|------|---------|-------|-------|
| [Kraken](https://github.com/mittagessen/kraken) | Apache 2.0 | 975 | Turn-key OCR for historical and non-Latin scripts. Trainable layout analysis. ALTO/PageXML output. |
| [Churro](https://github.com/stanford-oval/Churro) | Apache 2.0 | 31 | Stanford. 3B VLM. Exceeds Gemini 2.5 Pro accuracy at 15.5x lower cost. 22 centuries of scripts. |
| [HTRflow](https://huggingface.co/blog/Gabriel/htrflow) | Apache 2.0 | — | Riksarkivet. YAML pipeline blueprints. TrOCR + YOLO. Exports PAGE/ALTO XML. |
| [Thulium](https://github.com/olaflaitinen/Thulium) | Apache 2.0 | 8 | 52+ languages. ONNX export. CNN/ViT + Transformer/LSTM. Production-ready. |
| [TrOCR](https://github.com/microsoft/unilm/tree/master/trocr) | MIT | 20k+ | Microsoft. Transformer-based OCR. Strong handwritten text baseline. Fine-tunable. |
| [PyLaia](https://github.com/jpuigcerver/PyLaia) | Apache 2.0 | 254 | VGG + BLSTM for HTR. CTC decoding. GPU/CPU agnostic. |
| [HTR-ConvText](https://github.com/DAIR-Group/HTR-ConvText) | — | — | Hybrid CNN-ViT. SOTA on IAM, READ2016. 65.9M params. Textual Context Module. |
| [Loghi HTR](https://github.com/rvankoert/loghi-htr) | — | — | HTR framework. VGSL model definitions. API mode. |

---

## 4. Audio & Video Processing

### Audio & Speech

#### Speech-to-Text Models

| Tool | License | Params | WER | Languages | Notes |
|------|---------|--------|-----|-----------|-------|
| [Whisper](https://github.com/openai/whisper) | MIT | 1.55B | 7.4% | 99+ | Gold standard. Encoder-decoder transformer. |
| [Faster-Whisper](https://github.com/SYSTRAN/faster-whisper) | MIT | 1.55B | 7.4% | 99+ | CTranslate2 reimplementation. 4x faster than Whisper. |
| [WhisperX](https://github.com/m-bain/whisperX) | BSD 2-Clause | 1.55B | — | 99+ | Word-level timestamps + speaker diarization. 70x realtime. |
| [Whisper Turbo](https://github.com/openai/whisper) | MIT | 809M | 7.75% | 99+ | 6x faster than Large V3. Minimal accuracy loss. |
| [Distil-Whisper](https://github.com/huggingface/distil-whisper) | MIT | 756M | ~8% | English | 6x faster than Large V3. |
| [Canary-Qwen 2.5B](https://github.com/NVIDIA/Canary-Qwen) | CC-BY-4.0 | 2.5B | 5.63% | 25 | Highest accuracy. NVIDIA. |
| [Granite Speech 8B](https://github.com/IBM/granite-speech) | Apache 2.0 | 9B | 5.85% | English + 7 | Enterprise-grade. IBM. |
| [Parakeet TDT](https://github.com/NVIDIA/NeMo) | CC-BY-4.0 | 1.1B | ~8% | English | Ultra low-latency streaming. 2728x RTFx. |
| [Moonshine](https://github.com/usefulsensors/moonshine) | Apache 2.0 | 27M–331M | — | English | Edge / on-device. |
| [Qwen3-ASR](https://github.com/QwenLM/Qwen3-ASR) | Apache 2.0 | 1.7B | — | 52 | Alibaba. Competitive with commercial APIs. |
| [CrisperWhisper](https://github.com/nyrahealth/CrisperWhisper) | MIT | 1.55B | 6.66% | 99+ | Verbatim transcription. 1st OpenASR leaderboard. |
| [Vosk](https://github.com/alphacep/vosk-api) | Apache 2.0 | — | — | 20+ | Lightweight, CPU-friendly, streaming. |
| [SpeechBrain](https://github.com/speechbrain/speechbrain) | Apache 2.0 | — | — | Multi | Research toolkit. Custom pipelines. |

#### Audio RAG & Processing

| Tool | License | Stars | Notes |
|------|---------|-------|-------|
| [audio-rag-whisper-faiss](https://github.com/shrutijohnson1306-blip/audio-rag-whisper-faiss) | MIT | — | Audio → Whisper → FAISS → timestamped RAG. |
| [RAG AgenticVoice](https://github.com/hk2166/RAG_AgenticVoice) | MIT | — | Real-time voice RAG. Whisper → FAISS → Gemini → TTS. |
| [OwnScribe](https://github.com/NimiqToolbox/ownscribe-web) | MIT | — | Browser-based (WebGPU). Whisper → LLM summary → semantic search. |
| [whisper-transcribe](https://github.com/steemandavid/whisper-transcribe) | MIT | — | Docker. GPU-accelerated. Diarization. LLM post-correction. |
| [edge-conversational-agent](https://github.com/hoangphucthanhchu/edge-conversational-agent) | MIT | — | Edge pipeline: ASR → RAG → LLM → TTS. Whisper + Piper. |

---

### Video

#### Frame Extraction

| Tool | License | Stars | Notes |
|------|---------|-------|-------|
| [ffmpeg](https://github.com/FFmpeg/FFmpeg) | LGPL/GPL | 50k+ | Universal media processor. Frame extraction, transcoding, streaming. |
| [PySceneDetect](https://github.com/Breakthrough/PySceneDetect) | BSD 3-Clause | 3k+ | Content-aware scene boundary detection. |
| [FramesExtractor](https://github.com/BolivarTech/FramesExtractor) | MIT | — | GPU-accelerated frame extraction via ffmpeg. |
| [distant-frames](https://github.com/yubraaj11/distant-frames) | GPL 3.0 | — | Smart dedup: only saves frames that are visually different. |
| [vidlizer](https://github.com/arizawan/vidlizer) | MIT | — | Video → structured JSON. Local Ollama or cloud. Perceptual dedup. |

#### Video RAG & Understanding

| Tool | License | Stars | Notes |
|------|---------|-------|-------|
| [VideoRAG](https://github.com/HKUDS/VideoRAG) | MIT | 2k+ | Graph-driven knowledge indexing. Long video QA. Single GPU. |
| [FRAG](https://github.com/NVlabs/FRAG) | MIT | 400+ | NVIDIA. Frame Selection Augmented Generation. Zero-shot. |
| [FOCUS](https://github.com/Slezge/FOCUS) | MIT | 100+ | ICLR 2026. Keyframe selection via multi-armed bandits. |
| [Tempo](https://github.com/FeiElysia/Tempo) | MIT | — | Query-aware frame compression. Outperforms GPT-4o on long video. |
| [VideoITG](https://github.com/NVlabs/VideoITG) | MIT | — | NVIDIA. Instructed Temporal Grounding. Adaptive frame sampling. |
| [PEEK](https://github.com/momentslab/peek) | MIT | — | Query-free frame selector for low-budget video captioning. |
| [media-ingest](https://github.com/dewdad/media-ingest) | MIT | — | Download + frames + transcript for Claude. yt-dlp + Whisper. |
| [VZT Video-Intel](https://github.com/vonzelle-vzt/vzt-video-intel) | MIT | — | Temporal scene graph. CLI + MCP server. Analyze once, query forever. |
| [RAG-X](https://github.com/admineral/RAG-X) | MIT | — | Video Graph RAG. SAM2 + CLIP + BLIP + Neo4j. |
| [CFM-RAG](https://github.com/Ayushverma135/CFM-RAG) | MIT | — | Cross-frame multimodal RAG for video. BLIP-2, YOLO, SAM. |
| [Video-RAG](https://github.com/video-rag/Video-RAG) | MIT | — | Training-free. Uses ASR + OCR + object detection as auxiliary texts. |

---

## 5. Specialized Data & Modalities

### 3D Models & Spatial Data

| Tool | License | Stars | Notes |
|------|---------|-------|-------|
| [Open3D](https://github.com/isl-org/Open3D) | MIT | 10k+ | Comprehensive library for 3D data processing. Point cloud/mesh feature extraction for LLMs. |
| [trimesh](https://github.com/mikedh/trimesh) | MIT | 3k+ | Python library for loading and using triangular meshes. Geometric metadata extraction. |

---

### Geospatial & GIS Data

| Tool | License | Stars | Notes |
|------|---------|-------|-------|
| [GeoPandas](https://github.com/geopandas/geopandas) | BSD 3-Clause | 4k+ | Parses Shapefiles and GeoJSON into DataFrames. Easily integrates with LLM data agents. |
| [Rasterio](https://github.com/rasterio/rasterio) | BSD 3-Clause | 3k+ | Essential for reading geospatial raster data (satellite imagery) for vision models. |
| [OSMnx](https://github.com/gboeing/osmnx) | MIT | 5k+ | Downloads and analyzes street networks from OpenStreetMap. Geospatial RAG context. |

---

### Medical Imaging (DICOM)

| Tool | License | Stars | Notes |
|------|---------|-------|-------|
| [pydicom](https://github.com/pydicom/pydicom) | MIT | 2k+ | The standard for reading, modifying, and extracting patient metadata/text from DICOM medical scans. |
| [MONAI](https://github.com/Project-MONAI/MONAI) | Apache 2.0 | 8k+ | AI toolkit for healthcare imaging. Embeddings from MRI/CT scans. |

---

### Database Connectors & SQL RAG

| Tool | License | Stars | Notes |
|------|---------|-------|-------|
| [Vanna](https://github.com/vanna-ai/vanna) | MIT | 23.6k+ | Text-to-SQL RAG framework. Train on your schema → natural language queries. Any LLM + any DB. |
| [Databao Agent](https://github.com/JetBrains/databao-agent) | — | 101 | JetBrains. Natural language → interactive charts/tables. Local Ollama support. Pythonic API. |
| [queryclaw](https://github.com/queryclaw/queryclaw) | Apache 2.0 | 7 | AI-native DB agent. ReACT loop. Schema exploration, DML, DDL. Safety layer + HITL. |
| [LangChain SQL Agent](https://python.langchain.com/docs/tutorials/sql_qa/) | MIT | 105k+ | SQL database toolkit. Query, check, execute, describe. LangGraph integration. |
| [LlamaIndex SQL](https://docs.llamaindex.ai/en/stable/examples/index_structs/struct_indices/SQLIndexDemo/) | MIT | 40k+ | SQL table indexing + structured query engine. Text-to-SQL with table schema. |
| [DBHub MCP](https://github.com/bytebase/dbhub) | Apache 2.0 | 2k+ | Universal DB MCP server. Works with Claude, Cursor, VS Code. PostgreSQL, MySQL, SQLite. |

---

## 6. RAG Infrastructure & Frameworks

### Chunking & Splitting

| Tool | License | Stars | Notes |
|------|---------|-------|-------|
| [Chonky](https://github.com/mirth/chonky) | MIT | 400+ | Neural semantic chunking with fine-tuned transformers. |
| [Adaptive Chunking](https://github.com/ekimetrics/adaptive-chunking) | MIT | 230+ | Auto-selects best method per document. LREC 2026. |
| [chunklet-py](https://github.com/speedyk-005/chunklet-py) | MIT | 77+ | Multi-format (text, code, docs). Composable constraints. |
| [omnichunk](https://github.com/oguzhankir/omnichunk) | MIT | — | Structure-aware. Code, Markdown, JSON, HTML. MCP server. |
| [chunkmate](https://github.com/gvre/chunkmate) | MIT | — | Token-aware. Auto-format detection. AI metadata generation. |
| [chunkweaver](https://github.com/metawake/chunkweaver) | MIT | — | Regex boundaries, hierarchical levels. LangChain/LlamaIndex drop-in. |
| [chunktuner](https://github.com/shantanu-deshmukh/chunktuner) | MIT | — | Auto-tunes chunking for your corpus. CLI + MCP. |
| [poma-primecut-nano](https://github.com/poma-ai/poma-primecut-nano) | MIT | — | Hierarchical heading-based. Self-contained retrieval units. |
| [COSMIC](https://github.com/manceps/cosmic) | MIT | — | Concept-aware semantic meta-chunking. Discourse coherence. |
| [chunkedrs](https://github.com/goliajp/rust-chunker) | MIT | — | Rust. Token-accurate. Recursive, markdown, semantic. |
| [Julienne](https://github.com/CaliLuke/julienne) | MIT | — | Rust. Range-preserving chunks. LangChain-style + semantic. |

---

### Embedding Models

| Tool | License | Dims | Notes |
|------|---------|------|-------|
| [BGE (BAAI)](https://github.com/FlagOpen/FlagEmbedding) | MIT | 384–1024 | Top-performing open embeddings. BGE-M3 multilingual. |
| [E5 / E5-Mistral](https://github.com/microsoft/unilm) | MIT | 1024–4096 | Microsoft. Strong retrieval embeddings. |
| [GTE (Alibaba)](https://github.com/Alibaba-NLP/gte) | Apache 2.0 | 384–768 | Multilingual. Qwen-based. |
| [all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) | Apache 2.0 | 384 | Small, fast. The default for most RAG prototypes. |
| [Jina Embeddings v3](https://github.com/jina-ai/jina-embeddings) | Apache 2.0 | 512–1024 | LoRA adapters. Task-specific. |
| [Nomic Embed v1.5](https://github.com/nomic-ai/nomic) | Apache 2.0 | 768 | 1M context length. |
| [Cohere Embed v3](https://github.com/cohere-ai/cohere-python) | Proprietary | 1024 | Cloud API. Strong multilingual retrieval. |

---

### Vector Databases

| Tool | License | Stars | Scale | Notes |
|------|---------|-------|-------|-------|
| [Qdrant](https://github.com/qdrant/qdrant) | Apache 2.0 | 24k+ | Billions | Rust. Best filtering perf. Hybrid search. |
| [Milvus](https://github.com/milvus-io/milvus) | Apache 2.0 | 33k+ | 100B+ | K8s-native. GPU indexing. Enterprise scale. |
| [Weaviate](https://github.com/weaviate/weaviate) | BSD 3-Clause | 13k+ | Billions | Built-in vectorization + hybrid search. MCP server. |
| [Chroma](https://github.com/chroma-core/chroma) | Apache 2.0 | 18k+ | Millions | Python-first, embedded. Fastest prototyping. |
| [pgvector](https://github.com/pgvector/pgvector) | PostgreSQL | 13k+ | Millions | PostgreSQL extension. For Postgres shops. |
| [LanceDB](https://github.com/lancedb/lancedb) | Apache 2.0 | 5k+ | Millions | Embedded, S3-native. Multimodal. |
| [FAISS](https://github.com/facebookresearch/faiss) | MIT | 33k+ | Custom | Library. GPU-accelerated. Research-grade. |
| [Vald](https://github.com/vdaas/vald) | Apache 2.0 | 1.6k+ | Billions | Cloud-native. Automated vector indexing. |

---

### Multimodal RAG

| Tool | License | Stars | Notes |
|------|---------|-------|-------|
| [PixelRAG](https://github.com/Berkeley-PixelRAG/PixelRAG) | MIT | — | UC Berkeley. Renders pages as screenshots. VLMs read tiles. Beats text parsers. |
| [ColPali](https://github.com/illuin-tech/colpali) | Apache 2.0 | 3k+ | Document retrieval via vision. No OCR needed. |
| [Byaldi](https://github.com/illuin-tech/byaldi) | Apache 2.0 | — | User-friendly ColPali. RAG over document images. |
| [LlamaIndex multimodal](https://github.com/run-llama/llama_index) | MIT | 40k+ | MultiModalVectorStoreIndex. Text + image dual-index. |
| [NexusRAG](https://github.com/LeDat98/NexusRAG) | MIT | — | Hybrid RAG + KG. Image/table captioning. Vision LLM. |

---

### RAG Frameworks

| Tool | License | Stars | Notes |
|------|---------|-------|-------|
| [LangChain](https://github.com/langchain-ai/langchain) | MIT | 105k+ | General orchestration. 500+ integrations. Largest ecosystem. |
| [LlamaIndex](https://github.com/run-llama/llama_index) | MIT | 40k+ | Data framework. Best RAG-specific indexing/retrieval. |
| [Dify](https://github.com/langgenius/dify) | Apache 2.0 | 90k+ | Visual AI platform. Low-code RAG + agents. |
| [RAGFlow](https://github.com/infiniflow/ragflow) | Apache 2.0 | 48k+ | Deep document parsing. Intelligent chunking. Knowledge graphs. |
| [Haystack](https://github.com/deepset-ai/haystack) | Apache 2.0 | 20k+ | Production-safe modular pipelines. Built-in evaluation. |
| [DSPy](https://github.com/stanfordnlp/dspy) | MIT | 22k+ | Programmatic prompt/pipeline optimization. |
| [LightRAG](https://github.com/HKUDS/LightRAG) | MIT | 14k+ | Lightweight graph-based RAG. Minimal hardware. |
| [txtai](https://github.com/neuml/txtai) | Apache 2.0 | 10k+ | All-in-one. Semantic search + RAG + agents. |
| [LLMWare](https://github.com/llmware-ai/llmware) | Apache 2.0 | 12k+ | Enterprise RAG. CPU-optimized. |
| [R2R](https://github.com/SciPhi-AI/R2R) | MIT | 5k+ | Production RAG engine. REST API. |
| [mem0](https://github.com/mem0ai/mem0) | Apache 2.0 | 28k+ | Memory layer for AI agents. Personalized RAG. |
| [VelociRAG](https://github.com/HaseebKhalid1507/VelociRAG) | MIT | — | ONNX-powered 4-layer fusion. No PyTorch. MCP server. |
| [ragway](https://github.com/Swapanth/ragway) | MIT | — | Modular. Swap components via YAML. No code changes. |

---

### Evaluation & Observability

| Tool | License | Stars | Notes |
|------|---------|-------|-------|
| [RAGAS](https://github.com/explodinggradients/ragas) | Apache 2.0 | 9k+ | Standard RAG quality metrics. Faithfulness, relevancy. |
| [LangSmith](https://github.com/langchain-ai/langsmith-sdk) | MIT | — | Tracing, evaluation, debugging. Managed. |
| [DeepEval](https://github.com/confident-ai/deep-eval) | Apache 2.0 | 6k+ | Unit testing for LLMs. 15+ metrics. CI/CD. |
| [Phoenix (Arize)](https://github.com/Arize-AI/phoenix) | Elastic License | 10k+ | LLM observability. Tracing, evaluation. |
| [LangFuse](https://github.com/langfuse/langfuse) | MIT | 8k+ | Open-source LLM engineering. Tracing, prompts, metrics. |
| [MLflow](https://github.com/mlflow/mlflow) | Apache 2.0 | 21k+ | LLM evaluation, tracing, registry. |

---

### Agent Frameworks

| Tool | License | Stars | Notes |
|------|---------|-------|-------|
| [LangGraph](https://github.com/langchain-ai/langgraph) | MIT | 10k+ | Stateful multi-actor agents. Cycles, HITL. |
| [CrewAI](https://github.com/crewAIInc/crewAI) | MIT | 30k+ | Multi-agent orchestration. Role-based. |
| [AutoGen](https://github.com/microsoft/autogen) | MIT | 40k+ | Microsoft. Multi-agent conversations. |
| [smolagents](https://github.com/huggingface/smolagents) | Apache 2.0 | 20k+ | HuggingFace. Minimal. Code agents. |
| [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | MIT | 20k+ | Official. Handoffs, guardrails. |
| [Cognee](https://github.com/topoteretes/cognee) | Apache 2.0 | 2k+ | GraphRAG + agentic memory. |

---

## How to Choose

| Use Case | Recommended Tools |
|----------|-------------------|
| **Text-heavy digital PDFs** | PyMuPDF → PyMuPDF4LLM |
| **Complex layouts, tables, multi-column** | Docling or OpenDataLoader |
| **Scanned / image PDFs** | Marker or Surya OCR + Docling |
| **Self-healing / high accuracy** | pdfmux |
| **Academic papers (formulas, citations)** | Nougat, GROBID, paper-to-md |
| **PowerPoint/Word docs → text** | python-pptx/python-docx or MarkItDown |
| **Spreadsheets / CSV → RAG** | openpyxl + pandas |
| **EPUB/e-books** | pandoc, calibre, ebooklib |
| **Email parsing (.eml/.msg)** | mail-parser or extract-msg |
| **Archives (ZIP/TAR/7z) → RAG** | kreuzberg, extractous, or goblintools |
| **Web pages → Markdown** | Essence (fastest), Crawl4AI, Firecrawl, rdrr |
| **Code chunking** | omnichunk or tree-sitter |
| **Image captioning** | BLIP-2, MetaCaptioner, CapRL |
| **Vision understanding** | Qwen3-VL, Molmo, Pixtral |
| **Multi-modal retrieval (text + images)** | CLIP, SigLIP-2, ColPali, Byaldi |
| **Diagrams → structured data** | diagram2graph or Schematex |
| **UML / architecture diagrams** | PlantUML, Mermaid, or fcp-drawio |
| **Math formula image → LaTeX** | pix2tex (LaTeX-OCR) or Pix2Text |
| **Handwritten text recognition** | Kraken (historical), Churro (VLM), or TrOCR |
| **Audio transcription** | Whisper (99+ languages) or Faster-Whisper |
| **Real-time/streaming audio** | Parakeet TDT or Whisper Turbo |
| **Speaker diarization** | WhisperX |
| **Frame extraction from video** | ffmpeg + PySceneDetect or distant-frames |
| **Video RAG / long video QA** | VideoRAG, FRAG, FOCUS, media-ingest |
| **3D model metadata** | Open3D or trimesh |
| **Geospatial data** | GeoPandas + OSMnx |
| **Medical imaging (DICOM)** | pydicom + MONAI |
| **Natural language → SQL** | Vanna or Databao Agent |
| **Pixel-level RAG (no text parsing)** | PixelRAG |
| **Chunking for RAG** | chunkweaver (structure), Chonky (neural), LangChain splitters |
| **Embeddings** | BGE, E5, GTE (open) or all-MiniLM-L6-v2 (fast) |
| **Fast vector search prototype** | Chroma or FAISS |
| **Production vector search (<100M)** | Qdrant or Weaviate |
| **Production vector search (>100M)** | Milvus or Qdrant |
| **Already on PostgreSQL** | pgvector + pgvectorscale |
| **RAG orchestration** | LlamaIndex (retrieval-first) or LangChain (general) |
| **Visual / low-code RAG** | Dify or RAGFlow |
| **Multi-agent workflows** | LangGraph or CrewAI |
| **Graph-enhanced RAG** | Microsoft GraphRAG or LightRAG |
| **LLM evaluation** | RAGAS + LangFuse or DeepEval |
| **Full ingestion pipeline** | Docling → chunkweaver → BGE → Qdrant → LlamaIndex |

---

## Related Awesome Lists

- [awesome-pdf](https://github.com/py-pdf/awesome-pdf) — General PDF libraries
- [awesome-document-understanding](https://github.com/tstanislawek/awesome-document-understanding) — Document Understanding research
- [awesome-ocr](https://github.com/kba/awesome-ocr) — Classical OCR
- [awesome-document-ocr](https://github.com/k-arvanitis/awesome-document-ocr) — Modern VLM-based OCR
- [Awesome-OCR-in-the-Foundation-Model-Era](https://github.com/zhihengli-casia/Awesome-OCR-in-the-Foundation-Model-Era) — OCR in foundation model era
- [awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) — LLM application tools

---

*This list is maintained by the open-source community. Contributions welcome — open a PR to add or update entries.*
