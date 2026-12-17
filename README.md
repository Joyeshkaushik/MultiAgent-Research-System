# Multi-Agent Research System

Multi-Agent Research System is an AI-powered research assistant built with Python, LangChain, Groq, Tavily, and Streamlit. It searches the web, extracts useful content from sources, writes a structured research report, and provides a critical review of the report.

The Streamlit interface shows each pipeline stage, displays intermediate outputs, and lets users download the generated report as a Markdown file.

## Features

- Web research for a user-provided topic
- Autonomous search agent with tool access
- Source scraping and readable-content extraction
- Structured AI-generated research reports
- Constructive critique with a 10-point score
- Live pipeline status and expandable raw results
- Markdown report download

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core application language |
| Streamlit | Interactive web interface |
| LangChain | Agent and prompt-chain orchestration |
| LangChain Groq | Groq-hosted LLM integration |
| Groq | LLM inference |
| Tavily | Web search API |
| Requests | HTTP requests |
| Trafilatura | Main article-content extractor |
| Readability-LXML | Fallback article-content extraction |
| Beautiful Soup | HTML parsing and cleanup |
| Python-dotenv | Environment variable loading |
| Rich | Terminal-formatted output |

## Architecture

```mermaid
flowchart LR
    U[User Topic] --> UI[Streamlit Interface]
    UI --> S[Search Agent]
    S -->|Tavily web search| W[Web Sources]
    W --> R[Reader Agent]
    R -->|Trafilatura / Readability / Beautiful Soup| C[Combined Research]
    C --> WR[Writer Chain]
    WR --> REP[Research Report]
    REP --> CR[Critic Chain]
    CR --> FB[Score and Feedback]
    FB --> UI
```

### Pipeline stages

1. **Search Agent** searches the web with Tavily and returns relevant titles, URLs, and snippets.
2. **Reader Agent** identifies a useful source and extracts readable content from it.
3. **Writer Chain** combines the search results and scraped content into a structured report.
4. **Critic Chain** evaluates the report and provides strengths, improvements, a score, and a verdict.

## Project Structure

```text
.
├── app.py                  # Streamlit application and pipeline UI
├── main.py                 # Example command-line pipeline entry point
├── requirements.txt        # Python dependencies
└── src/
    ├── agents/
    │   └── agents.py       # Search agent, reader agent, writer and critic chains
    ├── pipelines/
    │   └── pipeline.py     # Sequential research pipeline
    └── tools/
        └── tools.py        # Tavily search and URL scraping tools
```

## Prerequisites

- Python 3.10 or newer
- A Groq API key
- A Tavily API key

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/Joyeshkaushik/MultiAgent-Research-System.git
cd MultiAgent-Research-System
```

### 2. Create and activate a virtual environment

**Windows (PowerShell):**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS/Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 4. Configure API keys

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
```

Keep the `.env` file private and do not commit API keys to Git.

## Running the Application

Start the Streamlit app:

```bash
streamlit run app.py
```

Open the local URL shown by Streamlit, enter a research topic, and select **Run Research Pipeline**.

## Configuration

The LLM configuration is currently defined in `src/agents/agents.py`. The default model is `openai/gpt-oss-20b`, with deterministic generation (`temperature=0`) and a maximum of 800 output tokens.

Search and scraping behavior can be adjusted in `src/tools/tools.py`:

- Tavily search currently requests up to five results.
- Scraped content is limited to 5,000 characters per page.
- HTTP requests use a 15-second timeout.

## How It Works

The search agent calls the Tavily tool to gather recent web information. The reader agent receives those results and calls the URL scraping tool to extract readable page content. The writer chain uses the combined evidence to produce a report, and the critic chain evaluates that report for quality and accuracy.

The system uses external APIs, so report quality and availability depend on API keys, provider availability, model responses, source accessibility, and network connectivity.

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch:
   ```bash
   git checkout -b feature/your-feature
   ```
3. Commit your changes:
   ```bash
   git commit -m "Add your feature"
   ```
4. Push the branch and open a pull request.

Please keep changes focused and run the application to verify them before submitting a pull request.

## Disclaimer

Generated reports may contain inaccuracies or incomplete information. Verify important findings against the original sources before using them for academic, professional, or production purposes.
