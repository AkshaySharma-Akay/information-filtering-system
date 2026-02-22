# Recommender

A Django-based movie recommendation API with Prometheus monitoring support.

---

## Prerequisites

- Python 3.13+
- [uv](https://github.com/astral-sh/uv) (Python package manager)
- Docker & Docker Compose (for Prometheus)

---

## Setup & Run

### 1. Install dependencies

```bash
uv sync
```

### 2. Apply migrations

```bash
uv run python manage.py migrate
```

### 3. Start the development server

```bash
uv run python manage.py runserver
```

---

## API Endpoints

| Method | Endpoint       | Description          |
|--------|----------------|----------------------|
| GET    | `/api/movies/` | Returns list of movies |
| GET    | `/metrics`     | Prometheus metrics   |
| GET    | `/admin/`      | Django admin panel   |

---

## Prometheus Monitoring

Metrics are exposed at `http://localhost:8000/metrics` via [`django-prometheus`](https://github.com/korfuri/django-prometheus).

- To verify it, use docker to get promotheus image.
- Edit the prometheus.yml file to scrape the metrics endpoint of the Django app.
   - File would be in `etc/prometheus/prometheus.yml` in the project directory.
### prometheus.yml

Content should look like this:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'recommender'
    static_configs:
      - targets: ['host.docker.internal:8000']
```

> `host.docker.internal` resolves to your host machine from inside the Docker container — this allows Prometheus running in Docker to scrape the Django app running locally.

### Start Prometheus via Docker

Make sure the Django server is running first, then:

Run the promotheus via docker, with:
- Pull the `prom/prometheus:latest` image
- Update `prometheus.yml` file with above content (if not already done)
- Expose the Prometheus UI at `http://localhost:9090`

### Verify it's working

1. Open `http://localhost:9090/targets`
2. You should see `recommender` with state **UP**

## What gets tracked automatically

`django-prometheus` instruments the following out of the box:

- HTTP request count & latency (by method, view, status code)
- Database query count & duration
- Django cache hits/misses
- Exception counts
