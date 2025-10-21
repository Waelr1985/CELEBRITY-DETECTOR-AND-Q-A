# Celebrity Detector & Q&A

A Flask web app that detects a celebrity in an uploaded image and answers follow‑up questions about them. It uses OpenCV for face detection and Groq's OpenAI‑compatible API for image+text.

![Workflow](workflow.jpg)

## Features

- Face detection and annotation with OpenCV
- Vision LLM call to identify the celebrity in the image
- Q&A about the identified person via Groq LLM
- Single‑page Flask UI with TailwindCSS
- Dockerized; CircleCI + GKE deployment included

## Structure

```
app/                      # Flask app
  __init__.py             # App factory, blueprint registration
  routes.py               # Image upload + Q&A flow
  utils/
    image_handler.py      # OpenCV face detection & annotate
    celebrity_detector.py # Groq vision call to identify celebrity
    qa_engine.py          # Groq text call for Q&A
templates/
  index.html              # UI page
static/
  style.css               # Optional styles
.circleci/config.yml      # CircleCI build + deploy to GKE
kubernetes-deployment.yaml# K8s Deployment + Service
Dockerfile                # Container image
requirements.txt          # Python deps
app.py                    # Local runner
FULL_DOCUMENTATION.md     # Cloud deployment guide
```

## How It Works

1. Upload: `image_handler.py` reads upload → OpenCV decodes → Haar cascade finds faces → largest face boxed → JPEG bytes returned.
2. Identify: `celebrity_detector.py` builds an OpenAI‑compatible chat payload with text + base64 image Data URI; calls Groq (`meta-llama/llama-4-maverick-17b-128e-instruct`); extracts profile and full name.
3. Q&A: `qa_engine.py` prompts Groq with the celebrity name + your question and returns a concise answer.
4. UI: `routes.py` coordinates POSTs for upload and Q&A, rendering `templates/index.html` with preview and details.

## File Details

- `app.py`: creates app and runs Flask on `0.0.0.0:5000`.
- `app/__init__.py`: loads `.env`, sets template folder, secret key, registers blueprint.
- `app/routes.py`: main route (`/`, GET/POST); handles image upload and Q&A submission.
- `app/utils/image_handler.py`: OpenCV detection (`haarcascade_frontalface_default.xml`), annotate, re‑encode.
- `app/utils/celebrity_detector.py`: Groq chat completions with image input; parses "Full Name".
- `app/utils/qa_engine.py`: Groq chat completions for text Q&A.
- `templates/index.html`: Tailwind UI; includes some minor encoding artifacts (cosmetic).
- `.circleci/config.yml`: builds + pushes to Artifact Registry, deploys to GKE.
- `kubernetes-deployment.yaml`: deployment (port 5000) + LoadBalancer service; injects `GROQ_API_KEY` secret.
- `Dockerfile`: Python slim base; installs OpenCV libs; installs deps; exposes 5000; runs `app.py`.

## Setup (Local)

1. Install
```
pip install -e .
```
2. Create `.env`
```
GROQ_API_KEY=your_groq_api_key
SECRET_KEY=change_me
```
3. Run
```
python app.py
```
Open http://localhost:5000

## Docker

Build and run
```
docker build -t celeb-detector:latest .
docker run --rm -p 5000:5000 -e GROQ_API_KEY=your_key celeb-detector:latest
```

## CI/CD (CircleCI → GKE)

- Configure CircleCI env vars: `GCLOUD_SERVICE_KEY` (base64), `GOOGLE_PROJECT_ID`, `GKE_CLUSTER`, `GOOGLE_COMPUTE_REGION`.
- Ensure a K8s secret `llmops-secrets` exists with key `GROQ_API_KEY`.
- Pipeline builds image → pushes to Artifact Registry → applies `kubernetes-deployment.yaml`.

## Notes & Limits

- Model: `meta-llama/llama-4-maverick-17b-128e-instruct` (change in utils if needed).
- Haar cascades are fast but basic; consider stronger detectors for production.
- Identification depends on image clarity and model knowledge.

## Future Improvements

- Stronger face detection (DNN); optional crop/align before inference
- JSON‑structured outputs and robust parsing
- Caching results; rate limiting and better input validation
- Health endpoint and K8s probes

