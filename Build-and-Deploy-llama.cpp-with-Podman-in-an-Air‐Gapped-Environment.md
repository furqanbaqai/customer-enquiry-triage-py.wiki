# 1. Overview

This procedure builds a CPU-only llama.cpp server container with:

* Ubuntu 24.04
* OpenBLAS acceleration
* CPU-only inference
* HTTP server on port `8080`
* Six CPU threads
* Qwen 2.5 3B Instruct GGUF model
* Podman-compatible image packaging
* Offline transfer using `podman save` and `podman load`

The model is expected to exist on the air-gapped server at:

```bash
$HOME/llama-cpp/models/qwen2.5-3b-instruct-q4_k_m.gguf
```

The model is not embedded in the image. It is mounted from the host when the container starts. This keeps the container image smaller and allows the model to be replaced independently.

---

# 2. Containerfile

Create a working directory on the internet-connected build server:

```bash
mkdir -p "$HOME/llama-cpp-container" && \
cd "$HOME/llama-cpp-container"
```

Create a file named `Containerfile`:

```dockerfile
FROM ubuntu:24.04 AS builder

ARG DEBIAN_FRONTEND=noninteractive

# Pin this to an approved release tag or commit for production builds.
ARG LLAMA_CPP_REF=master

# Externalized build parallelism (CPU threads used during compilation)
# Default changed from 6 → 4 for safer portability across build hosts
ARG BUILD_THREADS=4

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    cmake \
    git \
    libopenblas-dev \
    libssl-dev \
    pkg-config \
    ca-certificates && \
    rm -rf /var/lib/apt/lists/*

RUN git clone https://github.com/ggml-org/llama.cpp.git /src/llama.cpp && \
    cd /src/llama.cpp && \
    git checkout "${LLAMA_CPP_REF}"

WORKDIR /src/llama.cpp

RUN cmake -S . -B build \
    -DCMAKE_BUILD_TYPE=Release \
    -DGGML_BLAS=ON \
    -DGGML_BLAS_VENDOR=OpenBLAS \
    -DGGML_NATIVE=OFF \
    -DLLAMA_CURL=OFF && \
    cmake --build build \
    --config Release \
    --target llama-server \
    --parallel ${BUILD_THREADS}

FROM ubuntu:24.04

ARG DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
    libopenblas0 \
    libgomp1 \
    ca-certificates && \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /src/llama.cpp/build/bin/ /opt/llama.cpp/bin/

RUN find /opt/llama.cpp/bin -maxdepth 1 -type f -name 'lib*.so*' \
    -exec cp -a {} /usr/local/lib/ \; && \
    ln -s /opt/llama.cpp/bin/llama-server /usr/local/bin/llama-server && \
    ldconfig

RUN mkdir -p /models && \
    useradd --system \
    --uid 10001 \
    --home-dir /nonexistent \
    --shell /usr/sbin/nologin \
    llama

USER 10001

EXPOSE 8080

ENTRYPOINT ["/usr/local/bin/llama-server"]

```

## Portability note

The corrected Containerfile uses:

```dockerfile
-DGGML_NATIVE=OFF
```

This produces a more portable CPU build.

Use `-DGGML_NATIVE=ON` only when:

* The build and target CPUs are compatible
* The image will not be moved to older instruction sets
* Maximum CPU optimization is required

---

# 3. Pin the llama.cpp Version

For reproducible builds, avoid:

```dockerfile
ARG LLAMA_CPP_REF=master
```

Instead set:

```bash
export LLAMA_CPP_REF="<APPROVED_TAG_OR_COMMIT>"
```

---

# 4. Build the Podman Image

Run on the internet-connected build server:

```bash
cd "$HOME/llama-cpp-container" && \
podman build \
  --pull=always \
  --build-arg LLAMA_CPP_REF="${LLAMA_CPP_REF:-master}" \
  --tag llama-cpp-qwen:1.0.0 \
  --file Containerfile \
  .
```

Verify:

```bash
podman images
```

Inspect:

```bash
podman image inspect localhost/llama-cpp-qwen:1.0.0
```

