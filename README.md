# Production-Grade Hardened URL Shortener

### 🚀 Week 2 Capstone Project — DevOps & Container Security

This repository contains the blueprints and implementation details for a **Production-Grade, Architecturally Hardened URL Shortener**. 
The project serves as a comprehensive capstone demonstrating container security, strict microservice isolation, automated CI/CD integration, vulnerability management, and infrastructure resilience.

---

## 🏗️ System Architecture & Hardening Overview

The system is designed around a multi-tier microservices pattern structured explicitly to enforce zero-trust security and high availability:

* **Reverse Proxy Layer (Nginx):** Acts as the single ingress gateway. Configured with native rate-limiting rules (`10r/s` with burst tolerances) to mitigate Distributed Denial of Service (DDoS) and brute-force lookup attempts.
* **Application Layer (FastAPI/Uvicorn):** Operates under an unprivileged user (`appuser`), minimizing host takeover risks if an application-layer vulnerability occurs. Utilizes lazy connections to Redis.
* **Data Tier (Redis 7):** Completely isolated inside an internal back-end network with zero direct public egress or ingress path. Enforces cryptographic password authorization at runtime.

### 🔒 Core Security Configurations Applied

1. **Strict Network Segmentation:** The network layout isolates tiers completely using standard bridge networks:
   * `frontend`: Links Nginx and the FastAPI App.
   * `backend`: Internal-only network (`internal: true`) connecting the FastAPI App and Redis. Nginx cannot route packets to or discover the Redis cluster.
2. **Cryptographic Secrets Management:** Passwords and application encryption keys are never passed through plain text system environment variables. Instead, they utilize **Docker Secrets**, injected as read-only, group-scoped operational files in `/run/secrets/`.
3. **Hardened Non-Root Execution:** The application target image drops kernel privileges explicitly at build time, eliminating standard root-level hazards (`USER appuser`).
4. **Deterministic Resource Caps:** Avoids host starvation or noisy-neighbor issues by binding exact compute windows to containers (`deploy.resources.limits`).
5. **Vulnerability Purgatory Phase:** Base packages undergo system upgrades inside multi-stage Docker builds. Build artifacts (`pip`, `setuptools`, `wheel`) are purged post-installation to prevent target package tampering or drift.

---

### Step 1 - Clone the repo
```
git clone https://github.com/panche20/security-hardened-url-shortener-project
```

### Step 2 - Create .env with environment details

```
REDIS_HOST=redis
REDIS_PORT=6379
APP_PORT=8000
```

### Step 3 - Create a directory called secrets

```
mkdir -p secrets
echo "strongpassword123" > secrets/redis_password.txt
echo "my-super-secret-app-key-$(openssl rand -hex 16)" > secrets/secret_key.txt
chmod 644 secrets/*.txt
```

### Step 4 - Final security checklist

```
cd ~/projects/url-shortener
docker compose build --no-cache
docker compose up -d

# 1. All containers healthy?
docker compose ps

# 2. No secrets in env?
docker inspect url-shortener-app-1 \
  --format '{{range .Config.Env}}{{.}}{{"\n"}}{{end}}'

# 3. Non-root user?
docker compose exec app whoami

# 4. Network isolation — nginx can't reach redis?
docker compose exec app python -c "import redis, os; r=redis.Redis(host='redis', port=6379, password=open('/run/secrets/redis_password').read().strip()); print('Connected! Response:', r.ping())"

OR

docker compose exec app python -c "import socket; s = socket.socket(); s.settimeout(2); s.connect(('redis', 6379)); print('Port 6379 is OPEN')"

# 5. Resource limits applied?
docker stats --no-stream

# 6. Trivy scan clean?
trivy image --severity HIGH,CRITICAL \
  --ignore-unfixed \
  $(docker compose images -q app)

# 7. App works end-to-end?
curl http://localhost/health
curl -X POST http://localhost/shorten \
  -H "Content-Type: application/json" \
  -d '{"url": "https://github.com"}'
```
