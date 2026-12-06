# Quick Start Guide

## Requirements
- Python 3.10+

## Installation

### Option 1: pip install from GitHub (recommended)
```bash
# Create virtual environment (recommended)
python3 -m venv .venv
source .venv/bin/activate  # Linux/Mac
# .venv\Scripts\activate   # Windows

# Install python-sdk
pip install git+https://github.com/sumitrao9/python-sdk
```

### Option 2: Local development
```bash
git clone https://github.com/sumitrao9/python-sdk
cd python-sdk
python3 -m venv .venv
source .venv/bin/activate
pip install -e .[dev]
```

## Usage

```python
from python_sdk import Client

# Initialize client
client = Client(api_key="your-api-key")

# Use SDK features
result = client.some_method()
print(result)
```

## Development
```bash
# Run tests
pytest

# Lint
ruff check .
ruff format .

# Type check
mypy .
```

