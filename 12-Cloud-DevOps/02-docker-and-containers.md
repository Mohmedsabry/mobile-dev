# Docker and Containers

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** file 01 (Linux), Phase 11 file 02 (Ktor server)

## Why it matters

Containers package your app **with its exact runtime and dependencies**, so it runs the same on
your laptop, in CI, and in production ("works on my machine" solved). Every modern deployment
target (Cloud Run, Kubernetes, ECS, Fly.io) runs containers. For mobile developers, Docker also
gives **reproducible Android CI builds** and one-command local backends.

---

## 1. Core concepts

| Concept | Meaning |
|---|---|
| **Image** | a read-only template: filesystem layers + metadata (entrypoint, env, exposed ports). Built from a Dockerfile |
| **Container** | a running (or stopped) instance of an image: an isolated **process** with a thin writable layer on top |
| **Layer** | each Dockerfile instruction creates a cached, content-addressed layer. Unchanged layers are reused |
| **Registry** | stores images: Docker Hub, GHCR, Google Artifact Registry, ECR |
| **Tag / digest** | `medicalab-api:1.4.2` (mutable label) vs `@sha256:…` (immutable). **Pin digests for reproducibility** |

### Containers are not VMs
- A container is a **Linux process** isolated with kernel features:
  - **namespaces** (its own view of PIDs, network, mounts, users, hostname),
  - **cgroups** (CPU and memory limits).
- It **shares the host kernel**, so it starts in milliseconds and uses little overhead.
- On macOS and Windows, Docker Desktop runs a lightweight Linux VM underneath (WSL2 on Windows).
- Standards: **OCI** image and runtime specs. Docker, Podman, containerd and Kubernetes all speak
  them.

```bash
docker run --rm -it -p 8080:8080 -e DB_URL=… medicalab-api:dev     # run (remove after exit, interactive, port map, env)
docker ps -a; docker logs -f <id>; docker exec -it <id> sh          # list, logs, shell inside
docker stop <id>                                                    # SIGTERM, then SIGKILL after 10s
docker images; docker image history medicalab-api:dev               # layers and sizes
docker inspect <id>; docker stats                                   # details; live CPU/mem
docker system df; docker system prune                               # disk usage; cleanup
```

---

## 2. Dockerfile best practices: a multi-stage build for Ktor

```dockerfile
# syntax=docker/dockerfile:1.7

############ Stage 1: build ############
FROM eclipse-temurin:21-jdk AS build
WORKDIR /src

# 1) Copy only build files first → dependency layer is cached until these change
COPY gradlew settings.gradle.kts build.gradle.kts gradle.properties ./
COPY gradle ./gradle
RUN --mount=type=cache,target=/root/.gradle ./gradlew --no-daemon dependencies > /dev/null

# 2) Copy sources (changes often) and build the fat jar
COPY src ./src
RUN --mount=type=cache,target=/root/.gradle ./gradlew --no-daemon buildFatJar -x test

############ Stage 2: minimal runtime ############
FROM eclipse-temurin:21-jre-alpine AS runtime
# (alternatives: gcr.io/distroless/java21-debian12 — no shell, smaller attack surface;
#  or a custom jlink runtime with only needed modules)

RUN addgroup -S app && adduser -S app -G app          # non-root user
WORKDIR /app
COPY --from=build --chown=app:app /src/build/libs/*-all.jar /app/server.jar

USER app
EXPOSE 8080
ENV JAVA_OPTS="-XX:MaxRAMPercentage=75 -XX:+ExitOnOutOfMemoryError"
HEALTHCHECK --interval=30s --timeout=3s CMD wget -qO- http://localhost:8080/health/live || exit 1

# exec form → java is PID 1 and receives SIGTERM directly (graceful shutdown)
ENTRYPOINT ["sh", "-c", "exec java $JAVA_OPTS -jar /app/server.jar"]
```

**Why each practice matters:**
- **Multi-stage:** the JDK, Gradle, and sources stay in the build stage. The final image contains
  only the JRE + jar (~150–200 MB → under 100 MB with jlink or distroless).
- **Layer order:** least-changing first, so dependency downloads are cached and a code change
  rebuilds only the last layers.
- **BuildKit cache mounts** (`--mount=type=cache`) persist the Gradle cache between builds without
  baking it into layers.
- **`.dockerignore`** keeps the build context small and avoids leaking secrets:

```
.git
.gradle
build
**/build
.idea
*.iml
.env
local.properties
```

