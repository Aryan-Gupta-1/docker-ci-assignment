# Assignment 2: Dockerize a Small App with Basic CI Check

## Files
- `app.py`: Flask application exposing `/` and `/health` on port `5000`.
- `requirements.txt`: Python dependencies (`flask`).
- `Dockerfile`: Containerizes the app using `python:3.12-slim` and a non-root user (`appuser`).
- `.dockerignore`: Excludes unnecessary files from the Docker build context.
- `.github/workflows/build.yml`: GitHub Actions CI workflow that builds the image on every push and tests `/health`.

## Build and Run Locally

```bash
docker build -t myapp .
docker run -d --name myapp -p 5000:5000 myapp
curl localhost:5000/health
```

**Health Check Output:**
```text
<!-- Replace with your actual curl localhost:5000/health output or screenshot -->
```

To stop and remove the container when done:
```bash
docker rm -f myapp
```

---

## Task 4: Teammate's Dockerfile & Run Command — Bugs and Fixes

Original broken snippet:
```dockerfile
FORM python:3.12-slim
WORKDIR /app
COPY . .
RUN pip install -r requirement.txt
CMD ["python", "app.py"]
```
Run command:
```bash
docker run -p 5000:8080 myapp
```

### Problems Found & Fixes

1. **Invalid `FORM` instruction**
   - **Problem:** `FORM python:3.12-slim` is a typo; Docker requires `FROM` to specify the base image.
   - **Fix:** Change `FORM` to `FROM`:
     ```dockerfile
     FROM python:3.12-slim
     ```

2. **Wrong requirements filename**
   - **Problem:** `RUN pip install -r requirement.txt` fails because the file in the repository is named `requirements.txt` (plural), not `requirement.txt`.
   - **Fix:** Change `requirement.txt` to `requirements.txt`:
     ```dockerfile
     RUN pip install --no-cache-dir -r requirements.txt
     ```

3. **Container port mismatch in `docker run`**
   - **Problem:** `app.py` runs Flask on `port=5000` (`app.run(host="0.0.0.0", port=5000)`), but `-p 5000:8080` maps host port `5000` to container port `8080`, where nothing is listening—so the app cannot be reached.
   - **Fix:** Map host port `5000` to container port `5000` (and document `EXPOSE 5000` in the `Dockerfile`):
     ```bash
     docker run -p 5000:5000 myapp
     ```

4. **Layer caching improvement (best practice)**
   - **Note:** Running `COPY . .` before `pip install` forces Docker to reinstall dependencies on every code edit. Copying `requirements.txt` and installing first keeps dependency installation cached.