---

# 5. Test the Image on the Connected Server

## 5.1 Prepare model directory

```bash
mkdir -p "$HOME/llama-cpp/models"
```

Verify model:

```bash
ls -lh "$HOME/llama-cpp/models/qwen2.5-3b-instruct-q4_k_m.gguf"
```

---

## 5.2 Start test container

```bash
podman run --detach \
  --name llama-cpp-qwen \
  --replace \
  --restart=unless-stopped \
  --publish 127.0.0.1:8080:8080 \
  --volume "$HOME/llama-cpp/models:/models:ro,Z" \
  --cpus 6 \
  --memory 8g \
  --security-opt no-new-privileges \
  localhost/llama-cpp-qwen:1.0.0 \
  --model /models/qwen2.5-3b-instruct-q4_k_m.gguf \
  --host 0.0.0.0 \
  --port 8080 \
  --threads 4 \
  --threads-batch 4 \
  --ctx-size 4096 \
  --parallel 1
```

---

## 5.3 Logs

```bash
podman logs --follow llama-cpp-qwen
```

---

## 5.4 Status

```bash
podman ps --filter name=llama-cpp-qwen
```

---

## 5.5 Health check

```bash
curl --fail http://127.0.0.1:8080/health
```

---

## 5.6 API test

```bash
curl --fail \
  --request POST \
  --header "Content-Type: application/json" \
  --data '{
    "model": "qwen2.5-3b-instruct-q4_k_m.gguf",
    "messages": [
      {
        "role": "system",
        "content": "You are a concise banking customer enquiry triage assistant."
      },
      {
        "role": "user",
        "content": "My debit card was charged twice for the same transaction."
      }
    ],
    "temperature": 0.1,
    "max_tokens": 200
  }' \
  http://127.0.0.1:8080/v1/chat/completions
```

---

## 5.7 Cleanup

```bash
podman stop llama-cpp-qwen && \
podman rm llama-cpp-qwen
```

---

# 6. Export the Podman Image

## 6.1 Export directory

```bash
mkdir -p "$HOME/llama-cpp-export"
```

---

## 6.2 Save image

```bash
podman save \
  --format oci-archive \
  --output "$HOME/llama-cpp-export/llama-cpp-qwen-1.0.0.oci.tar" \
  localhost/llama-cpp-qwen:1.0.0
```

---

## 6.3 Checksum

```bash
cd "$HOME/llama-cpp-export" && \
sha256sum llama-cpp-qwen-1.0.0.oci.tar \
  > llama-cpp-qwen-1.0.0.oci.tar.sha256
```

---

## 6.4 Optional compression

```bash
gzip --keep --best llama-cpp-qwen-1.0.0.oci.tar
```

```bash
sha256sum llama-cpp-qwen-1.0.0.oci.tar.gz \
  > llama-cpp-qwen-1.0.0.oci.tar.gz.sha256
```

---

# 7. Transfer to Air-Gapped Environment

Transfer:

* OCI image archive
* SHA256 checksum
* GGUF model file
* Documentation artifacts

Create staging directory:

```bash
mkdir -p "$HOME/llama-cpp-import"
```

---

# 8. Verify Archive

```bash
cd "$HOME/llama-cpp-import" && \
sha256sum --check llama-cpp-qwen-1.0.0.oci.tar.sha256
```

---

# 9. Import Image

```bash
podman load \
  --input "$HOME/llama-cpp-import/llama-cpp-qwen-1.0.0.oci.tar"
```

Verify:

```bash
podman images
```

---

# 10. Prepare Model

```bash
mkdir -p "$HOME/llama-cpp/models"
```

Verify:

```bash
ls -lh "$HOME/llama-cpp/models/qwen2.5-3b-instruct-q4_k_m.gguf"
```

Set permissions:

```bash
chmod 0644 "$HOME/llama-cpp/models/qwen2.5-3b-instruct-q4_k_m.gguf"
```

```bash
chmod 0755 "$HOME/llama-cpp" "$HOME/llama-cpp/models"
```

---

# 11. Start Container (Air-Gapped)

