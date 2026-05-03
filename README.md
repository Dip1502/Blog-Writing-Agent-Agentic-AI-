# Blog-Writing-Agent-Agentic-AI-
An Agentic AI which takes care of writing content rich blogs for you!!

# 🚀 Blog Writing Agent (LangGraph + LLM + Streamlit)

An end-to-end **AI-powered blog generation system** that uses a structured pipeline to:

* Decide whether research is needed
* Fetch and filter real-world information
* Generate a high-quality blog plan
* Write each section in parallel
* Add AI-generated diagrams
* Export the final blog as Markdown + images

---

## 🧠 Architecture Overview

This project is built using a modular pipeline powered by **LangGraph**:

```
Router → (Research?) → Orchestrator → Workers → ReducerWithImages
```

### 🔹 Components

* **Router**

  * Decides whether research is needed (`closed_book`, `hybrid`, `open_book`)
* **Research (Tavily)**

  * Fetches real-world data and filters it using LLM
* **Orchestrator**

  * Creates a structured blog plan (tasks, bullets, word targets)
* **Worker Nodes**

  * Each worker writes one section of the blog (parallel execution ⚡)
* **ReducerWithImages**

  * Merges all sections
  * Decides where images are needed
  * Generates diagrams using Gemini
  * Produces final Markdown

---

## ✨ Features

* ✅ Intelligent routing (research vs no research)
* ✅ Structured output using Pydantic schemas
* ✅ Parallel content generation
* ✅ Evidence-based writing with citations
* ✅ AI-generated diagrams (Gemini)
* ✅ Streamlit UI for interactive usage
* ✅ Download blog as:

  * Markdown
  * ZIP (Markdown + images)
* ✅ View and reload past blogs

---

## 🖥️ Demo UI

* Input topic
* Select date (for recency-aware blogs)
* Generate full blog
* Preview with images
* Download outputs

---

## ⚙️ Installation

### 1. Clone the repo

```bash
git clone https://github.com/your-username/blog-writing-agent.git
cd blog-writing-agent
```

---

### 2. Create virtual environment

```bash
python -m venv venv
source venv/bin/activate   # Mac/Linux
venv\Scripts\activate      # Windows
```

---

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 Environment Variables

Create a `.env` file in the root:

```env
OPENAI_API_KEY=your_openai_key
TAVILY_API_KEY=your_tavily_key
GOOGLE_API_KEY=your_gemini_key
```

---

## ▶️ Run the App

```bash
streamlit run frontend.py
```

---

## 📂 Project Structure

```
├── bwa_backend.py      # LangGraph pipeline (core logic)
├── frontend.py         # Streamlit UI
├── images/             # Generated images
├── requirements.txt
├── .env
└── README.md
```

---

## 🔄 Example Workflow

1. User enters topic → "Vector Databases"
2. Router decides → `hybrid`
3. Research fetches latest tools
4. Orchestrator creates blog plan
5. Workers write sections in parallel
6. Reducer merges content
7. Images are generated & inserted
8. Final blog is ready 🎉

---

## 📦 Output Example

* `vector_databases.md`
* `images/`

  * `architecture.png`
  * `workflow.png`

---

## ⚠️ Notes

* If no API keys are provided:

  * Research will be skipped
  * Images won’t be generated

* Works best with:

  * OpenAI models (structured output support)

---
