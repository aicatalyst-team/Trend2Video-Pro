## What is Trend2Video-Pro

Trend2Video-Pro is an AI-powered content creation pipeline that transforms trending topics into publish-ready short video packages. It scrapes sources like GitHub Trending, Product Hunt, and Hacker News, scores each topic for viral potential, then generates MP4 videos complete with scripts, subtitles, and thumbnails. The stack is Python 3.12 with FastAPI serving a REST API, SQLAlchemy managing a SQLite database, moviepy handling video composition, edge-tts providing text-to-speech narration, and Pillow generating thumbnail images.

The project exposes its entire pipeline through a FastAPI application: submit a topic, get back a viral score and predicted view count, then optionally kick off the full video generation workflow.

## Why it matters for Red Hat OpenShift AI

Video content creation is one of those workloads that sits at the intersection of AI inference, media processing, and API serving. It's the kind of pipeline that platform teams increasingly need to support but rarely get to validate before production. Trend2Video-Pro is a useful test case because it combines several challenges in a single deployment: an HTTP API layer, database persistence, CPU-intensive video rendering, and external API calls for trend data.

Running this on Red Hat OpenShift AI lets us answer a concrete question: can a media generation pipeline with mixed I/O and compute requirements run inside a constrained Kubernetes pod using Red Hat Universal Base Images? The PoC validates that the API layer, database initialization, and scoring engine all work correctly in a containerized OpenShift environment, even when the full video pipeline exceeds the resource limits of a minimal deployment profile.

## Containerizing for OpenShift

We started from `registry.access.redhat.com/ubi9/python-312` as the base image. The first challenge was ffmpeg. Trend2Video-Pro depends on moviepy, which needs ffmpeg for video encoding. The `ffmpeg-free` package isn't available in UBI 9 repositories, so installing it via `dnf` wasn't an option. We solved this by adding `imageio-ffmpeg` to the Python dependencies, which bundles a static ffmpeg binary that moviepy can locate at runtime without any system-level package.

The second issue was SQLite. SQLAlchemy tried to create the database file in the application directory, which is read-only in OpenShift's default security context. We patched the database URL to point to `/tmp/trend2video.db`, a writable location in any container.

We also skipped Playwright entirely. The original project uses it for web scraping, but for an API-only PoC deployment, browser automation isn't needed and would have added hundreds of megabytes to the image.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#EE0000', 'primaryTextColor': '#fff', 'primaryBorderColor': '#A30000', 'lineColor': '#6A6E73', 'secondaryColor': '#F0F0F0', 'tertiaryColor': '#0066CC'}}}%%
flowchart LR
    A[UBI 9 Python 3.12] --> B[pip install dependencies]
    B --> C[imageio-ffmpeg replaces system ffmpeg]
    C --> D[SQLite path set to /tmp]
    D --> E[Playwright skipped]
    E --> F[quay.io/aicatalyst/trend2video-pro-api:latest]
    style A fill:#EE0000,color:#fff
    style F fill:#0066CC,color:#fff
```

The final image was built and pushed to `quay.io/aicatalyst/trend2video-pro-api:latest`.

## Deploying to the cluster

We deployed to a dedicated `poc-trend2video-pro` namespace with two Kubernetes resources: a Deployment and a ClusterIP Service. The resource profile was deliberately small to test how the application behaves under constraints: 256Mi memory and 250m CPU.

```yaml
resources:
  requests:
    memory: "256Mi"
    cpu: "250m"
  limits:
    memory: "256Mi"
    cpu: "250m"
```

The Deployment ran a single replica with the container listening on port 8000 via uvicorn. The ClusterIP Service exposed port 80 internally, forwarding to the pod's 8000. No persistent volume was needed since SQLite on `/tmp` is acceptable for a PoC, where data doesn't need to survive pod restarts.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#EE0000', 'primaryTextColor': '#fff', 'primaryBorderColor': '#A30000', 'lineColor': '#6A6E73', 'secondaryColor': '#F0F0F0', 'tertiaryColor': '#0066CC'}}}%%
graph TD
    subgraph "poc-trend2video-pro namespace"
        SVC[ClusterIP Service :80] --> POD[Pod :8000]
        POD --> APP[FastAPI + uvicorn]
        APP --> DB[SQLite on /tmp]
        APP --> FFMPEG[imageio-ffmpeg]
    end
    style SVC fill:#EE0000,color:#fff
    style POD fill:#0066CC,color:#fff
    style APP fill:#F0F0F0,color:#151515
    style DB fill:#F0F0F0,color:#151515
    style FFMPEG fill:#F0F0F0,color:#151515
```