- **Non-root user:** if the app is compromised, the attacker isn't root in the container.
- **Exec-form entrypoint / `exec`:** shell-form `CMD java -jar …` makes `sh` PID 1, and it doesn't
  forward SIGTERM, so you lose graceful shutdown and get a SIGKILL after the timeout. Alternatively
  use `tini` / `docker run --init`.
- **JVM in containers:** modern JVMs respect cgroup limits. `MaxRAMPercentage=75` leaves headroom
  for metaspace, threads and native memory. Without limits, the container can be OOM-killed
  (**exit 137**).
- **One process per container** (the app). Logs go to **stdout/stderr** (the platform collects
  them).
- **Pin base image versions** (`21-jre-alpine` → ideally pinned by digest, updated by
  Renovate/Dependabot).
- **No secrets in images** (`ENV JWT_SECRET=…` or a `COPY .env` ends up in the layers forever).
  Inject secrets at runtime. For build-time secrets, use `RUN --mount=type=secret`.

**Alternative builders (no Dockerfile):**
- **Jib** (Google, a Gradle plugin) builds optimized layered JVM images without a Docker daemon.
- Ktor's Gradle plugin has `buildImage` / `publishImage` tasks (Jib-based).
- **Cloud Native Buildpacks** (`pack build`, Spring Boot's `bootBuildImage`).

---

## 3. Volumes, networks, environment and secrets

### Storage
- A container's writable layer **disappears with the container**.
- **Named volumes** (`-v pgdata:/var/lib/postgresql/data`) are managed by Docker and survive
  container recreation. Use them for databases.
- **Bind mounts** (`-v $(pwd)/config:/app/config:ro`) map host paths. Use them for dev (live code
  and config).
- `tmpfs` mounts are in memory (for scratch data).

### Networks
- The default **bridge** network: containers get private IPs, and you publish ports to the host
  with `-p host:container`.
- **User-defined networks** (compose creates one automatically) give containers **DNS by service
  name** (`jdbc:postgresql://db:5432/…`).
- `-p 127.0.0.1:5432:5432` publishes only on localhost (don't expose dev databases on all
  interfaces).

### Environment and secrets
- `-e KEY=value` / `--env-file .env` for configuration (12-factor).
- Secrets:
  - in development, `.env` files (git-ignored),
  - in production, the platform's secret manager (GCP Secret Manager, AWS Secrets Manager,
    Kubernetes Secrets + external-secrets, Docker/compose `secrets:` mounted as files under
    `/run/secrets/`).
  - Prefer **secrets as files**: env vars leak into crash dumps, `docker inspect`, and child
    processes.

---

## 4. docker compose for local stacks

```yaml
# compose.yaml
name: medicalab
services:
  api:
    build: .
    image: medicalab-api:dev
    ports: ["8080:8080"]
    environment:
      DB_URL: jdbc:postgresql://db:5432/medicalab
      DB_USER: medicalab
      DB_PASSWORD_FILE: /run/secrets/db_password
      REDIS_URL: redis://cache:6379
    secrets: [db_password]
    depends_on:
      db: { condition: service_healthy }          # wait until Postgres accepts connections
      cache: { condition: service_started }
    restart: unless-stopped

  db:
    image: postgres:17-alpine
    environment:
      POSTGRES_DB: medicalab
      POSTGRES_USER: medicalab
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets: [db_password]
    volumes: ["pgdata:/var/lib/postgresql/data"]
    ports: ["127.0.0.1:5432:5432"]                # for local tools only
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U medicalab -d medicalab"]
      interval: 5s
      retries: 10

  cache:
    image: valkey/valkey:8-alpine                 # or redis:7-alpine
    ports: ["127.0.0.1:6379:6379"]

  adminer:                                        # optional DB UI, dev only
    image: adminer
    ports: ["127.0.0.1:8081:8080"]
    profiles: ["tools"]                           # started only with --profile tools

volumes:
  pgdata:

secrets:
  db_password:
    file: ./secrets/db_password.txt               # git-ignored
```

```bash
docker compose up -d --build        # build + start everything
docker compose logs -f api
docker compose ps
docker compose exec db psql -U medicalab
docker compose --profile tools up -d
docker compose down                 # stop + remove containers (volumes kept)
docker compose down -v              # also delete volumes (fresh DB)
docker compose watch                # rebuild/sync on file changes (develop.watch config)
```

- **Mobile dev win:** run the whole backend locally with one command, then point the Android
  emulator at `http://10.0.2.2:8080` (the emulator's alias for the host's localhost).
- Use **Testcontainers** for tests (Phase 11) and compose for manual local runs.

---

## 5. Image size and security scanning

