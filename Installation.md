## Index
- [Introduction](#Introduction)
- [Docker Compose](#Docker_Compose)
- Configuration Guide
- Troubleshooting
- FAQs
- Updating & Maintenance

## Introduction

The application is compiled in three different variants to ensure compatibility and performance across various systems:

- **JAR version**:
  - A platform-independent version that works on almost every system with Java installed.
  - Consumes approximately `~200MB` of RAM during runtime.

- **Native ARM64/AArch64 version**:
  - Designed for 64-bit ARM architectures (e.g. Raspberry Pi and ARM servers).
  - Offers significantly improved performance and efficiency compared to the JAR version.
  - Larger executable size but optimized for lower memory usage (`~??MB`).

- **Native AMD64/x86_64 version**:
  - Designed for 64-bit Intel/AMD architectures.
  - Offers significantly improved performance and efficiency compared to the JAR version.
  - Larger executable size but optimized for lower memory usage (`~??MB`).

### SECURITY NOTICE

It is **strongly recommended** to run the software behind a reverse proxy, such as [nginx](https://nginx.org/en/) since
the application lacks built-in HTTPS support. Additionally, port `9007` will be **exposed to the internet** by default when running the application.

After installation, follow the [guide](https://github.com/atom7xyz/sharex-spring/wiki/Secure) to secure your instance.

---

## Docker Compose

### 1. Setup directory

```shell
mkdir -p ~/tools/sharex-spring && \
cd ~/tools/sharex-spring
```

> **Note:** You **can** choose a different directory from `~/tools/sharex-spring/`.

### 2. Download the contents

Use the table below to download the correct version for your system:

JAR version:
```shell
wget https://raw.githubusercontent.com/atom7xyz/sharex-spring/refs/heads/master/docker/jar-default/docker-compose.yml && \
wget https://github.com/atom7xyz/sharex-spring/releases/latest/download/sharex-spring-default.jar
```
Native ARM64/AArch64 version:
```shell
wget https://raw.githubusercontent.com/atom7xyz/sharex-spring/refs/heads/master/docker/arm64-native/docker-compose.yml && \
wget https://github.com/atom7xyz/sharex-spring/releases/latest/download/sharex-spring-0.0.9-arm64
```
Native AMD64/x86_64 version:
```shell
wget https://raw.githubusercontent.com/atom7xyz/sharex-spring/refs/heads/master/docker/amd64-native/docker-compose.yml && \
wget https://github.com/atom7xyz/sharex-spring/releases/latest/download/sharex-spring-0.0.9-amd64
```

### 3. Start the Instance:

```sh
docker compose up sharex-spring -d
```

> **Note:** To refresh the configuration, append `--force-recreate` to this command.

For configuration details, check the [documentation]().

---

## Configuration Guide

### Edit Docker Compose Environment Variables

Modify the `docker-compose.yml` file to change configuration settings. Example:

```yaml
version: '3'
services:
  sharex-spring:
    image: atom7xyz/sharex-spring:latest
    ports:
      - "9007:9007"
    environment:
      - SPRING_PROFILES_ACTIVE=prod
      - UPLOAD_DIRECTORY=/data/uploads
```

Restart the container to apply changes:

```sh
docker compose down && docker compose up -d
```

---

## Troubleshooting

### Common Issues

#### **Docker Command Not Found**

```sh
curl -fsSL https://get.docker.com | sh
```

#### **Port 9007 Already in Use**

Modify `docker-compose.yml`:

```yaml
ports:
  - "8080:9007"
```

Restart Docker:

```sh
docker compose down && docker compose up -d
```

#### **Check Logs**

```sh
docker logs sharex-spring -f
```

---

## Updating & Maintenance

### Update Workflow

```sh
docker compose down && \
wget https://github.com/atom7xyz/sharex-spring/releases/latest/download/sharex-spring-NEWVERSION && \
mv sharex-spring-NEWVERSION ~/tools/sharex-spring/ && \
docker compose up -d --force-recreate
```

---

## FAQs

### Does this support HTTPS out of the box?
No, use a reverse proxy such as `nginx` or `Caddy`.

### Can I run this on Windows?
Yes, using WSL2 with Docker.

### How do I check the running container logs?
Use:

```sh
docker logs sharex-spring -f
```

