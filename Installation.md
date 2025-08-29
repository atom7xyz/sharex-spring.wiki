## Index
- [Introduction](#introduction)
- [Docker Compose](#docker-compose)
- [Updating & Maintenance](#updating--maintenance)
- [Troubleshooting](#troubleshooting)

## Introduction

The application is compiled in three different variants to ensure compatibility and performance across various systems:

- **JAR version**:
  - A platform-independent version that works on almost every system with Java installed.
  - Consumes approximately `~250MB` of memory during runtime.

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
wget https://github.com/atom7xyz/sharex-spring/releases/latest/download/sharex-spring-VERSION-default.jar
```

### 3. Start the Instance:

```sh
docker compose up sharex-spring -d
```

> **Note:** To refresh the configuration, append `--force-recreate` to this command.

For configuration details, check the [documentation]().

---

## Updating & Maintenance

### Update Workflow

```sh
docker compose down && \
wget https://github.com/atom7xyz/sharex-spring/releases/latest/download/sharex-spring-NEWVERSION-APPTYPE && \
mv sharex-spring-NEWVERSION-APPTYPE ~/tools/sharex-spring/ && \
docker compose up -d --force-recreate
```

### Check Logs

```sh
docker logs sharex-spring -f
```

---

## Troubleshooting

### Common Issues

#### `docker: command not found`

1. Install docker:
```sh
curl -fsSL https://get.docker.com | sh
```

#### `Address already in use`

1. Modify `docker-compose.yml`:

```yaml
ports:
  - "8080:9007" # modify the left side of the ":"
```

2. Restart Docker:

```sh
docker compose down && docker compose up -d --force-recreate
```
