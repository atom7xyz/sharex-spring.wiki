## Introduction

The application is compiled in three different variants to ensure compatibility and performance across various systems:

- **JAR version**:
  - A platform-independent version that works on almost every system with Java installed.
  - Consumes approximately **~200MB of RAM** during runtime.

- **Native ARM64/AArch64 version**:
  - Designed for 64-bit ARM architectures (e.g. Raspberry Pi and ARM servers).
  - Offers significantly improved performance and efficiency compared to the JAR version.
  - Larger executable size but optimized for lower memory usage (**~??MB**).

- **Native AMD64/x86_64 version**:
  - Designed for 64-bit Intel/AMD architectures.
  - Offers significantly improved performance and efficiency compared to the JAR version.
  - Larger executable size but optimized for lower memory usage (**~??MB**).

### SECURITY NOTICE

It is **strongly recommended** to run the software behind a reverse proxy, such as [nginx](https://nginx.org/en/) since
the application lacks built-in HTTPS support. \
Additionally, note that port `9007` will be **exposed to the internet** by default when running the application.

You can follow the [guide](https://github.com/atom7xyz/sharex-spring/wiki/Secure) to secure your instance.

---

## Docker Compose

### JAR version

1. **Ensure that you have Docker and Docker Compose installed on your system.**
2. **Download the docker-compose and the application file:**

   ```shell
   wget https://raw.githubusercontent.com/atom7xyz/sharex-spring/refs/heads/master/docker/jar-default/docker-compose.yml && \
   wget https://github.com/atom7xyz/sharex-spring/releases/download/0.0.9/sharex-spring-0.0.9-default.jar
   ```

3. **Move the application JAR file to a convenient directory:**

   ```shell
   mkdir -p ~/tools/sharex-spring && \
   mv ./sharex-spring-0.0.9-default.jar ~/tools/sharex-spring/ && \
   mv ./docker-compose.yml ~/tools/sharex-spring/ && \
   cd ~/tools/sharex-spring/
   ```

   > **Note:** You **can** have a different directory from `~/tools/sharex-spring/`.

4. **Start your instance in the background:**

   ```shell
   docker compose up sharex-spring -d
   ```

   > **Note:** To refresh the configuration append `--force-recreate` to this command.

For configuration, check out the [documentation]().
<br>
<br>

### Native AMD64/x86_64 version

1. **Ensure that you have Docker and Docker Compose installed on your system.**
2. **Download the docker-compose and the application file:**

   ```shell
   wget https://raw.githubusercontent.com/atom7xyz/sharex-spring/refs/heads/master/docker/arm64-native/docker-compose.yml && \
   wget https://github.com/atom7xyz/sharex-spring/releases/download/0.0.9/sharex-spring-0.0.9-arm64
   ```

3. **Move the application JAR file to a convenient directory:**

   ```shell
   mkdir -p ~/tools/sharex-spring && \
   mv ./sharex-spring-0.0.9-amd64 ~/tools/sharex-spring/ && \
   mv ./docker-compose.yml ~/tools/sharex-spring/ && \
   cd ~/tools/sharex-spring/
   ```

   > **Note:** You **can** have a different directory from `~/tools/sharex-spring/`.

4. **Start your instance in the background:**

   ```shell
   docker compose up sharex-spring -d
   ```

   > **Note:** To refresh the configuration append `--force-recreate` to this command.

For configuration, check out the [documentation]().
<br>
<br>

### Native ARM64/AArch64 version

1. **Ensure that you have Docker and Docker Compose installed on your system.**
2. **Download the docker-compose and the application file:**

   ```shell
   wget https://raw.githubusercontent.com/atom7xyz/sharex-spring/refs/heads/master/docker/amd64-native/docker-compose.yml && \
   wget https://github.com/atom7xyz/sharex-spring/releases/download/0.0.9/sharex-spring-0.0.9-amd64
   ```

3. **Move the application JAR file to a convenient directory:**

   ```shell
   mkdir -p ~/tools/sharex-spring && \
   mv ./sharex-spring-0.0.9-amd64 ~/tools/sharex-spring/ && \
   mv ./docker-compose.yml ~/tools/sharex-spring/ && \
   cd ~/tools/sharex-spring/
   ```

   > **Note:** You **can** have a different directory from `~/tools/sharex-spring/`.

4. **Start your instance in the background:**

   ```shell
   docker compose up sharex-spring -d
   ```

   > **Note:** To refresh the configuration append `--force-recreate` to this command.

For configuration, check out the [documentation]().
<br>
<br>