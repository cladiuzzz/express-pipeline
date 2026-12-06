## Express App — Exercise 3.1 Deployment Pipeline

Access in browser: http://localhost:8080

### Pipeline Setup
1. **GitHub Actions (`.github/workflows/pipeline.yml`):** Builds and pushes `cladiuzzz18/express-app:latest` to Docker Hub on every push to `main`.
2. **Watchtower (`docker-compose.yaml`):** Runs `express-app` alongside `nickfedor/watchtower` (`WATCHTOWER_POLL_INTERVAL=60`, `WATCHTOWER_LABEL_ENABLE=true`) to automatically pull and restart `express-app` whenever a new image is pushed to Docker Hub.
