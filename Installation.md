## Introduction

The application is built in three different variants to ensure compatibility and performance across various systems:

- **JAR version**:
  - A platform-independent version that works on almost every system with Java installed.
  - Consumes approximately **~200MB of RAM** during runtime.

- **Native ARM64/AArch64 version**:
  - Designed for 64-bit ARM architectures (e.g. Raspberry Pi and ARM servers).
  - Offers significantly improved performance and efficiency compared to the JAR version.
  - Larger executable size but consumes much less RAM (**~??MB**).

- **Native AMD64/x86_64 version**:
  - Designed for 64-bit Intel/AMD architectures.
  - Offers significantly improved performance and efficiency compared to the JAR version.
  - Larger executable size but optimized for lower memory usage (**~??MB**).

---

### SECURITY NOTICE

It is **strongly recommended** to run the software behind a reverse proxy, such as [nginx](https://nginx.org/en/) since
the application lacks built-in HTTPS support. \
Additionally, note that port `9007` will be **exposed to the internet** by default when running the application.

You can follow the [guide](https://github.com/atom7xyz/sharex-spring/wiki/Secure) to secure your instance.

---

## Docker


