# 🏗️ AI Website Development Team

A Streamlit-based multi-agent AI system that turns a natural-language
website description into a complete, responsive, single-file
HTML/CSS/JavaScript website.

The application uses **LangGraph** to orchestrate a team of specialized
AI agents and **Ollama with the `llama3.2` model** to generate and
review the website. The Streamlit interface displays the progress and
output of each stage and lets you download the final `website.html`.

## ✨ Features

-   🤖 **Multi-agent workflow** using LangGraph
-   👁️ **Supervisor Agent** for workflow orchestration
-   📋 **Requirements Agent** for structured project requirements
-   🎨 **Design Agent** for detailed UI/UX specifications
-   ⚙️ **Build Agent** for generating the complete website
-   🧪 **Testing Agent** for reviewing and fixing generated code
-   ✅ **Final Review** before delivering the website
-   🖥️ **Streamlit UI** with live pipeline progress
-   📄 Generated website delivered as a single HTML file
-   📥 One-click download of `website.html`
-   📱 Generated websites are instructed to be responsive and
    interactive
-   🔍 Built-in source preview and test-report display

## 🧠 How It Works

The application follows this workflow:

``` text
User Website Description
          │
          ▼
┌─────────────────────┐
│  Supervisor Agent   │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Requirements Agent  │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│    Design Agent     │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│     Build Agent     │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│    Testing Agent    │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│    Final Review     │
└──────────┬──────────┘
           │
           ▼
      website.html
```

Each worker returns its result to the Supervisor. The Supervisor records
the current stage and routes the workflow to the next agent through
LangGraph conditional edges.

## 📁 Project Structure

``` text
project/
│
├── app.py
├── graph.py
└── README.md
```

### `app.py`

The Streamlit frontend.

It is responsible for:

-   Rendering the application interface
-   Collecting the user's website description
-   Showing the five-agent team
-   Displaying pipeline progress
-   Showing individual agent outputs
-   Displaying supervisor notes
-   Handling errors
-   Showing the generated HTML
-   Providing the final `website.html` download

### `graph.py`

The LangGraph backend and multi-agent workflow.

It contains:

-   `WebDevState` --- shared workflow state
-   `get_llm()` --- Ollama LLM factory
-   `requirements_agent()`
-   `design_agent()`
-   `build_agent()`
-   `tester_agent()`
-   `supervisor_node()`
-   `finalize_node()`
-   `route_supervisor()`
-   `build_graph()`
-   `run_pipeline()`

## 🛠️ Technology Stack

  Technology            Purpose
  --------------------- ------------------------------------
  Python                Application language
  Streamlit             Web UI
  LangGraph             Multi-agent workflow orchestration
  LangChain Ollama      Connection to the local Ollama LLM
  Ollama                Local LLM runtime
  Llama 3.2             AI model used by the agents
  HTML/CSS/JavaScript   Generated website technology

The application creates a `ChatOllama` instance using the `llama3.2`
model and different temperatures for different agent roles.

## ⚙️ Prerequisites

Before running the project, make sure you have:

1.  Python installed
2.  Ollama installed and running
3.  The `llama3.2` model available locally

The application specifically expects the Ollama model:

``` text
llama3.2
```

## 🚀 Installation

### 1. Clone or copy the project

Place the following files in the same directory:

``` text
app.py
graph.py
README.md
```

### 2. Create a virtual environment

Windows:

``` bash
python -m venv venv
venv\Scripts\activate
```

macOS/Linux:

``` bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Python dependencies

``` bash
pip install streamlit langgraph langchain-ollama
```

If you want to keep dependencies reproducible, create a
`requirements.txt` containing:

``` text
streamlit
langgraph
langchain-ollama
```

Then install with:

``` bash
pip install -r requirements.txt
```

### 4. Start Ollama

Make sure Ollama is running:

``` bash
ollama serve
```

In another terminal, download the required model:

``` bash
ollama pull llama3.2
```

You can verify that the model is available with:

``` bash
ollama list
```

## ▶️ Run the Application

From the project directory:

``` bash
streamlit run app.py
```

Streamlit will display a local URL, normally similar to:

``` text
http://localhost:8501
```

Open that address in your browser.

## 📝 Using the Application

1.  Start the Streamlit application.
2.  Enter a detailed description of the website you want to create.
3.  Click **Build My Website**.
4.  The agents will process the request sequentially.
5.  Review the Requirements, Design, Build, and Testing outputs in the
    UI.
6.  When the pipeline completes, the generated website appears in the
    final section.
7.  Click **Download website.html**.
8.  Open the downloaded HTML file in a browser.

### Example Request

``` text
Create a portfolio website for a freelance photographer
specialising in landscape and wildlife photography.

