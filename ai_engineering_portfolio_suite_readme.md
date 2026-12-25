# Enterprise AI Engineering Portfolio Suite

A dual-console, zero-build interactive portfolio suite engineered to demonstrate end-to-end, production-grade competencies required for **AI Engineer**, **GenAI / LLM Engineer**, **Computer Vision Engineer**, **Edge AI Engineer**, and **MLOps Engineer** roles across LinkedIn, Indeed, and Glassdoor.

Both platforms are self-contained, single-file web applications powered by **Tailwind CSS**, **HTML5 Canvas / SVG**, **Lucide Icons**, and the **Google Gemini API** (`gemini-3-flash-preview`).

---

## Repository Contents

| Project | File | Target Roles | Core Focus |
| :--- | :--- | :--- | :--- |
| **ApexAI Studio** | `apexai_studio.html` | AI Engineer, GenAI Engineer, LLMOps Engineer | Agentic RAG, Multi-Agent Orchestration, Evals, AI Safety & FinOps |
| **VisionOps Studio** | `visionops_studio.html` | Computer Vision, Multimodal AI, Edge AI & MLOps Engineer | 60 FPS CV + VLM, TensorRT Quantization, Active Learning & Drift CI/CD |

---

## 1. ApexAI Studio (`apexai_studio.html`)

An enterprise **Agentic RAG, Guardrails & LLMOps Console** designed to prove production readiness in modern LLM systems.

### Key Modules
* **Agentic RAG Playground:**
  * Enterprise knowledge base presets (*Cloud FinOps*, *Production Incident Runbook*, *HIPAA & AI Compliance*) plus custom document indexing.
  * Live hyperparameter controls for **Chunk Size**, **Top-K**, **Hybrid Search Weight (BM25 + Dense Vector)**, **Cross-Encoder Reranking**, and **Redis Semantic Caching**.
  * Grounded Gemini synthesis with clickable inline `[Chunk X]` citations and an **LLM-as-a-Judge** scorecard (Faithfulness, Answer Relevance, Context Precision).
* **Multi-Agent & Tool Calling:**
  * Animated `User Intent -> Orchestrator -> Parallel Tools (SQL, Vector, Cost, Webhook) -> Critic Verifier -> Final Output` graph.
  * Live **JSON Trace Inspector** showing structured tool arguments and verified executive summaries.
* **LLMOps, Evals & Cost Router:**
  * **Prompt A/B Evaluation Suite** benchmarking accuracy, JSON schema compliance, and hallucination resistance.
  * **OpenTelemetry Trace Waterfall** synced to live RAG latency breakdowns.
  * **FinOps Cost & Routing Simulator** calculating monthly savings from semantic caching and smart model routing.
* **AI Safety & Guardrails Firewall:**
  * Live Red-Team tester for Prompt Injection, System Prompt Extraction, and PII/API Key leakage with deterministic auto-redaction and exportable JSON compliance audit logs.
* **Production Stack & Async Code Lab:**
  * Interactive 6-node architecture diagram with copyable FastAPI SSE, `asyncio.Semaphore`, Redis Semantic Cache, hybrid `pgvector` RRF SQL, `pytest` CI eval gate, and Kubernetes HPA configurations.
* **Recruiter JD Matcher:**
  * Paste any AI Engineer job description to automatically map required skills to live, working proof inside the console.

---

## 2. VisionOps Studio (`visionops_studio.html`)

An enterprise **Computer Vision, Multimodal AI, Edge Optimization & MLOps Console** built for real-time perception and ML lifecycle engineering.

### Key Modules
* **Real-Time Vision & Multimodal Studio:**
  * **60 FPS HTML5 Canvas** with 3 live simulated industrial scenes (*Smart Factory & PPE*, *Traffic & Railway Safety*, *Retail & Showroom*), plus **Live Webcam** and **Image Upload** modes.
  * Interactive **Confidence** & **NMS IoU** sliders, class filter pills, **Bounding Boxes**, **Segmentation Polygons**, **BoT-SORT Tracking Trails**, and an **ROI Intrusion Zone** alerting engine.
  * **Multimodal VLM Scene Inspector:** Captures the live canvas frame as a Base64 JPEG and runs Safety Audits, Structured JSON Extraction, or Root Cause Analysis via the Gemini Vision API.