### Reduce size (and attack surface)
| Base image | Approximate size | Notes |
|---|---|---|
| `eclipse-temurin:21-jdk` | ~450 MB | build stage only |
| `eclipse-temurin:21-jre` (Ubuntu) | ~270 MB | glibc, a shell, package manager |
| `eclipse-temurin:21-jre-alpine` | ~190 MB | musl libc (usually fine for JVM apps) |
| `gcr.io/distroless/java21-debian12` | ~200 MB | **no shell or package manager**, so fewer CVEs and harder exploitation |
| custom `jlink` runtime on distroless/base or alpine | **~80–120 MB** | only the needed JDK modules (`jdeps` lists them) |
| GraalVM native image | ~50–100 MB, starts in ms | build complexity, reflection configuration. Good for serverless cold starts |

- Use `docker image history` or **dive** (`dive medicalab-api:dev`) to find wasted layers.
- Don't install build tools in the runtime image. Clean package caches in the same `RUN` layer.

### Scanning
```bash
trivy image medicalab-api:dev                 # OS packages + Java dependencies (jar) CVEs
trivy image --severity HIGH,CRITICAL --exit-code 1 medicalab-api:dev   # fail CI on serious issues
docker scout cves medicalab-api:dev           # Docker's scanner
grype medicalab-api:dev                       # Anchore's scanner
syft medicalab-api:dev -o spdx-json > sbom.json   # SBOM (software bill of materials)
```

- **Fixing a finding:**
  - update the base image (most OS CVEs), or
  - bump the vulnerable library (e.g., a transitive Netty or Jackson version via Gradle
    constraints).
  - If a CVE isn't exploitable in your context, document it (Trivy `.trivyignore` with a reason
    and an expiry).
- **Supply chain:**
  - sign images (**cosign**/Sigstore),
  - generate SBOMs and provenance (SLSA, `docker buildx --provenance --sbom`),
  - pull only from trusted registries,
  - automate base image updates (Renovate).
- **Runtime hardening:**
  - read-only root filesystem (`--read-only` + tmpfs for `/tmp`),
  - drop capabilities (`--cap-drop ALL`),
  - `no-new-privileges`,
  - resource limits (`--memory 512m --cpus 1`).

---

## 6. Building Android in Docker for CI

**Why:**
- reproducible builds (the same SDK, build-tools and JDK everywhere),
- self-hosted runners,
- onboarding,
- matching the exact versions that produced a release.

```dockerfile
FROM eclipse-temurin:17-jdk-jammy

ENV ANDROID_SDK_ROOT=/opt/android-sdk \
    ANDROID_HOME=/opt/android-sdk \
    PATH=$PATH:/opt/android-sdk/cmdline-tools/latest/bin:/opt/android-sdk/platform-tools

ARG CMDLINE_TOOLS_VERSION=11076708
RUN apt-get update && apt-get install -y --no-install-recommends unzip git && rm -rf /var/lib/apt/lists/* \
 && mkdir -p $ANDROID_SDK_ROOT/cmdline-tools \
 && curl -fsSLo /tmp/tools.zip https://dl.google.com/android/repository/commandlinetools-linux-${CMDLINE_TOOLS_VERSION}_latest.zip \
 && unzip -q /tmp/tools.zip -d $ANDROID_SDK_ROOT/cmdline-tools && mv $ANDROID_SDK_ROOT/cmdline-tools/cmdline-tools $ANDROID_SDK_ROOT/cmdline-tools/latest \
 && rm /tmp/tools.zip \
 && yes | sdkmanager --licenses > /dev/null \
 && sdkmanager "platform-tools" "platforms;android-36" "build-tools;36.0.0"

RUN useradd -m builder
USER builder
WORKDIR /workspace
```

```bash
docker run --rm -v "$PWD":/workspace -v gradle-cache:/home/builder/.gradle android-builder:36 \
  ./gradlew --no-daemon :app:assembleRelease :app:testDebugUnitTest
```

- Version the image (`android-builder:36-2026.12`). Rebuild when compileSdk or JDK versions change.
- **Cache Gradle** with a volume (locally) or CI caches.
- **Emulators in Docker** need KVM (`--device /dev/kvm`) on Linux hosts. That's heavy, so
  **instrumented tests often run better on Gradle Managed Devices on KVM-enabled runners or on
  Firebase Test Lab** (Phase 9, file 02).
- **Signing:** inject keystore and passwords at runtime from CI secrets (never bake them into the
  image).
- Community images exist (e.g., `mingc/android-build-box`), but building your own minimal image is
  more secure and transparent.

---

## Pitfalls