Use a dark, dramatic visual style with full-screen image
galleries, a bio section, a contact form, and social media links.
Make it responsive for mobile, tablet, and desktop.
```

More detailed requirements generally give the agents more information to
work with.

## 🤖 Agent Responsibilities

### 1. Supervisor Agent 👁️

The Supervisor controls the workflow.

It:

-   Determines which agent should run next
-   Reviews the current stage
-   Produces concise supervisor notes
-   Routes the workflow using LangGraph

### 2. Requirements Agent 📋

Converts the user's description into a structured requirements document
covering:

-   Project overview
-   Core features
-   Content requirements
-   Visual design direction
-   Navigation and structure
-   User experience
-   Technical constraints
-   Out-of-scope items

### 3. Design Agent 🎨

Converts the requirements into an implementation-ready design
specification.

It defines:

-   Color palette
-   Typography
-   Spacing
-   Layout architecture
-   Component styles
-   Visual effects
-   Animations
-   Responsive breakpoints
-   Imagery and icons
-   Overall aesthetic

### 4. Build Agent ⚙️

Generates the complete website.

The generated website is instructed to:

-   Start with `<!DOCTYPE html>`
-   End with `</html>`
-   Keep CSS inside a `<style>` tag
-   Keep JavaScript inside a `<script>` tag
-   Avoid CSS framework CDNs
-   Include meaningful content
-   Be mobile responsive
-   Include animations and interactions
-   Include a header/navigation
-   Include a hero section
-   Include at least three content sections
-   Include a footer

### 5. Testing Agent 🧪

Reviews the generated website and fixes problems.

It checks:

-   HTML structure
-   CSS completeness
-   JavaScript errors
-   Responsive behavior
-   Navigation
-   Requested features
-   Missing content
-   Visual polish
-   Accessibility basics

The tester returns both a test report and corrected HTML.

### 6. Final Review ✅

The finalization stage approves the current HTML and exposes it as the
final website output.

## 🔄 LangGraph Workflow

The graph starts at the Supervisor:

``` text
START
  ↓
Supervisor
  ↓
Requirements
  ↓
Supervisor
  ↓
Design
  ↓
Supervisor
  ↓
Build
  ↓
Supervisor
  ↓
Testing
  ↓
Supervisor
  ↓
Finalize
  ↓
END
```

The worker agents return to the Supervisor after completing their stage.
LangGraph conditional routing determines the next node.

## 🧩 Shared State

The workflow shares information through `WebDevState`.

Important fields include:

``` python
user_request
requirements
design_spec
html_code
test_report
final_html
next_agent
supervisor_log
agent_outputs
iteration
```

This allows later agents to use the output generated by earlier agents.

## 🌡️ Model Temperatures

Different agents use different temperatures:

  Agent            Temperature Purpose
  -------------- ------------- ----------------------------------------
  Requirements             0.5 Structured and consistent requirements
  Design                   0.8 More creative design generation
  Build                    0.3 More deterministic code generation
  Testing                  0.2 More consistent code review
  Supervisor               0.4 Balanced routing commentary

## 🛡️ Error Handling

The Streamlit application catches pipeline exceptions and provides a
dedicated message for common Ollama connection problems.

If Ollama cannot be reached, make sure:

``` bash
ollama serve
```

is running and that the model exists:

``` bash
ollama pull llama3.2
```

If another pipeline error occurs, the application can display the full
traceback through the UI.

## 🐛 Troubleshooting

### `Could not connect to Ollama`

Start Ollama:

``` bash
ollama serve
```

Then verify the model:

``` bash
ollama list
```

If necessary:

``` bash
ollama pull llama3.2
```

### `ModuleNotFoundError`

Install the project dependencies:

``` bash
pip install streamlit langgraph langchain-ollama
```

### The pipeline completes without HTML

The application includes a fallback for unexpected model output. If no
usable HTML is produced, try:

-   Providing a more detailed website description
-   Running the request again
-   Checking that `llama3.2` is available
-   Checking the displayed pipeline error or traceback

### Website generation is slow

The workflow makes multiple LLM calls because each specialized agent
performs a separate stage. Generation time therefore depends on the
local Ollama model and available system resources.

## 📌 Current Scope

This project generates a **single-file static website** containing HTML,
CSS, and JavaScript.

The generated website is not automatically deployed to a hosting
provider. The application instead provides the completed HTML as a
downloadable file.

The current implementation also relies on **local Ollama**, rather than
a cloud API.

## 🔮 Possible Future Enhancements

Potential extensions include:

-   Support for additional Ollama models
-   Groq/OpenAI/other LLM providers
-   Website preview inside the Streamlit application
-   Automatic ZIP export
-   Multi-page website generation
-   GitHub repository export
-   Automated browser-based testing
-   Accessibility scoring
-   SEO analysis
-   Image generation integration
-   RAG-based design/component libraries
-   Human approval checkpoints
-   Agent retry and quality-scoring loops
-   Deployment integrations

## 📄 License

No license is specified in the current project files. Add a license
before distributing the project publicly.

## 👨‍💻 Project Summary

**AI Website Development Team** demonstrates how a group of specialized
AI agents can collaborate through a graph-based workflow to transform a
natural-language website request into a complete frontend
implementation.

The key idea is to separate the development process into specialized
stages---requirements, design, implementation, testing, and final
review---while using a Supervisor agent and LangGraph to coordinate the
process.
