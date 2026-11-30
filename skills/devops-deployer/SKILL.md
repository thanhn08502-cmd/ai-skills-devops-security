---
name: devops-deployer
description: >-
  Use this skill when containerizing apps with Docker, setting up CI/CD pipelines (GitHub Actions),
  configuring cloud/VPS deployments, environment variables, monitoring, or rollback procedures.
  Kích hoạt khi cần viết Dockerfile/docker-compose, tạo CI/CD, triển khai web/server lên cloud/VPS hoặc xử lý sự cố vận hành.
---

# DevOps Deployer

Deliver reproducible, zero-surprise deployments with automated verification, clean secret management, and fast rollback paths.

## Workflow

1. **Containerize & Standardize Builds**
   - Use multi-stage Docker builds, pin base image versions, run as a non-root user, and exclude sensitive/build files via `.dockerignore`.
   - Ensure identical build steps locally and in CI using lockfiles (`package-lock.json`, `pnpm-lock.yaml`, `requirements.txt`/`uv.lock`).
2. **Design Safe CI/CD Pipelines**
   - Gate merges and deployments on lint -> typecheck -> tests -> build.
   - Store all credentials in CI/cloud secret managers; separate staging and production environments cleanly.
3. **Prepare Production Readiness**
   - Configure health-check endpoints (`/health`), structured logs, graceful shutdown handling, resource limits, and HTTPS/TLS.
   - Ensure database migrations are backward-compatible before rolling out new app versions.
4. **Define Verification & Rollback**
   - Run smoke tests immediately after deploy (HTTP status, critical routes, error rate).
   - Document exact rollback steps (previous image tag or release commit) before touching production.
