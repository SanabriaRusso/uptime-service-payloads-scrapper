# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

### Running the Application
```bash
# Local development
python scrapper.py

# With Docker
docker build -t scrapper .
docker run -p 8080:8080 -v $(pwd)/requests:/usr/src/app/requests scrapper
```

### Dependencies
```bash
pip install -r requirements.txt
```

### Testing Python Syntax
```bash
python -m py_compile scrapper.py
```

## Architecture Overview

This is a simple Flask-based payload collection service designed for load testing and data scraping scenarios.

**Core Components:**
- `scrapper.py` - Single Flask application file with two endpoints
- `/` - Simple HTML info page
- `/v1/submit` - POST endpoint that accepts JSON payloads and saves them as timestamped files

**Data Flow:**
1. POST requests with JSON payloads hit `/v1/submit`
2. Payloads are saved as files in `requests/` directory with format: `payload-YYYY-MM-DD-HH:MM:SS,microseconds.json`
3. Response confirms successful storage with file path

**Docker Integration:**
- Built on Python 3.10-slim base image
- Exposes port 8080
- Creates persistent volume mount for `requests/` directory to preserve collected data

**Deployment Context:**
This service is designed to replace uptime-service-backend in MinMina network testing environments for load testing and payload collection purposes.

## CI/CD

GitHub Actions workflow builds and publishes Docker images to AWS ECR:
- Repository: `673156464838.dkr.ecr.us-west-2.amazonaws.com/uptime-service-payloads-scrapper`
- Triggered on git tags or manual dispatch
- Uses MinaFoundation runners