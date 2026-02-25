# OpenClaw on Hostinger VPS with HTTPS (Traefik Reverse Proxy Setup)

![Docker](https://img.shields.io/badge/Docker-Containerized-blue?logo=docker)
![Traefik](https://img.shields.io/badge/Traefik-Reverse%20Proxy-9D0FB0?logo=traefikproxy)
![Let's Encrypt](https://img.shields.io/badge/SSL-Let's%20Encrypt-brightgreen?logo=letsencrypt)

![OpenClaw HTTPS Deployment](docs/images/deployment-slides.gif)

Production-ready setup for exposing **OpenClaw** securely via HTTPS subdomain on a Hostinger VPS using Docker + Traefik.

> 📖 **Read the full tutorial on Medium:**  
> [ทำให้ OpenClaw บน Hostinger เข้าใช้งานผ่าน HTTPS + Subdomain แทน IP](https://jjaru.medium.com/ทำให้-openclaw-บน-hostinger-เข้าใช้งานผ่าน-https-subdomain-แทน-ip-640490e66332)

---

## 📌 Description

This project allows you to access OpenClaw via:

```
https://openclaw.your-domain.com
```

Instead of:

```
http://IP:PORT
```

![Before vs After](docs/images/before-after.png)

Traefik automatically handles:

- SSL certificate issuance (Let's Encrypt)
- HTTP → HTTPS redirection
- Host-based routing

---

## 📚 Table of Contents

- [Architecture](#-architecture)
- [Prerequisites](#-prerequisites)
- [Project Structure](#-project-structure)
- [Environment Setup](#-environment-setup)
- [Docker Compose Configuration](#-docker-compose-configuration)
- [Deployment](#-deployment)
- [DNS Configuration](#-dns-configuration)
- [Accessing OpenClaw](#-accessing-openclaw)
- [Troubleshooting](#-troubleshooting)
- [License](#-license)

---

## 🏗 Architecture

```
User → https://openclaw.domain.com
        ↓
     Traefik (ports 80/443)
        ↓
   OpenClaw container (internal PORT)
```

![Architecture Diagram](docs/images/architecture.png)

---

## ✅ Prerequisites

- Hostinger VPS
- Docker installed
- Subdomain pointing to VPS public IP
- OpenClaw container image available

---

## 📁 Project Structure

```
openclaw-hostinger-https/
│
├── docker-compose.yml       # Traefik + OpenClaw services
├── .env.example             # Environment variable template
├── .gitignore               # Git ignore rules
├── README.md                # This file
│
└── docs/
    └── images/
        ├── cover.png              # Project overview slide
        ├── before-after.png       # Before/After comparison
        ├── architecture.png       # Architecture diagram
        ├── docker-containers.png  # Running containers screenshot
        ├── openclaw-login.png     # Final result screenshot
        └── deployment-slides.gif  # Animated deployment guide
```

---

## ⚙️ Environment Setup

Copy the example file:

```bash
cp .env.example .env
```

Edit `.env` and configure your values:

```env
DOMAIN_NAME=your-domain.com
OPENCLAW_SUBDOMAIN=openclaw
SSL_EMAIL=your@email.com

PORT=55390
TZ=Asia/Kuala_Lumpur
OPENCLAW_GATEWAY_TOKEN=CHANGE_ME
OPENAI_API_KEY=sk-proj-CHANGE_ME
```

⚠️ **Important:**

- `PORT` must match the internal port OpenClaw listens on.
- If `OPENCLAW_GATEWAY_TOKEN` is missing, you will get:

```
gateway token not set
```

---

## 🐳 Docker Compose Configuration

The `docker-compose.yml` file sets up:

- **Traefik** reverse proxy with automatic SSL via Let's Encrypt
- **OpenClaw** container with host-based routing labels
- Shared Docker network (`edge`) for inter-service communication

Run both services in the same Docker network for proper routing.

<details>
<summary>📄 View docker-compose.yml</summary>

```yaml
services:
  traefik:
    image: traefik
    command:
      - --providers.docker=true
      - --providers.docker.exposedbydefault=false
      - --entrypoints.web.address=:80
      - --entrypoints.websecure.address=:443
      - --entrypoints.web.http.redirections.entryPoint.to=websecure
      - --entrypoints.web.http.redirections.entryPoint.scheme=https
      - --certificatesresolvers.mytlschallenge.acme.tlschallenge=true
      - --certificatesresolvers.mytlschallenge.acme.email=${SSL_EMAIL}
      - --certificatesresolvers.mytlschallenge.acme.storage=/letsencrypt/acme.json
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - traefik_data:/letsencrypt
      - /var/run/docker.sock:/var/run/docker.sock:ro
    networks:
      - edge

  openclaw:
    image: ghcr.io/hostinger/hvps-openclaw:latest
    env_file:
      - .env
    expose:
      - "${PORT}"
    volumes:
      - ./data:/data
      - ./data/linuxbrew:/home/linuxbrew
    networks:
      - edge
    labels:
      - traefik.enable=true
      - traefik.http.routers.openclaw.rule=Host(`${OPENCLAW_SUBDOMAIN}.${DOMAIN_NAME}`)
      - traefik.http.routers.openclaw.entrypoints=web,websecure
      - traefik.http.routers.openclaw.tls=true
      - traefik.http.routers.openclaw.tls.certresolver=mytlschallenge
      - traefik.http.services.openclaw.loadbalancer.server.port=${PORT}

networks:
  edge:

volumes:
  traefik_data:
```

</details>

---

## 🚀 Deployment

Start the stack:

```bash
docker compose up -d
```

Verify containers are running:

```bash
docker ps
```

![Running Containers](docs/images/docker-containers.png)

---

## 🌐 DNS Configuration

Create an **A record** in your DNS provider:

| Type | Name      | Value (VPS IP) |
|------|-----------|----------------|
| A    | openclaw  | YOUR_SERVER_IP |

Wait for DNS propagation if necessary.

---

## 🔓 Accessing OpenClaw

Open your browser and navigate to:

```
https://openclaw.your-domain.com
```

If configured correctly, you should see the OpenClaw login page:

![OpenClaw Login Page](docs/images/openclaw-login.png)

---

## 🛠 Troubleshooting

### 502 / 504 Errors

- Ensure Traefik and OpenClaw are in the same Docker network.
- Ensure the load balancer port matches `${PORT}`.

### Gateway Token Not Set

- Verify `OPENCLAW_GATEWAY_TOKEN` exists in `.env`
- Restart container:

```bash
docker restart <openclaw_container_name>
```

---

## 📄 License

MIT (or your preferred license)
