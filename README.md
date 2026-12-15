# financial_researcher
# Multi-Agent Financial Researcher

An AI-powered financial research system built with **CrewAI**, using specialized AI agents to research companies and generate structured financial analysis reports.

## Agents

- **Researcher:** Searches the web for company information using SerperDev.
- **Analyst:** Evaluates research findings and generates a financial report.

## Workflow

The agents collaborate sequentially, taking a company name as input and producing a research report saved to `output/report.md`.

## Tech Stack

- Python
- CrewAI
- LLMs
- SerperDev Search API

## Setup

```bash
git clone https://github.com/YOUR_USERNAME/multi-agent-financial-researcher.git
cd multi-agent-financial-researcher
crewai install
```

Create a `.env` file with your API keys:

```env
OPENAI_API_KEY=your_api_key
SERPER_API_KEY=your_api_key
```

Run the project:

```bash
crewai run
```

Enter a company name when prompted.

## Future Improvements

- Financial data API integration
- Stock analysis and valuation metrics
- Risk assessment agent
- Interactive report dashboard

## Disclaimer

For educational and research purposes only. Not intended as financial or investment advice.
