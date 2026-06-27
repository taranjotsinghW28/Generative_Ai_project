# 🕵️ Investigative Research AI Agent

An AI-powered investigative research assistant built using **LangChain**, **Groq**, and **Gemini Vision**.

The agent researches public information about people, companies, and organizations by combining web search, webpage analysis, relationship discovery, image analysis, and audio transcription.

---

## Features

- 🌐 Live Web Search
- 📄 Webpage Content Analysis
- 🤝 Relationship Discovery
- 🖼️ Image Analysis
- 🎤 Audio Transcription
- 📊 Network Relationship Mapping
- 📑 Structured Investigation Reports

---

## Tools

### 1. Web Search

Searches the web for reliable public information about a person, company, or organization.

---

### 2. Webpage Reader

Reads and extracts important information from webpages returned by web search.

---

### 3. Hidden Connection Discovery

Finds relationships between people, organizations, companies, events, and other public entities.

---

### 4. Image Analyzer

Analyzes uploaded images using Gemini Vision.

---

### 5. Audio Transcriber

Transcribes uploaded audio files into text.

---

## Investigation Modes

The agent automatically determines:

- Positive PR Investigation
- Negative Watchdog Investigation
- Balanced Investigation

---

## Report Format

The generated report includes:

- Summary
- Background
- Key Findings
- Relationship Network
- Timeline
- Sources

---

## Technologies Used

- Python
- LangChain
- Groq LLM
- Gemini Vision
- Tavily Search API
- BeautifulSoup
- Requests
- gTTS

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/investigative-ai-agent.git
```

Move into the project folder:

```bash
cd investigative-ai-agent
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Environment Variables

Create a `.env` file and add:

```env
GROQ_API_KEY=your_key
GOOGLE_API_KEY=your_key
TAVILY_API_KEY=your_key
```

---

## Run

Launch the notebook:

```bash
jupyter notebook
```

Open:

```
main.ipynb
```

Run all cells.

---

## Example Queries

```
Investigate Salman Khan.

Give a detailed report on Elon Musk.

Find relationships between OpenAI and Microsoft.

Analyze this image.

Transcribe this audio.
```

---

## Project Structure

```
├── main.ipynb
├── README.md
├── requirements.txt
├── pyproject.toml
├── uv.lock
├── .gitignore
└── .env (not included)
```

---

## Future Improvements

- Interactive Network Graphs
- PDF Report Generation
- Multi-language Investigations
- Source Credibility Scoring
- Investigation History

---

## License

This project is for educational and research purposes.