## Standard deployment

```bash
podman run --detach \
  --name llama-cpp-qwen \
  --replace \
  --restart=unless-stopped \
  --publish 8080:8080 \
  --volume "$HOME/llama-cpp/models:/models:ro,Z" \
  --cpus 6 \
  --memory 8g \
  --security-opt no-new-privileges \
  localhost/llama-cpp-qwen:1.0.0 \
  --model /models/qwen2.5-3b-instruct-q4_k_m.gguf \
  --host 0.0.0.0 \
  --port 8080 \
  --threads 6 \
  --threads-batch 6 \
  --ctx-size 4096 \
  --parallel 1
```

---

## Local-only binding

```bash
podman run --detach \
  --name llama-cpp-qwen \
  --replace \
  --restart=unless-stopped \
  --publish 127.0.0.1:8080:8080 \
  --volume "$HOME/llama-cpp/models:/models:ro,Z" \
  --cpus 6 \
  --memory 8g \
  --security-opt no-new-privileges \
  localhost/llama-cpp-qwen:1.0.0 \
  --model /models/qwen2.5-3b-instruct-q4_k_m.gguf \
  --host 0.0.0.0 \
  --port 8080 \
  --threads 6 \
  --threads-batch 6 \
  --ctx-size 4096 \
  --parallel 1
```

---

# 12. SELinux Notes

```bash
--volume "$HOME/llama-cpp/models:/models:ro,Z"
```

* `ro` = read-only
* `Z` = private SELinux label
* `z` = shared label

---

# 13. Validation

```bash
podman ps --filter name=llama-cpp-qwen
```

```bash
podman logs --tail 200 llama-cpp-qwen
```

```bash
podman port llama-cpp-qwen
```

```bash
curl --fail http://127.0.0.1:8080/health
```

```bash
curl --fail http://127.0.0.1:8080/props
```

---

# 14. Management

```bash
podman stop llama-cpp-qwen
podman start llama-cpp-qwen
podman restart llama-cpp-qwen
podman rm llama-cpp-qwen
podman rmi localhost/llama-cpp-qwen:1.0.0
```

---

# 15. Firewall

```bash
sudo firewall-cmd \
  --permanent \
  --add-port=8080/tcp && \
sudo firewall-cmd --reload
```

---

# 16. OpenBLAS Threads

```bash
--env OPENBLAS_NUM_THREADS=6 \
--env OMP_NUM_THREADS=6
```

Example:

```bash
podman run --detach \
  --name llama-cpp-qwen \
  --publish 127.0.0.1:8080:8080 \
  --volume "$HOME/llama-cpp/models:/models:ro,Z" \
  --cpus 6 \
  --memory 8g \
  --env OPENBLAS_NUM_THREADS=6 \
  --env OMP_NUM_THREADS=6 \
  --security-opt no-new-privileges \
  localhost/llama-cpp-qwen:1.0.0 \
  --model /models/qwen2.5-3b-instruct-q4_k_m.gguf \
  --host 0.0.0.0 \
  --port 8080 \
  --threads 6 \
  --threads-batch 6 \
  --ctx-size 4096 \
  --parallel 1
```

---

# 17. Production Command

```bash
podman run --detach \
  --name llama-cpp-qwen \
  --replace \
  --restart=unless-stopped \
  --publish 127.0.0.1:8080:8080 \
  --volume "$HOME/llama-cpp/models:/models:ro,Z" \
  --cpus 6 \
  --memory 8g \
  --security-opt no-new-privileges \
  localhost/llama-cpp-qwen:1.0.0 \
  --model /models/qwen2.5-3b-instruct-q4_k_m.gguf \
  --host 0.0.0.0 \
  --port 8080 \
  --threads 6 \
  --threads-batch 6 \
  --ctx-size 4096 \
  --parallel 1
```

---

# 18. Operational Notes

* Do not embed the model in the image
* Pin llama.cpp version
* Use read-only mounts
* Prefer localhost binding
* Avoid exposing port 8080 externally
* Monitor CPU and memory before tuning parallelism
* Keep archives and checksums for recovery
