# Image Gallery

Simple Flask app: upload images and list them on the homepage.

## Run locally

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Open http://localhost:8080

## Run with Docker

```bash
docker build -t image-gallery .
docker run --rm -p 8080:5000 -v "$(pwd)/uploads:/app/uploads" image-gallery
```

Open http://localhost:8080
