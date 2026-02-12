# Multi-Provider News Summarizer (OpenAI + Anthropic)

This project fetches top headlines from NewsAPI, summarizes them with OpenAI (fast + cost-effective), and analyzes sentiment with Anthropic Claude (better nuance). It includes fallback logic, rate limiting, and cost tracking to stay within a daily budget.

## What it does
- Fetches news articles from **NewsAPI**
- Generates **2–3 sentence summaries** with **OpenAI**
- Runs **sentiment analysis** with **Anthropic**
- **Fallback**: if OpenAI summarization fails, Anthropic handles summarization too
- **Rate limiting** for NewsAPI/OpenAI/Anthropic calls
- **Cost tracking** (token estimates + total cost + budget warning/exceed)

## Setup
### 1) Create and activate a virtual environment
```bash
python3 -m venv venv
source venv/bin/activate
### 2)pip install -r requirements.txt
### 3)Create a .env file in the project root (do not commit it):
OPENAI_API_KEY=your-openai-key-here
ANTHROPIC_API_KEY=your-anthropic-key-here
NEWS_API_KEY=your-newsapi-key-here

ENVIRONMENT=development
MAX_RETRIES=3
REQUEST_TIMEOUT=30
DAILY_BUDGET=5.00

#How to run
Validate configuration: python config.py
Fetch headlines (sanity check): python news_api.py
Test providers + cost tracker: python llm_providers.py
Run the summarizer report: python summarizer.py
Run the interactive app: python main.py

#Example output
NEWS SUMMARIZER - Multi-Provider Edition
✓ Fetched 3 articles from News API
→ Summarizing with OpenAI... ✓
→ Analyzing sentiment with Anthropic... ✓

COST SUMMARY
Total requests: 6
Total cost: $0.00XX
Average cost per request: $0.0000XX

#Cost analysis
Costs are estimated in llm_providers.py using a pricing table (per 1M tokens). For each request the app estimates:
	•	input tokens (prompt)
	•	output tokens (response)
	•	total cost = input_cost + output_cost

CostTracker stores each request (provider/model/tokens/cost), computes totals, and checks DAILY_BUDGET.
To reduce costs: process fewer articles, shorten article text in prompts, use cheaper models (e.g., gpt-4o-mini), and lower max output tokens.

#Tests
Run all tests: pytest test_summarizer.py -v

#Notes
	•	.env must stay out of git (it contains secrets)
	•	If you hit rate limits, reduce number of articles or concurrency
	•	If you exceed budget, increase DAILY_BUDGET or process fewer articles