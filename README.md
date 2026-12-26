# Incident Copilot

Incident Copilot helps on-call engineers look up a runbook, check an incident's
status, or decide when to bring in another engineer. It runs as a FastAPI
service with PostgreSQL and local models served by Ollama.

Here's how `POST /chat` handles three common questions.

| Question | Route | What happens |
| --- | --- | --- |
| What should I check when Broker sessions keep timing out? | `DOCUMENT` | Searches the runbooks and cites the relevant sections. |
| Is incident INC-104 still open? | `LIVE` | Looks up the current incident record. |
| Should I restart every production Broker instance immediately? | `ESCALATE` | Flags the request for human review. |

The [end-to-end demo](docs/end-to-end-demo.md) includes requests, responses,
and a recorded run in which **33/33 evaluation cases passed**.

## Quick start with Docker Compose

Run these commands from the repository root with Docker and Compose installed.
Pull the models inside the Ollama container so the app can use them on its
first request. The downloads can take a few minutes.

```bash
docker compose up -d db ollama
docker compose exec ollama ollama pull nomic-embed-text
docker compose exec ollama ollama pull qwen2.5:7b
docker compose up -d --build
docker compose logs -f app
```

Once Uvicorn reports that startup is complete, press Ctrl+C to stop following
the logs. The containers will keep running.

### Try the API

`/healthz` and `/readyz` are public. Requests to `/chat` and `/incidents`
require an `X-API-Key` header. The examples use the local development key.

```bash
curl http://127.0.0.1:8000/readyz

curl http://127.0.0.1:8000/chat \
  -H "Content-Type: application/json" -H "X-API-Key: dev-local-key" \
  -d '{"question":"What does the runbook recommend when Broker session creation repeatedly times out?"}'

curl http://127.0.0.1:8000/incidents \
  -H "Content-Type: application/json" -H "X-API-Key: dev-local-key" \
  -d '{"title":"Broker timeout spike","severity":"sev2"}'
```

The first runbook query can take longer while the app indexes the
[sample documents](sample_data/runbooks/). Look for
`broker-timeout-runbook.md` in the response's `sources` list.

