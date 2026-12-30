# Fahim Khaskheli

AI Engineer with 6+ years building and shipping production AI products: tool-calling LLM agents, RAG, real-time voice and LLM-as-a-Judge
evaluation, backed by deep-learning experience in vision and medical imaging. Currently delivering a clinical AI platform on
OpenAI and Azure. Led AI delivery from prototype to production and mentored junior engineers.

Open to ML/LLM engineering roles in the EU (eligible for EU Blue Card / Dutch HSM visa, open to relocation).

## Featured Projects

### LLM Apps and Agents

| Project | What it does |
|---|---|
| [ai-rfp-generator](https://github.com/faheemkhaskheli9/ai-rfp-generator) | Multi-stage LLM pipeline that turns RFP requirements into a structured, fact-checked response draft: outline, fact extraction, section generation, validation and Word export. |
| [ai-email-agent](https://github.com/faheemkhaskheli9/ai-email-agent) | Email agent that classifies incoming mail, retrieves conversation history, drafts a reply and routes it for human approval before sending. |
| [pakistani-lawyer-ai](https://github.com/faheemkhaskheli9/pakistani-lawyer-ai) | Citation-grounded legal Q&A demo over a small sample of Pakistani statutes: ingestion, retrieval, citation checks and a FastAPI layer, with a swappable LLM backend. |
| [ProofSentry](https://github.com/faheemkhaskheli9/ProofSentry) | Fraud-prevention app that checks suspicious messages, links and screenshots and explains the evidence, in English, Urdu and Roman Urdu. Next.js, FastAPI and PostgreSQL MVP. |
| [Customer-Support-LLM](https://github.com/faheemkhaskheli9/Customer-Support-LLM) | Nine-module course and Django app for building a trustworthy customer-support assistant, from LLM basics and RAG through evaluation and deployment. |
| [Local-AI-Ops](https://github.com/faheemkhaskheli9/Local-AI-Ops) | Python toolbox that moves repeatable work off paid LLMs: cached, deterministic LLM calls, text compaction to a token budget, and document-to-text conversion. |

### AI Evaluation and Benchmarks

| Project | What it does |
|---|---|
| [Sindhi-AgentBench](https://github.com/faheemkhaskheli9/Sindhi-AgentBench) | Research harness that tests whether tool-using LLM agents complete simulated tasks in Sindhi, Roman Sindhi, Urdu and English, using stateful mock tools. |
| [EdgeAI-CostBench](https://github.com/faheemkhaskheli9/EdgeAI-CostBench) | CLI that benchmarks ONNX model latency, throughput and memory on CPU and GPU devices, with estimated energy and ownership costs. |

### Medical AI

| Project | What it does |
|---|---|
| [Medical-AI-Reliability](https://github.com/faheemkhaskheli9/Medical-AI-Reliability) | Measures calibration, distribution shift and selective prediction for medical AI models. Synthetic-data pilots so far. |
| [Explainable-Medical-AI](https://github.com/faheemkhaskheli9/Explainable-Medical-AI) | Tests how faithful explanations such as Grad-CAM, Integrated Gradients and Shapley values are to the model. Synthetic-data pilots so far. |
| [Quantitative-Medical-Imaging](https://github.com/faheemkhaskheli9/Quantitative-Medical-Imaging) | Geometry-aware 2D and 3D segmentation with volume and surface-distance measurements in physical units, tested on digital phantoms. |
| [Brain-Tumor-Segmentation](https://github.com/faheemkhaskheli9/Brain-Tumor-Segmentation) | U-Net with a ResNet backbone that segments breast tumors and labels them benign or malignant. |
| [3d_augmentation](https://github.com/faheemkhaskheli9/3d_augmentation) | Augmentation helpers for 3D volumes such as CT and MRI scans and their landmarks. |

### Software and Simulation

| Project | What it does |
|---|---|
| [Hospital-OS](https://github.com/faheemkhaskheli9/Hospital-OS) | Multi-hospital management system in Django and PostgreSQL: patients, OPD, IPD, lab, pharmacy and billing, with each hospital's data isolated and access audited. |
| [Python-manager](https://github.com/faheemkhaskheli9/Python-manager) | Cross-platform desktop app for managing Python versions, virtual environments and packages. |
| [Evolutions](https://github.com/faheemkhaskheli9/Evolutions) | Biological evolution simulator: a Rust engine with a scientific validation suite, compiled to WebAssembly and shown in a React and three.js 3D world. |

## Writing and Knowledge Bases

- [Articles](https://github.com/faheemkhaskheli9/Articles): AI engineering articles, most with runnable example projects.
- [KnowledgeBase](https://github.com/faheemkhaskheli9/KnowledgeBase): directory of my public knowledge bases on AI, computer science, medicine, engineering and more.
- [AI-Research](https://github.com/faheemkhaskheli9/AI-Research): source-linked research notes on reliable agents, reasoning and multilingual voice AI.

More projects are in my [public repositories](https://github.com/faheemkhaskheli9?tab=repositories&type=public).

## Skills

| Area | Tools |
|---|---|
| Languages | Python, SQL, C++, JavaScript |
| Machine Learning & Deep Learning | PyTorch, TensorFlow, Keras, Scikit-Learn, OpenCV, YOLO (Ultralytics), TensorFlow Serving, TorchServe, NVIDIA Triton Inference Server |
| Large Language Models | OpenAI API, Realtime API and Agents SDK, Tool calling, MCP, LLM-as-a-Judge evals, LangChain, LlamaIndex, Hugging Face Transformers, LiveKit, RAG with FAISS, pgvector and Pinecone, LoRA, QLoRA, PEFT, DeepSpeed, Ollama |
| DevOps & MLOps | Docker, Git, DVC (Data Version Control), MLflow, Airflow, Optuna |
| Data Science | Pandas, NumPy, Dask |
| Backend | Kafka, asyncio |
| API & Web Development | FastAPI, Django and DRF (Django REST Framework), Flask, Streamlit, HTML, CSS |
| Databases | MySQL, SQLite, PostgreSQL, MongoDB |
| Web Scraping | BeautifulSoup, Selenium |
| Cloud | AWS, Azure, GCP |

## Certification
[View credential](https://www.credential.net/384193e5-12b2-4142-9329-fa6d878e6537#gs.sf64l1)

## My Deep Learning Projects
### Real-time Medical Voice Assistant
Built and led a real-time voice-to-voice medical chatbot on the OpenAI Realtime API that collects structured patient data through natural conversation, using tool calling and LLM-as-a-Judge evaluation.

### Video Analytics using Detection Models - Ultralytics + Supervision
Implemented a video analytics solution using object detection, segmentation, and tracking to monitor customers entering a store, count customers near specific locations, generate heatmaps of visited locations, and track cashier presence at the counter and how long it was left empty.

### RAG Question Answering and Private GPT
Built Retrieval-Augmented Generation (RAG) systems with LangChain on open-source LLMs that answer user queries about an organization's own data. One version used Mistral Small 24B, served with Ollama, with Weaviate as the vector database to retrieve relevant client data and generate context-aware answers.

### Voice Virtual Assistant
I developed VoiceRAG, a voice-based chatbot using speech recognition, text-to-speech, and RAG with the Mistral LLM. Users can have natural, real-time conversations and ask questions about company data, making it suitable for virtual assistants, business intelligence, and customer support.

### Text To SQL
Built a Text-to-SQL system with Hugging Face and OpenAI models that lets users query a database in plain English and displays the results as knowledge graphs.

### 3D Breast Tumor Segmentation
Implemented and custom-trained a 3D U-Net model for breast cancer tumor segmentation from MRI data.

### 3D Medical Images CT-Scan Segmentation
Implemented and trained a deep learning model for the segmentation of medical 3D images (CT scans) using the U-Net architecture with an EfficientNet backbone.

### 3D Medical Images CT-Scan Keypoint Detection
Implemented and trained a custom deep learning model for keypoint detection in medical 3D images (CT scans).

### Intelligent Document Parsing
Implemented and trained a deep learning model for text and field detection in various documents using the YOLO architecture, and developed a complete pipeline for document parsing and Optical Character Recognition (OCR).

### Human Action Recognition from Video
Developed an application that analyzes classroom videos and identifies teacher actions such as sitting, talking, walking, writing on the board, presenting, and pointing to the board.

### Other Computer Vision and ML Projects
Face recognition, pneumonia detection from X-rays, vehicle and license plate detection, custom-trained OCR, skin disease recognition, and credit card fraud detection.

### Quora Insincere Question Classification
Classified questions as genuine or not using a dataset provided by Quora by training a deep learning model to determine if questions are sincere or insincere. Code: [quora-insincere-classification](https://github.com/faheemkhaskheli9/quora-insincere-classification).

### Stock Price Change Prediction
Built models that predict price changes, including the direction of price movement, to reduce losses during trading.

### Auto ML Django App
Developed a Django app that allows users to upload custom datasets and train various machine learning models, featuring dataset visualization, exploratory data analysis, dataset cleaning, model parameter customization, and model result visualization.

### Body Size Measurement and API
Created an API that takes input images along with a person's height in inches to return body measurements. Utilized a pre-trained pose estimation model to locate the joints of the human body in the images and calculated the pixel distances between different joints.

## Tech Stack
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white"> <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white"> <img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white"> <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black"> <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"> <img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white"> <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white">

## Find Me Online

[<img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white">](https://www.linkedin.com/in/faheemkhaskheli/)
[<img src="https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white">](https://www.youtube.com/channel/UCfxrlRNfidD22ItiiGzc3gA)
[<img src="https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white">](https://www.facebook.com/faheemkhaskheli99)
[<img src="https://img.shields.io/badge/Medium-black?style=for-the-badge&logo=medium&logoColor=white">](https://medium.com/@faheemkhaskheli9)
