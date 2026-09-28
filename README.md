# ResearchMind — Multi-Agent AI Research Assistant

> Type a topic. Four AI agents collaborate to search the web, read real pages, write a full report, and score it — all in seconds.

---

## What is this?

ResearchMind is an AI-powered research assistant that does the heavy lifting for you. Instead of opening ten browser tabs, reading through walls of text, and trying to piece together a coherent summary — you just type in a topic, hit a button, and four specialized AI agents get to work.

Think of it like having a small team:

- One person searches the internet for you
- Another clicks through and actually reads the best pages
- A third writes everything up into a clean, structured report
- And a fourth reviews the report and gives it a score out of 10

All of this happens automatically, one step after another, with a live progress view so you can watch each agent work in real time.

## Reality check (reviewed 2026-09-28)

The search tool now returns up to five result snippets instead of stopping at the first one. More results give the reader a choice, but search order is not a reliability score. A webpage can be old, misleading, or contain instructions aimed at the AI. Treat pages as evidence to inspect, not commands to obey. Open the cited links and compare important claims with a second independent source before relying on a report. The critic's score is another model's opinion, not proof that the report is true. This project also sends searches and report text to external APIs, so avoid entering private data and check provider costs first.

---

## How It Works

The project runs a **4-step pipeline**, where each step feeds into the next:

### Step 1 — Search Agent

Uses the [Tavily API](https://tavily.com/) to search the web for recent, reliable information on your topic. It returns titles, URLs, and short snippets — similar to what you'd see on a search engine results page.

### Step 2 — Reader Agent

Takes the most relevant URL from the search results and actually scrapes the page using BeautifulSoup. This gives the system real, deep content — not just a snippet — so the final report has substance.

### Step 3 — Writer Chain

A GPT-4o-mini powered writing chain takes all the gathered research and turns it into a structured report with:

- Introduction
- Key Findings (at least 3 well-explained points)
- Conclusion
- Sources (all URLs used)

### Step 4 — Critic Chain

A second AI chain reviews the report like an editor would. It gives a score out of 10, lists strengths and areas to improve, and writes a one-line verdict. Honest and direct.

---

## Tech Stack

| Layer           | Tools Used                         |
| --------------- | ---------------------------------- |
| LLM             | OpenAI GPT-4o-mini (via LangChain) |
| Web Search      | Tavily API                         |
| Web Scraping    | BeautifulSoup + Requests           |
| Agent Framework | LangChain Agents                   |
| UI              | Streamlit                          |
| Env Management  | python-dotenv                      |

---

## Setup

### 1. Clone the repo

```bash
git clone git@github.com:vishalsehgalvs/Multi_Agent_AI_Research_Assistant.git
cd Multi_Agent_AI_Research_Assistant
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Set up your API keys

Create a `.env` file in the project root (or copy `.env.example`):

```
OPENAI_API_KEY=your_openai_key_here
TAVILY_API_KEY=your_tavily_key_here
```

You'll need:

- **OpenAI API key** → [platform.openai.com](https://platform.openai.com/)
- **Tavily API key** → [tavily.com](https://tavily.com/) (free tier available)

### 4. Run the app

```bash
streamlit run app.py
```

Or run it as a plain terminal script (no UI):

```bash
python pipeline.py
```

---

## Project Structure

```
├── app.py           # Streamlit UI — the visual interface
├── pipeline.py      # Same pipeline but runs in your terminal
├── agents.py        # Defines the 4 agents/chains and LLM setup
├── tools.py         # Web search (Tavily) and URL scraping tools
├── requirements.txt # All Python dependencies
└── .env             # Your API keys (never commit this)
```

---

## Suggested Improvements

A few things worth fixing or adding as the project grows:

1. **Bug in `web_search` tool** — the `return` statement in `tools.py` is sitting _inside_ the `for` loop, so only the first search result ever gets returned. Moving it one level out would give the agent all 5 results to work with.

2. **Add a `.env.example` file** — right now there's no hint of what environment variables are needed. A simple example file would save anyone setting this up for the first time a lot of guesswork.

3. **Missing `langchain-mistralai` in `requirements.txt`** — `agents.py` imports it at the top (even when commented out). It should either be in requirements or the import should be removed to avoid install errors.

4. **Redundant `dotenv` package in requirements** — `requirements.txt` lists both `python-dotenv>=1.0.0` and `dotenv~=0.9.9`. These are actually two different packages and the old `dotenv` one can be dropped.

5. **Allow the user to choose the LLM** — the Mistral option is already stubbed out in `agents.py`. Exposing a model selector in the Streamlit sidebar would make this much more flexible.

6. **Let the user pick how many sources to scrape** — right now only one URL is scraped. Letting users choose 1–3 pages would improve report depth significantly.

7. **Add a history tab** — save past reports in session state so users can flip back to earlier searches without re-running the pipeline.

---

## License

MIT — free to use and build on.
