# SmartCampus practical lab

Lyna Ben Abderahmen | SOA & Microservices

The completed lab includes the following deliverables.

- [English report with answers, commands and screenshots](docs/SmartCampus_Report.pdf)
- [Corrected application and configuration files](SmartCampus_Codespaces/)
- [Terminal screenshots](docs/screenshots/)
- [Submission ZIP](BenAbderahmen_Lyna_SmartCampus.zip)

The original preparation ZIP and ticket_service.gz image archive are also included at the repository root.

## Prepare a fresh Codespace

Run these commands once from the repository root, before using the corrected application files. The supplied preparation ZIP contains the original starter files. Extracting it over existing corrected files can overwrite changes.

```bash
unzip -n SMARTCOMPUSEPREPARARTION.zip
cp ticket_service.gz SmartCampus_Codespaces/ticket-service-v2.tar.gz
cd SmartCampus_Codespaces
bash setup.sh
bash check_environment.sh
```

Wait for READY FOR EXAM. The existing lab Codespace has already completed preparation. The teacher's original move command is `mv ticket_service.gz SmartCampus_Codespaces/ticket-service-v2.tar.gz`, run from the repository root. The copy command above preserves the tracked archive.

## Run the corrected lab

The corrected Dockerfile, compose.yaml and k8s manifests are already included in SmartCampus_Codespaces. The commands below start in `SmartCampus_Codespaces/`. Open another terminal for HTTP requests when a port-forward is running. Use the existing kind cluster named `exam` with its namespace, database, ConfigMap, Secret and gateway created by setup.

Set `POSTGRES_PASSWORD` in a local `.env` using `.env.example` as a template. Keep the local `.env` excluded from Git and the submission. The supplied `.gitignore` handles this.

## Q1 - Dockerfile

The image uses python:3.12-slim. Copying requirements.txt before application code preserves the dependency cache when code changes. pip uses --no-cache-dir. Gunicorn binds to port 5000 and runs as appuser. COPY --chown gives appuser permission to read the extracted application files. The final health response identifies the server as gunicorn.

```bash
docker build -t ticket-service:1.0.0 .
docker compose up -d --force-recreate api
docker compose logs --tail=20 api
curl -i http://localhost:8000/health
```

## Q2 - Build image

The build and image listing show ticket-service:1.0.0. The Dockerfile was subsequently corrected for Gunicorn and file ownership, then rebuilt. The Q1 health screenshot shows the final runtime result.

```bash
docker build -t ticket-service:1.0.0 .
docker images ticket-service
```

## Q3 - Docker Compose

The API maps host port 8000 to container port 5000 and connects to service db. PostgreSQL has a health check and the API depends on service_healthy. restart: on-failure restarts the API after an unsuccessful exit. PostgreSQL has no host port mapping. The named volume campus_data stores database files at /var/lib/postgresql/data. A local .env supplies POSTGRES_PASSWORD. The shared template contains only a placeholder.

```bash
cp -n .env.example .env
# Set POSTGRES_PASSWORD in the local .env file.
docker compose config --quiet
docker compose up -d --wait
docker compose ps
```

## Q4 - Functional tests and persistence

The health endpoint returned 200 OK through Gunicorn. The persistence transcript shows ticket ID 1 for student 101 with title Wi-Fi connection problem and status OPEN before container removal. Docker Compose removed both containers and the network, then recreated them. GET /tickets returned the same ticket afterward, and PostgreSQL was healthy. The named volume campus_data persists independently of the containers. docker compose down preserves it by default.

```bash
curl -i http://localhost:8000/health
curl -i -X POST http://localhost:8000/tickets \
  -H "Content-Type: application/json" \
  -d '{"student_id":101,"title":"Wi-Fi connection problem"}'
curl -i http://localhost:8000/tickets
docker compose down
docker compose up -d --wait
curl -i http://localhost:8000/tickets
```

## Q5 - Kubernetes Deployment

The Deployment uses ticket-service:1.0.0, two replicas, matching app: ticket selectors and labels, port 5000, and a /health readiness probe. Environment variables come from the existing api-config ConfigMap and api-secret Secret. Both Pods reached 1/1 Ready and Running.

```bash
kind load docker-image ticket-service:1.0.0 --name exam
kubectl apply -f k8s/deployment.yaml
kubectl -n exam rollout status deployment/api --timeout=120s
kubectl -n exam get pods -l app=ticket
```

## Q6 - Service troubleshooting

The Service selector was changed from app: student to app: ticket to select the API Pods. targetPort was changed from 8000 to 5000 to reach Gunicorn. The port-forwarded /health request returned 200 OK. The endpoints listing confirms three backends at 10.244.0.15:5000, 10.244.0.16:5000 and 10.244.0.17:5000. This listing was captured after scaling to three replicas in Q7.

```bash
kubectl apply -f k8s/service.yaml
kubectl -n exam get endpoints api
kubectl -n exam port-forward service/api 8001:5000
# In another terminal
curl -i http://localhost:8001/health
```

## Q7 - Scaling and self-healing

Scaling produced three ready Pods. After Pod api-76c984b999-5fgv6 was deleted, a new Pod ending in d55m2 appeared and all three Pods became ready. The Deployment manages a ReplicaSet, which reconciles the actual Pod count with the desired count of three.

```bash
kubectl -n exam scale deployment/api --replicas=3
kubectl -n exam rollout status deployment/api --timeout=120s
kubectl -n exam get pods -l app=ticket
kubectl -n exam delete pod api-76c984b999-5fgv6
kubectl -n exam get pods -l app=ticket -w
```

## Q8 - Rolling update and rollback

The update to ticket-service:2.0.0 completed successfully and rollout history showed revisions 1 and 2. The rollback completed successfully and the Deployment image returned to ticket-service:1.0.0.

```bash
kubectl -n exam set image deployment/api ticket=ticket-service:2.0.0
kubectl -n exam rollout status deployment/api --timeout=120s
kubectl -n exam rollout history deployment/api
kubectl -n exam get deployment api -o jsonpath='{.spec.template.spec.containers[0].image}'
kubectl -n exam rollout undo deployment/api
kubectl -n exam rollout status deployment/api --timeout=120s
kubectl -n exam get deployment api -o jsonpath='{.spec.template.spec.containers[0].image}'
```

## Q9 - API Gateway

The NGINX upstream was changed to http://api:5000/. The trailing slash maps /api/tickets to /tickets. The gateway returned 401 without a key, 401 with an incorrect key and 200 with campus-key. The valid response was [], consistent with the independent Kubernetes database. A gateway gives clients one entry point, routes requests to backend services and centralizes access checks. Gateways can also centralize rate limiting and request logging.

```bash
kubectl apply -f k8s/gateway-config.yaml
kubectl -n exam rollout restart deployment/gateway
kubectl -n exam rollout status deployment/gateway --timeout=120s
kubectl -n exam port-forward service/gateway 8080:80
# In another terminal
curl -i http://localhost:8080/api/tickets
curl -i -H "X-API-Key: wrong-key" http://localhost:8080/api/tickets
curl -i -H "X-API-Key: campus-key" http://localhost:8080/api/tickets
```

## Final state and submission

The observed live Deployment ended on image 1.0.0 with three replicas after Q7 and Q8. The submitted Deployment manifest retains the two replicas required by Q5. Applying it again sets the live replica count to two.

The submission excludes the local .env, database passwords and image archive. The instructor's preparation ZIP and image remain at the repository root for workspace preparation.

The report includes the healthy Compose container status, the complete container removal and recreation transcript with ticket ID 1 before and after, and the Service endpoints listing. The earlier screenshot that displayed the local password is excluded.