1. Single-stage images with the JDK, Gradle caches and sources (1 GB+).
2. Copying all sources before dependencies (every build re-downloads dependencies).
3. Running as root. Secrets in `ENV` or copied `.env` files.
4. Shell-form entrypoints, so there's no SIGTERM and no graceful shutdown.
5. No memory limits, or JVM heap settings that exceed the container limit (exit 137).
6. The `latest` tag in production (non-reproducible deploys).
7. Writing important data inside the container filesystem (lost on recreate).
8. Publishing dev database ports on `0.0.0.0`.
9. Never scanning or updating base images.

---

## Interview questions

1. Image vs container? How do layers and caching work?
2. How is a container different from a VM?
3. Why multi-stage builds? Walk through an optimized JVM Dockerfile.
4. Why does PID 1 matter for signals and graceful shutdown?
5. Volumes vs bind mounts? How do containers find each other in compose?
6. How do you handle secrets in images and containers?
7. How do you reduce image size and attack surface?
8. What does exit code 137 mean for a JVM container, and how do you fix it?

---

## Exercises

1. **Containerize MedicaLab.** Write the multi-stage Dockerfile and get the image **under
   200 MB** (stretch: under 120 MB with jlink or distroless). Verify that `docker stop` triggers
   graceful shutdown (in-flight requests finish).
2. **Compose stack.** Backend + Postgres (healthcheck, volume) + Valkey/Redis, with secrets as
   files. Point the Android emulator at it (`10.0.2.2`) and complete a booking end to end.
3. **Scan and fix.** Run Trivy, pick one HIGH/CRITICAL finding, fix it (base bump or dependency
   constraint), re-scan, and add a CI step that fails on new criticals.
4. **Android builder image.** Build an Android SDK image and run `assembleDebug` +
   `testDebugUnitTest` for the Pro app inside it with a Gradle cache volume. Compare the time with
   a local build.

---

## Resources (with what you'll learn there)

### Official documentation
- **Docker docs: Get started**: https://docs.docker.com/get-started/ and **Dockerfile reference**: https://docs.docker.com/reference/dockerfile/
  - Images, containers, every Dockerfile instruction, and shell vs exec form.
- **Docker: Building best practices**: https://docs.docker.com/build/building/best-practices/
  - Multi-stage builds, layer ordering, `.dockerignore`, pinning, and non-root users.
- **Docker: Cache mounts / BuildKit**: https://docs.docker.com/build/cache/optimize/
  - Cache mounts, secret mounts, and external caches for CI.
- **Compose file reference**: https://docs.docker.com/reference/compose-file/ and **Compose Watch**: https://docs.docker.com/compose/how-tos/file-watch/
  - Services, healthcheck-based `depends_on`, profiles, secrets, and live development syncing.
- **Jib**: https://github.com/GoogleContainerTools/jib and **Ktor: Docker**: https://ktor.io/docs/docker.html
  - Daemonless JVM image builds; Ktor's image tasks.
- **Distroless images**: https://github.com/GoogleContainerTools/distroless
  - Why distroless, available Java images, and debugging variants (`:debug`).
- **Trivy**: https://trivy.dev/ and **Sigstore cosign**: https://docs.sigstore.dev/
  - Vulnerability and secret scanning, SBOMs; signing and verifying images.

### Books
- **Docker Deep Dive** (Nigel Poulton, updated yearly)
  - Clear, current coverage of images, containers, networking, volumes, compose, and security.
- **Container Security** (Liz Rice, O'Reilly)
  - How namespaces and cgroups really work, image security, runtime isolation, and supply chain.

### Articles and talks (search by exact title)
- **"Docker and the PID 1 zombie reaping problem"**, Phusion blog
  - Why PID 1 is special for signals and zombie processes, and what `tini` solves.
- **"Best practices for building containers"**, Google Cloud Architecture Center
  - One app per container, signal handling, image size, tagging, and public images.
- **"Java in containers: JVM memory settings"** / **"JVM in a Container"**, articles by Microsoft
  (Java on Azure team) and Red Hat Developers
  - How the JVM detects container limits, and how to set heap percentages.
- **"Containers from Scratch"**, Liz Rice (talk, GOTO/DockerCon)
  - Building a container in about 60 lines of Go: namespaces, chroot, and cgroups demystified.

---

## Checklist

- [ ] I can explain images, layers, containers and isolation
- [ ] MedicaLab runs from a multi-stage, non-root image under 200 MB
- [ ] My compose stack runs backend + Postgres + Redis locally
- [ ] I scanned the image and fixed a vulnerability
- [ ] I built the Android app in a container

## My notes

_Write your 5-line summary here after finishing the file._
