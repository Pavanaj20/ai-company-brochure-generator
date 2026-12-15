# AI-Powered Company Brochure Generator

An AI-powered application that automatically analyzes company websites and generates informative, engaging brochures using Anthropic's Claude models.

## Overview

The application accepts a company name and website URL, extracts relevant website content, identifies useful pages, and generates a structured company brochure.

It uses a multi-model workflow to balance generation quality and API efficiency.

## Architecture

1. **Website Scraping:** Extracts website content and discovers relevant links using Requests and BeautifulSoup.
2. **Intelligent Page Selection:** Claude Haiku identifies relevant pages such as About, Products, Customers, and Careers.
3. **Content Extraction:** Scrapes selected pages while applying individual text budgets.
4. **Brochure Generation:** Claude Sonnet generates a structured brochure using the collected information.
5. **Live Streaming:** Streams the generated brochure directly in the notebook.
6. **Performance Tracking:** Records token usage, execution time, pages accessed, and errors.

## Features

- Automated company website analysis.
- Intelligent webpage selection using an LLM.
- Multi-model orchestration using Claude Haiku and Sonnet.
- Professional and humorous writing tones.
- Real-time Markdown streaming.
- robots.txt compliance and request timeouts.
- Error handling and keyword-based fallback.
- Input/output token tracking.
- Benchmark evaluation across multiple real-world websites.

## Technology Stack

- Python
- Anthropic Claude API
- Requests
- BeautifulSoup
- Pandas
- Jupyter Notebook
- Python-dotenv

## Project Structure

```text
ai-company-brochure-generator/
├── brochure.ipynb
├── brochures/
├── benchmark.csv
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## Setup and Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/ai-company-brochure-generator.git
cd ai-company-brochure-generator
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

Windows:
```bash
venv\Scripts\activate
```

Linux/macOS:
```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure API credentials

Create a `.env` file using `.env.example` as a template.

Add your Anthropic API key:

```env
ANTHROPIC_API_KEY=your_api_key_here
```

Never commit your actual API key.

### 5. Run the application

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `brochure.ipynb` and execute the cells.

## Evaluation

The initial benchmark evaluated the application across eight company websites.

- Full brochures generated: 6/8 (75%)
- Average generation time: 20.7 seconds
- Average input tokens: 6,303
- Average output tokens: 1,798

A successful brochure required at least two successfully scraped pages.

These figures represent the initial benchmark run, not repeated statistical testing.

## Future Enhancements

- JavaScript-rendered website support using Playwright.
- PDF brochure generation.
- Interactive web interface using Streamlit.
- Improved factual verification and content evaluation.
- Further optimization of token consumption and execution time.

## Author

Developed as a hands-on project exploring LLM integration, web scraping, prompt engineering, and multi-model orchestration.