* **Edge Optimization & Quantization Lab:**
  * Hardware profiler benchmarking `YOLOv8n/m`, `RT-DETR-L`, `ConvNeXt-Tiny`, and `MobileSAM` across `NVIDIA A100`, `RTX 4060`, `Jetson Orin Nano`, and `ARM64`.
  * Real-time latency, FPS, VRAM, mAP@50:95, and FPS/W calculations across `FP32`, `FP16`, `INT8 PTQ`, and `INT8 QAT`, paired with a dynamically generated `trtexec` / ONNX CLI export command.
* **Active Learning & Dataset Evaluation Lab:**
  * Hard-example triage queue for high-entropy edge cases (*Motion Blur*, *Low-Light Glare*, *Partial Occlusion*, *Rare Class*) with Gold Dataset promotion.
  * Toggleable **SVG Precision-Recall Curve**, interactive **Confusion Matrix** heatmap, and **Gemini Failure-Mode Diagnosis**.
* **MLOps Drift, Registry & Canary Pipeline:**
  * **MLflow / DVC Model Registry** with one-click *Promote to Prod*.
  * **Canary Traffic Split** controller with latency/error sparklines.
  * **Domain & Data Drift Monitor** with one-click drift injection (*Night/Rain Shift*, *Lens Blur*, *New Class Surge*) and an animated 5-stage **Automated Retrain CI/CD** pipeline.
* **Production Architecture & Code Lab:**
  * Clickable architecture blueprint with copyable Python RTSP inference worker, TensorRT INT8 export script, Triton `config.pbtxt`, FastAPI WebSocket gateway, PSI drift monitor, and GitHub Actions eval gate.
* **Recruiter JD Matcher (CV / Edge / MLOps Edition):**
  * Includes sample JDs for CV/Edge, MLOps, and Multimodal AI roles with direct deep-links to live proof modules.

---

## Quick Start

Both applications require **zero build steps**, no `npm install`, and no backend server to run locally.

1. **Clone or Download** `apexai_studio.html` and `visionops_studio.html`.
2. **Optional — Enable Live Gemini API Calls:**
   * Open either `.html` file in a code editor.
   * Locate `const apiKey = "";` in the `<script>` section.
   * Insert your Google AI Studio Gemini API key. *(Note: Both consoles include graceful deterministic fallbacks so every feature works offline or without a key.)*
3. **Launch:**
   * Double-click either `.html` file to open it in any modern browser (Chrome, Edge, Safari, Firefox), or serve via `python -m http.server 8000`.
   * *Tip: For Live Webcam access in VisionOps Studio, serve over `http://localhost` or `https://`.*

---

## Tech Stack

* **Frontend & Visualization:** HTML5, Tailwind CSS (CDN), Vanilla JavaScript (ES6+), HTML5 2D Canvas, Inline SVG Charts, Lucide Icons.
* **AI / Multimodal Engine:** Google Gemini API (`gemini-3-flash-preview`) with exponential backoff retry logic and JSON structured output mode.
* **Production Reference Architectures Included:** FastAPI (SSE & WebSockets), `asyncio` / `httpx`, `pgvector` Hybrid RRF SQL, Redis Semantic Caching, NVIDIA TensorRT, Triton Inference Server, OpenTelemetry, MLflow/DVC, Pytest CI/CD, and Kubernetes HPA.

---

## Customization for Your Portfolio

To personalize these consoles before sharing with recruiters or deploying to GitHub Pages / Vercel / Netlify:
* Update the brand name and footer metadata in the `<aside>` sidebar.
* Add links to your **GitHub**, **LinkedIn**, and **Resume PDF** in the top header bar.
* Customize the default knowledge base documents in `apexai_studio.html` or the model registry versions in `visionops_studio.html` to reflect your own past projects.