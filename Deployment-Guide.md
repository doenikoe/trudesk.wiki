# Deployment Guide

This guide covers how to deploy the **Trudesk Lightweight Port** on a client server (VPS or cloud VM) using **Docker Compose** or as a **standalone single binary**. The entire stack requires only the application container and PostgreSQL—no Node.js runtime, MongoDB, or Elasticsearch cluster is needed.

---

## 1. Minimum Server Requirements

| Component | Recommended Minimum |
| :--- | :--- |
| **CPU** | 1 vCPU |
| **RAM** | 512 MB – 1 GB (including PostgreSQL) |
| **Disk** | 10 GB SSD (more depending on file attachments) |
| **OS** | Linux (Ubuntu 22.04/24.04 LTS, Debian 12, or similar) |
| **Reverse Proxy** | Caddy or Nginx with HTTPS (recommended for production) |

---

## 2. Environment Configuration (`.env`)

Create a `.env` file alongside your deployment manifest and fill in the values below:

```env
# Server
APP_ENV=production
APP_PORT=8080
APP_BASE_URL=[https://helpdesk.clientdomain.com](https://helpdesk.clientdomain.com)

# Database (PostgreSQL)
DATABASE_URL=postgres://trudesk:strong_password_here@postgres:5432/trudesk?sslmode=disable

# Storage (File Attachments)
STORAGE_DRIVER=local # or "s3" for S3-compatible object storage
STORAGE_LOCAL_PATH=/data/uploads

# Authentication — Local (Default)
AUTH_LOCAL_ENABLED=true
SESSION_SECRET=replace-with-32-plus-char-random-secret
SESSION_COOKIE_SECURE=true

# Authentication —