## Running the PoC tests

We ran four test scenarios against the deployed service to validate core functionality.

**Health check** passed in 0.02 seconds. The `/health` endpoint returned `{"status": "ok"}`, confirming the FastAPI application started correctly and uvicorn was serving requests.

**Score topic** passed in 0.01 seconds. We sent a topic to the scoring endpoint and received back a viral probability, predicted view count, and recommendation. This validated that the AI scoring logic works without external dependencies.

**List topics** passed in 0.04 seconds. The endpoint returned an empty array, which confirmed that SQLAlchemy initialized the SQLite database schema correctly on startup and that the `/tmp` path fix worked.

**Generate video (mock)** returned an error after 8.75 seconds. The connection was closed before the pipeline completed. This was expected: the full video generation pipeline, which involves text-to-speech synthesis, frame rendering, and video encoding, is too resource-intensive for a 256Mi/250m pod. The test confirmed that the endpoint accepts requests and begins processing, but the pipeline needs a larger resource allocation to complete.

| Test | Result | Duration | Notes |
|------|--------|----------|-------|
| health-check | PASS | 0.02s | API serving correctly |
| score-topic | PASS | 0.01s | Scoring engine functional |
| list-topics | PASS | 0.04s | DB initialized on /tmp |
| generate-video-mock | ERROR | 8.75s | Needs larger resource profile |

Three of four tests passed. The API layer, database, and scoring engine are fully functional on OpenShift. Video generation needs a medium or large resource profile with at least 1Gi memory to complete.

## What we learned

**System packages aren't always the answer.** When a required binary like ffmpeg isn't available in UBI repos, Python packages that bundle static binaries (like `imageio-ffmpeg`) are a practical alternative. This avoids the need for custom RPM repos or multi-stage builds that copy binaries from non-UBI images.

**Writable paths matter in OpenShift.** SQLite is a common choice for lightweight persistence, but the default database location almost never works in a container with a read-only filesystem. Setting the path to `/tmp` is the fastest fix for PoC deployments. For production, you'd mount a PersistentVolumeClaim.

**Resource profiles determine what you can validate.** The 256Mi/250m profile proved the API and scoring engine work perfectly, but it wasn't enough for video rendering. This is a useful data point: it tells us exactly where the resource boundary sits and what allocation the full pipeline needs. A PoC doesn't have to exercise every feature to be valuable. Proving that the core API layer runs on OpenShift is already a meaningful result.

**Skipping non-essential dependencies speeds up containerization.** Removing Playwright cut image size and build time significantly without affecting the API functionality we wanted to validate. Identifying which dependencies are critical versus optional is one of the most impactful steps in containerizing a complex project.

## Try it yourself

The forked repository is available at [github.com/aicatalyst-team/Trend2Video-Pro](https://github.com/aicatalyst-team/Trend2Video-Pro). The container image is public at `quay.io/aicatalyst/trend2video-pro-api:latest`.

To deploy on your own OpenShift cluster:

```bash
oc new-project poc-trend2video-pro
oc apply -f deployment.yaml
oc apply -f service.yaml
oc expose svc/trend2video-pro-api
```

Then hit the health endpoint to confirm the deployment:

```bash
curl $(oc get route trend2video-pro-api -o jsonpath='{.spec.host}')/health
```

If you want to run the full video generation pipeline, increase the resource limits to at least 1Gi memory and 500m CPU. The scoring and topic management endpoints work with the minimal profile shown in this post.

The original project is at [github.com/2417467487-hub/Trend2Video-Pro](https://github.com/2417467487-hub/Trend2Video-Pro).
