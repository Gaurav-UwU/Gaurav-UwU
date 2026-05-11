<p align="center">
  <img src="banner.svg" alt="Gaurav Mankele. AI Product, Analytics, Product Management. Third-year at IIT Bombay." width="100%">
</p>

Third-year Chemical Engineering undergrad at IIT Bombay, with a minor in Machine Intelligence and Data Science (CMInDS). CPI 8.93. I ship product feature proposals as live web artefacts, build small AI tools that I actually use, and write Python that quietly runs on a schedule.

Looking for **Product Management** and **AI Product** internship roles at consumer tech, fintech, and AI-first companies.

---

## What I'm building

### [`product-proposals`](https://github.com/Gaurav-UwU/product-proposals) — 7 PM proposals shipped as live demos

One-pager product feature proposals for Indian consumer-tech companies. Each one is a deployed Vercel page targeted at a specific company and used as a cold-email wedge. The Blinkit proposal got me to Round 1 in April 2026.

Targets: Blinkit, Flipkart Minutes, Spinny, ZILO Fashion, Sahi (F&O), Pronto Quick Commerce, Scapia.

### [`llm-evals-pm`](https://github.com/Gaurav-UwU/llm-evals-pm) — multi-model judge for PM proposals

Inspired by Karpathy's [llm-council](https://github.com/karpathy/llm-council) and Haize Labs' [verdict](https://github.com/haizelabs/verdict). Takes a product proposal, scores it across six PM-specific dimensions (clarity, evidence, user truth, metric design, feasibility, strategic fit) using three LLM judges in parallel. Median plus disagreement spread, not mean. Disagreement is its own signal.

### [`intraday-playbook`](https://github.com/Gaurav-UwU/intraday-playbook) — NSE intraday backtest framework

Event-driven backtest framework for Indian equity intraday strategies, calibrated for retail Zerodha MIS costs. Three strategies (Opening Range Breakout, VWAP mean reversion, Gap-and-Go), walkforward optimization, deployable signal dashboard. At Rs 10-15k capital, transaction costs are 30% of edge. The framework bakes in Zerodha's actual rate card so backtests don't lie.

Live signal dashboard: https://intraday-playbook.vercel.app

### [`fitness-photo-calorie`](https://github.com/Gaurav-UwU/fitness-photo-calorie) — daily tracker with vision calorie logging

Personal fitness tracker built in a single HTML file. Photo to calorie estimation via Gemini 2.5 Flash. Auto-rotating workout planner, weight sparkline, 30-day discipline heatmap. No backend, no build step, ~2,400 lines.

Live: https://fitness-plan-seven.vercel.app

### [`outreach-engine`](https://github.com/Gaurav-UwU/outreach-engine) — cold-email pipeline

A 500-line Python script using only the standard library to run my own cold outreach. Atomic CSV state, threaded follow-ups, three-stage cadence with documented psychology, weekday-only sends, idempotent on crash. In production from February 2026.

---

## Stats that matter

- **6 product proposals** shipped end-to-end and used in cold outreach
- **100+ contacts** in active outreach across 30 target consumer-tech and fintech companies
- **Round 1** at Blinkit (Eternal Ltd.) via cold-email proposal, April 2026
- **National Finalist**, Casefront 2026 (powered by Master's Union)
- **Winner**, ConsultX 2024 (IoT smart-meter + DISCOM business model)

---

## Also on my desk

- **Casefront 2026**: National Finalist in a product-strategy competition
- **Prodcom**: full PM loop on mess-food-waste at IIT Bombay residential hostels (user research → data system → pilot)
- **PredictRAM**: equity research intern, LoR from CEO
- **Cinnamon Wealth**: valuation modeling intern

---

## Stack

Python (pandas, numpy, scikit-learn, openai/anthropic SDKs, OpenRouter), JavaScript (vanilla, Tailwind via CDN), HTML, SQL, basic shell, Vercel for deploys, Gmail SMTP, Gemini Vision, OpenRouter for multi-model work.

Currently learning: production LLM evals, real RAG (not toy demos), and the boring parts of analytics that nobody puts in tutorials.

---

## How to reach me

- **Email**: gauravmankele.iitb@gmail.com
- **LinkedIn**: https://www.linkedin.com/in/gaurav-mankele-21aa201ba/
- **Phone**: +91 7007816616
- **Roll number**: 23B0435 (IIT Bombay)

If you're hiring for an AI Product or PM internship at a fast-growing consumer tech, fintech, or AI-first company in India, I'd love to send you a custom proposal. Tell me what gap you'd want me to look at; I'll write the page in a weekend and you can decide from there.
