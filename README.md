# ACEest Fitness – Assignment‑1 (v2.0.1)

## Overview
Aceestver 2.0.1 Flask implementation with enhanced program detail (workout + diet) and full CI/CD automation.

## Run Locally
```bash
pip install -r requirements.txt
python run.py
```

## Test
```bash
pytest
```

## Docker
```bash
docker build -t aceest-fitness:2.0.1 .
docker run -p 5000:5000 aceest-fitness:2.0.1
```

## CI/CD
- GitHub Actions: test + docker build
- Jenkins: venv → pytest → docker build