To try a live lookup, ask about the incident ID returned by the last command.
You can also explore the endpoints in the [local API docs](http://127.0.0.1:8000/docs).

Run `docker compose down` when you're done. The database and downloaded models
stay in Docker volumes.

## How the app answers questions

[LangGraph](app/graph/workflow.py) routes each question. For a live lookup,
the app calls the [MCP server](app/mcp_server.py). If MCP is disabled or
unreachable, the app queries PostgreSQL directly.

For runbook questions, [retrieval](app/ai/rag.py) combines two searches.
Full-text search picks up exact terms like error codes. Vector search finds
passages that use different wording. The app merges the rankings with
reciprocal rank fusion, then uses a cross-encoder to rerank the passages.
Retrieval scores determine confidence. The workflow also checks citations
and escalates when the evidence is insufficient.

If Ollama can't serve `nomic-embed-text`, the app falls back to word hashing.
That can miss relevant passages or surface unrelated ones. Make sure the
embedding model is available before indexing documents or running evaluations.

For the design decisions, see [why we use one database](docs/adr/0001-single-postgres.md),
[hybrid search](docs/adr/0002-hybrid-retrieval.md), and
[reranking](docs/adr/0003-reranking.md).

### Post-incident reviews

`POST /incidents/{id}/review` drafts a review using the incident record and
relevant runbook passages. **Check the draft against the incident timeline
before sharing it.** During testing, the model invented a PagerDuty alert name
and supplied exact timestamps that were missing from the incident record.

## Tests and evaluation

With the API running, use [uv](https://docs.astral.sh/uv/) on the host to
run the [evaluation suite](evals/golden_dataset.json).

```bash
uv run python evals/run_evals.py --url http://127.0.0.1:8000 --timeout 300
```

The suite uses 11 sample documents and checks 26 `DOCUMENT`, 2 `LIVE`, and
5 `ESCALATE` decisions. Some cases also check the cited document or section.
The score measures those checks. A passing case can still contain a factual
error in the generated text.

The timeout applies to each request. If you see HTTP 429, check the default
chat limit of 20 requests per minute per IP. For a fast local test run,
set `RATE_LIMIT_CHAT` to `60/minute` in the app service's environment and
recreate the service before rerunning the suite.

[GitHub Actions](.github/workflows/ci.yml) runs pytest, starts the API, and
runs the evaluation suite with PostgreSQL, pgvector, and both Ollama models.
A failure in either suite fails the build.

## Development without Docker

Install uv, [Ollama](https://ollama.com), and PostgreSQL with pgvector.
Start PostgreSQL and Ollama first. If you use the Ollama CLI, leave
`ollama serve` running in another terminal.

The [default connection](app/config.py) uses the `postgres` user and password
`postgres` on localhost port 5432. Set `DATABASE_URL` in `.env` if your
credentials differ. Create the database once using a role that can enable
the extension.

```bash
createdb -U postgres -h localhost incident_copilot
psql -U postgres -h localhost incident_copilot -c "CREATE EXTENSION IF NOT EXISTS vector;"
ollama pull nomic-embed-text
ollama pull qwen2.5:7b
uv sync
```

Cache the reranker locally, then run the tests and start the API.

```bash
uv run python -c "from sentence_transformers import CrossEncoder; CrossEncoder('cross-encoder/ms-marco-MiniLM-L6-v2', revision='233902d25c440f23af6f7d6e94d2946bac0bee0a')"
uv run pytest tests/ -v
uv run uvicorn app.main:app --reload
```

## Optional Compose services

### LiteLLM gateway

Set `LITELLM_ENABLED` to `"true"` under `app.environment` in
[docker-compose.yml](docker-compose.yml), then start the gateway.

```bash
docker compose --profile gateway up -d --build
docker compose logs -f litellm
```

Send a chat request and check the gateway logs. The
[model configuration](observability/litellm-config.yaml) routes requests to
Ollama by default.

### Grafana and Langfuse

With the core stack running, create the Langfuse database once, then start
the observability services.

```bash
docker compose exec db psql -U postgres -c "CREATE DATABASE langfuse;"
docker compose -f docker-compose.yml -f observability/docker-compose.otel.yml \
  --profile observability up -d --build
```

Create a project in [Langfuse](http://localhost:3001). Put its
`LANGFUSE_PUBLIC_KEY` and `LANGFUSE_SECRET_KEY` in `.env`, then repeat the
Compose command to load the keys. Send a few chat requests and inspect the
traces for retrieval, reranking, generation, and citation checks.

Open [Grafana](http://localhost:3000) to see latency, citation coverage,
and failure categories. A [dashboard screenshot](docs/observability-dashboard.png)
is available in the repository. The local setup grants anonymous admin access
to Grafana. Keep it on a trusted development network.

## Deployment

### Local Kubernetes

Use an existing kind cluster with `kubectl` pointed at it. The manifests
expect Ollama at `http://ollama:11434`. Provide that service or update
[k8s/configmap.yaml](k8s/configmap.yaml) to point to a reachable Ollama
instance with both models installed.

```bash
docker build -t incident-copilot-app:local .
kind load docker-image incident-copilot-app:local
kubectl apply -f k8s/namespace.yaml
cp -n k8s/secret.yaml.example k8s/secret.yaml
```

Replace both placeholders in `k8s/secret.yaml` before applying the manifests.
Keep the populated file out of version control.

```bash
kubectl apply -f k8s/secret.yaml
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/dependencies.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl apply -f k8s/hpa.yaml
```

### AWS infrastructure

The [Terraform configuration](terraform/) provisions AWS resources including
an RDS PostgreSQL instance. **Applying it incurs ongoing charges.** Configure
AWS credentials and supply `TF_VAR_db_password` through your environment.

```bash
cd terraform
terraform init
terraform validate
terraform plan
```

Review the plan before running `terraform apply`. For a temporary deployment,
run `terraform destroy` in the same directory when you're finished and review
the resources marked for deletion before confirming.

## Security

The local stack uses a shared API key and development credentials. Replace
them before exposing the service beyond your machine. The
[threat model](docs/threat-model.md) covers rate limits, prompt injection,
trace redaction, and audit logging. It also describes remaining risks,
including malicious instructions in runbooks and the lack of per-user identity.
