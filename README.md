# Albanian Text-to-Speech Web Service

## Backend
- Python FastAPI
- gTTS for Albanian TTS
- Dockerfile for containerization

## Frontend
- Simple HTML/JS UI (frontend/index.html)

## Deployment
- Kubernetes manifest in deploy/deployment.yaml

## Usage
1. Build and run the backend:
   ```sh
   cd backend
   docker build -t albanian-tts-backend .
   docker run -p 8000:8000 albanian-tts-backend
   ```
2. Open frontend/index.html in your browser.
3. Enter Albanian text, generate, and play/download audio.

## Kubernetes
- Update `<your-backend-image>` in deployment.yaml with your built image.
- Deploy with:
   ```sh
   kubectl apply -f deploy/deployment.yaml
   ```
- Access the service at `http://<node-ip>:30080`.
