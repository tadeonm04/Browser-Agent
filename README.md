# 🤖 AI Browser Agent – Web Automation with AI

A personal AI-powered browser agent that automates repetitive web tasks using **WebUI**, **Playwright**, **Firefox**, and **Gemini (Google AI Studio)**. Built to simplify actions like job search, messaging, and scraping—by talking to an agent, not coding.

---

## 🚀 What This Project Does
This AI agent interacts with websites like a human:
- Performs job searches on **LinkedIn**
- Sends messages via **Gmail**
- Extracts links from **Google**, **Instagram**, and **Substack**
- Runs browser tasks in an isolated, agent-managed **Firefox** session

No Selenium scripts or manual XPath scraping—just smart prompting and WebUI.

---

## 🎯 Why I Built This
As part of my journey into AI automation, I wanted to:
- Learn **AI + Browser** integration
- Practice **prompt engineering** for real-world tasks
- Explore **agentic behavior** without writing complex automation scripts
- Build something I could use again in job search, outreach, and productivity

---

## 🧠 Core Concepts Learned
| Topic | What I Learned |
|-------|----------------|
| **WebUI** | Visual prompt interface to control agents |
| **Browser Use** | How the agent "sees" and interacts with the browser |
| **Playwright** | The backend browser control engine |
| **Prompt Engineering** | How to write clear, structured commands |
| **Google Gemini** | Used as the reasoning model (via API key) |
| **Session Control** | Agent uses a separate Firefox session; log in to sites within that session if needed |

---

## 🖼️ Key Screenshots

| WebUI Running | Gemini Setup |
|---------------|--------------|
| ![WebUI Agent Settings](./assets/webui-launch.png) | ![LLM Settings](./assets/webui-agent-settings.png) |

| Google Task | LinkedIn Task |
|-------------|----------------|
| ![Google Result Parsing](./assets/google-openai-task-start.png) | ![LinkedIn Extraction](./assets/scroll-for-links-task.png) |

---

## 🧪 Example Prompts I Used
```text
Prompt: Search for "Taylor Swift" and extract the first  5 result’s URL.
Prompt: Scroll through a page and get all Instagram/Substack links.
Prompt: Open LinkedIn, search for Software Engineer in Dublin, and read the top 3 listings.
Prompt: Log in to Gmail and send a message to X with a meme attached.
```

---

## ⚙️ How To Run It Yourself
### 🧹 Prerequisites
- Ubuntu or another Linux distribution
- Python (3.10+), Git, Pip
- `uv` (or `pip install uv`)
- Firefox installed by Patchright
- `browser-use` 0.1.48 (the project’s custom agent code is adapted to this version)

### 📦 Setup
```bash
git clone https://github.com/your-username/ai-browser-agent
cd ai-browser-agent
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Install the Firefox engine bundled with the project's browser backend:

```bash
python -m patchright install firefox
```

### 🔐 Environment Setup
Create a `.env` file:
```
GOOGLE_API_KEY=your-gemini-api-key
```

The WebUI uses Google as its fixed provider. The API key is read from `.env` and is not requested in the interface; the model and temperature can be adjusted there.

The agent launches Firefox using an isolated, agent-managed profile. It does not load your regular Firefox profile, so no profile path is needed. If Patchright reports missing system libraries, install them with:

```bash
python -m patchright install-deps firefox
```

On Linux Wayland sessions with XWayland available, the agent launches Firefox through XWayland to avoid GTK/GSettings compatibility issues.

### 🚀 Start WebUI
```bash
python3 webui.py --ip 127.0.0.1 --port 7788
```

Then visit: `http://127.0.0.1:7788`

---

## 📚 Dependencies (Main Ones)
- `patchright` (installed with `browser-use`)
- `uvicorn`
- `google` (Gemini)
- `dotenv`, `requests`, `pyppeteer`, `typing`, `starlette`

Full list in `requirements.txt`

---

## 🏁 Lessons & Reflections
This project was a game-changer in how I think about browser automation:
- I don’t need hardcoded selectors anymore
- AI agents + real browser sessions = true automation
- Prompt engineering is a skill worth mastering

---

## 📌 Credits to 
**Edouardos Stavrakis**  
AI Engineer | Tech Consultant | Founder @ NegotAI | Building AI-Powered SaaS

Feel free to connect on [LinkedIn](https://www.linkedin.com/in/edouardosstavrakis/) or check my other projects.

---

## 📌 Changes done by 
**Tadeo Nava**  
Data & AI Consultant | Analytics Translator | Bridging the gap between AI & Business impact

Feel free to connect on [LinkedIn](https://www.linkedin.com/in/tadeonava/).

---

## 📂 Folder Structure (simplified)
```text
ai-browser-agent/
├── assets/                    # Key screenshots and demo images
├── src/                       # Main application code
├── tests/                     # Test cases
├── .env                       # Environment variables
├── README.md                  # Project documentation
├── requirements.txt           # Python dependencies
├── docker-compose.yml         # Docker setup
├── webui.py                   # App runner
```

---

## 📌 Note
This is a **prototype**. The Firefox session is isolated from your regular browser profile, so sites requiring authentication must be signed in within the agent's Firefox window. Some advanced use cases (e.g. job apply flow) may require prompt tweaking.

---

## ⭐ Like it?
Give it a ⭐ and fork it for your own automation

---

## 🔗 Attribution
Codebase built on top of [Browser Use WebUI](https://github.com/browser-use/web-ui/tree/main)  
To explore the base project or contribute upstream:
```bash
git clone https://github.com/browser-use/web-ui.git
```
