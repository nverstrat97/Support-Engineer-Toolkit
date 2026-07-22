# Support Engineer Toolkit

A web application built with FastAPI to help support engineers diagnose websites, APIs, DNS, SSL certificates, and other common SaaS issues.

## Why I Built This

As a Tier 2 Support Specialist, I wanted to build a toolkit that reflects the types of technical problems I solve every day while continuing to improve my Python and backend development skills.

This project serves as both a practical troubleshooting utility and a portfolio piece demonstrating software engineering, networking, and API development.

## Features

### Current
- ✅ FastAPI backend
- ✅ Interactive API documentation

### Planned
- Website Health Checker
- DNS Lookup
- SSL Certificate Inspector
- HTTP Header Viewer
- Security Header Analysis
- Log Analyzer
- API Request Tester
- JSON Formatter & Validator
- Scan History
- User Authentication

## Tech Stack

- Python
- FastAPI
- SQLAlchemy
- SQLite
- HTML
- CSS
- JavaScript
- Bootstrap

## Roadmap

### Version 0.1
- [x] Project setup
- [x] FastAPI server
- [ ] Homepage
- [ ] Navigation

### Version 0.2
- [ ] Website Health Checker

### Version 0.3
- [ ] DNS & SSL tools

### Version 0.4
- [ ] Scan history

### Version 1.0
- [ ] Authentication
- [ ] Improved UI
- [ ] Docker support
- [ ] Automated testing

## Running Locally

```bash
git clone https://github.com/nverstrat97/Support-Engineer-Toolkit.git
cd Support-Engineer-Toolkit

python3 -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt

uvicorn app.main:app --reload
```

Then open:

```
http://127.0.0.1:8000
```

## Author

**Nathan VerStrat**

GitHub: https://github.com/nverstrat97
