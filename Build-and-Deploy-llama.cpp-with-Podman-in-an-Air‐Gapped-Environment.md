# 1. Overview

This procedure builds and deploys a CPU-only `llama.cpp` server container with:

- Ubuntu 24.04
- OpenBLAS acceleration
- CPU-only inference
- CPU-specific or portable compilation
- HTTP service on port `8080`
- Configurable vCPU and inference-thread allocation
- Qwen 2.5 3B Instruct Q4_K_M
- Podman-compatible OCI image packaging
- Offline transfer using `podman save` and `podman load`
- Performance validation and thread-count benchmarking

The model is expected to exist on the target server at:

```bash
$HOME/llama-cpp/models/qwen2.5-3b-instruct-q4_k_m.gguf
```

The model is not embedded in the image. It is mounted read-only from the host when the container starts. This keeps the image smaller and allows the model lifecycle to be managed independently.

The recommended baseline is:

- `GGML_NATIVE=ON` when the build and target CPUs are compatible
- `OPENBLAS_NUM_THREADS=1`
- `OMP_NUM_THREADS` aligned with the VM vCPU allocation
- `--threads` benchmarked rather than assumed
- `--threads-batch` aligned with the vCPU allocation
- `--ctx-size 2048`
- `--parallel 1`
- `--load-mode mlock`
- Compact JSON output with a low `max_tokens` value

---

# 2. Containerfile

Create a working directory on the internet-connected build server:

```bash
mkdir -p "$HOME/llama-cpp-container"
cd "$HOME/llama-cpp-container"
```

Create a file named `Containerfile`:

```dockerfile
FROM ubuntu:24.04 AS builder

ARG DEBIAN_FRONTEND=noninteractive

# Pin this to an approved llama.cpp release tag or commit SHA.
ARG LLAMA_CPP_REF=master

# Number of CPU threads used during compilation only.
# This value does not control inference threads at runtime.
ARG BUILD_THREADS=4

# ON: optimize for the CPU exposed to the build environment.
# OFF: create a more portable binary for different CPU generations.
ARG GGML_NATIVE=ON

RUN apt-get update && apt-get install -y --no-install-recommends \
        build-essential \
        cmake \
        git \
        libopenblas-dev \
        libssl-dev \
        pkg-config \
        ca-certificates \
    && rm -rf /var/lib/apt/lists/*

RUN git clone https://github.com/ggml-org/llama.cpp.git /src/llama.cpp \
    && cd /src/llama.cpp \
    && git checkout "${LLAMA_CPP_REF}"

WORKDIR /src/llama.cpp

RUN cmake -S . -B build \
        -DCMAKE_BUILD_TYPE=Release \
        -DGGML_BLAS=ON \
        -DGGML_BLAS_VENDOR=OpenBLAS \
        -DGGML_NATIVE=${GGML_NATIVE} \
        -DLLAMA_CURL=OFF \
    && cmake --build build \
        --config Release \
        --target llama-server \
        --parallel "${BUILD_THREADS}"

FROM ubuntu:24.04

ARG DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
        libopenblas0 \
        libgomp1 \
        ca-certificates \
        curl \
    && rm -rf /var/lib/apt/lists/*

COPY --from=builder /src/llama.cpp/build/bin/ /opt/llama.cpp/bin/

RUN find /opt/llama.cpp/bin \
        -maxdepth 1 \
        -type f \
        -name 'lib*.so*' \
        -exec cp -a {} /usr/local/lib/ \; \
    && ln -s /opt/llama.cpp/bin/llama-server \
        /usr/local/bin/llama-server \
    && ldconfig

RUN mkdir -p /models \
    && useradd \
        --system \
        --uid 10001 \
        --home-dir /nonexistent \
        --shell /usr/sbin/nologin \
        llama

USER 10001

EXPOSE 8080

ENTRYPOINT ["/usr/local/bin/llama-server"]
```

## CPU portability

The build argument below controls CPU-specific optimization:

```dockerfile
ARG GGML_NATIVE=ON
```

Use:

```bash
--build-arg GGML_NATIVE=ON
```

when:

- The connected build server and target server expose compatible CPU instructions
- The image is built directly on the target server
- Maximum CPU performance is required

Use:

```bash
--build-arg GGML_NATIVE=OFF
```

when:

- The image will run on different CPU generations
- CPU compatibility cannot be guaranteed
- Portability is more important than maximum performance
- A native build could produce an `illegal instruction` error on the target

Changing from 4 vCPUs to 6 or 8 vCPUs does not by itself require changing `GGML_NATIVE`. The setting depends on CPU instruction compatibility, not core count.

---

# 3. Pin the llama.cpp Version

For reproducible builds, avoid relying permanently on:

```dockerfile
ARG LLAMA_CPP_REF=master
```

Set an approved release tag or commit SHA:

```bash
export LLAMA_CPP_REF="<APPROVED_TAG_OR_COMMIT>"
```

Record the selected revision in:

- Release notes
- Deployment records
- Image metadata
- Software bill of materials
- Change-management documentation

---

# 4. Verify CPU Compatibility

Before transferring a native image, compare the build and target servers.

Run on both systems:

```bash
lscpu
```

Review key characteristics:

```bash
lscpu | grep -E \
  'Model name|CPU\(s\)|Socket|Core|Thread|Virtualization|Hypervisor|Flags'
```

Check for instruction sets such as:

```text
avx
avx2
fma
f16c
```

Where compatibility cannot be confirmed, build a portable image with:

```bash
--build-arg GGML_NATIVE=OFF
```

---

# 5. Build the Podman Image

## 5.1 Four-vCPU build server

```bash
cd "$HOME/llama-cpp-container"

podman build \
  --pull=always \
  --build-arg LLAMA_CPP_REF="${LLAMA_CPP_REF:-master}" \
  --build-arg BUILD_THREADS=4 \
  --build-arg GGML_NATIVE=ON \
  --tag llama-cpp-qwen:1.0.0-native \
  --file Containerfile \
  .
```

## 5.2 Six-vCPU build server

```bash
cd "$HOME/llama-cpp-container"

podman build \
  --pull=always \
  --build-arg LLAMA_CPP_REF="${LLAMA_CPP_REF:-master}" \
  --build-arg BUILD_THREADS=6 \
  --build-arg GGML_NATIVE=ON \
  --tag llama-cpp-qwen:1.0.0-native \
  --file Containerfile \
  .
```

## 5.3 Portable image

```bash
cd "$HOME/llama-cpp-container"

podman build \
  --pull=always \
  --build-arg LLAMA_CPP_REF="${LLAMA_CPP_REF:-master}" \
  --build-arg BUILD_THREADS=4 \
  --build-arg GGML_NATIVE=OFF \
  --tag llama-cpp-qwen:1.0.0-portable \
  --file Containerfile \
  .
```

`BUILD_THREADS` affects compilation speed only. An image built with `BUILD_THREADS=4` can still use 6 or 8 runtime inference threads.

Verify the image:

```bash
podman images
```

Inspect it:

```bash
podman image inspect localhost/llama-cpp-qwen:1.0.0-native
```

Check the llama.cpp version:

```bash
podman run --rm \
  localhost/llama-cpp-qwen:1.0.0-native \
  --version
```

Verify linked runtime libraries:

```bash
podman run --rm \
  --entrypoint /bin/bash \
  localhost/llama-cpp-qwen:1.0.0-native \
  -c '
    ldd /usr/local/bin/llama-server
    find /usr/local/lib /opt/llama.cpp/bin \
      -maxdepth 1 \
      -type f \
      -name "lib*.so*" \
      -print
  '
```

---

# 6. Prepare the Model Directory

Create the model directory:

```bash
mkdir -p "$HOME/llama-cpp/models"
```

Verify the model:

```bash
ls -lh \
  "$HOME/llama-cpp/models/qwen2.5-3b-instruct-q4_k_m.gguf"
```

Set permissions:

```bash
chmod 0644 \
  "$HOME/llama-cpp/models/qwen2.5-3b-instruct-q4_k_m.gguf"

chmod 0755 "$HOME/llama-cpp"
chmod 0755 "$HOME/llama-cpp/models"
```

Generate a model checksum:

```bash
sha256sum \
  "$HOME/llama-cpp/models/qwen2.5-3b-instruct-q4_k_m.gguf"
```

Retain the checksum in the deployment records.

---

# 7. Start the Container on a Four-vCPU VM

Use the following baseline:

```bash
podman run --detach \
  --name llama-cpp-qwen \
  --replace \
  --restart=unless-stopped \
  --publish 127.0.0.1:8080:8080 \
  --volume "$HOME/llama-cpp/models:/models:ro,Z" \
  --cpus 4 \
  --memory 8g \
  --ulimit memlock=-1:-1 \
  --env OPENBLAS_NUM_THREADS=1 \
  --env OMP_NUM_THREADS=4 \
  --security-opt no-new-privileges \
  localhost/llama-cpp-qwen:1.0.0-native \
  --model /models/qwen2.5-3b-instruct-q4_k_m.gguf \
  --host 0.0.0.0 \
  --port 8080 \
  --threads 4 \
  --threads-batch 4 \
  --ctx-size 2048 \
  --parallel 1 \
  --load-mode mlock
```

Benchmark these generation-thread values:

```text
--threads 2
--threads 3
--threads 4
```

Keep the batch value at:

```text
--threads-batch 4
```

during the initial comparison.

---

# 8. Start the Container on a Six-vCPU VM

Use the following baseline:

```bash
podman run --detach \
  --name llama-cpp-qwen \
  --replace \
  --restart=unless-stopped \
  --publish 127.0.0.1:8080:8080 \
  --volume "$HOME/llama-cpp/models:/models:ro,Z" \
  --cpus 6 \
  --memory 8g \
  --ulimit memlock=-1:-1 \
  --env OPENBLAS_NUM_THREADS=1 \
  --env OMP_NUM_THREADS=6 \
  --security-opt no-new-privileges \
  localhost/llama-cpp-qwen:1.0.0-native \
  --model /models/qwen2.5-3b-instruct-q4_k_m.gguf \
  --host 0.0.0.0 \
  --port 8080 \
  --threads 6 \
  --threads-batch 6 \
  --ctx-size 2048 \
  --parallel 1 \
  --load-mode mlock
```

Benchmark:

```text
--threads 4
--threads 5
--threads 6
```

Keep:

```text
--threads-batch 6
```

during the comparison.

---

# 9. Start the Container on an Eight-vCPU VM

Use the following baseline:

```bash
podman run --detach \
  --name llama-cpp-qwen \
  --replace \
  --restart=unless-stopped \
  --publish 127.0.0.1:8080:8080 \
  --volume "$HOME/llama-cpp/models:/models:ro,Z" \
  --cpus 8 \
  --memory 10g \
  --ulimit memlock=-1:-1 \
  --env OPENBLAS_NUM_THREADS=1 \
  --env OMP_NUM_THREADS=8 \
  --security-opt no-new-privileges \
  localhost/llama-cpp-qwen:1.0.0-native \
  --model /models/qwen2.5-3b-instruct-q4_k_m.gguf \
  --host 0.0.0.0 \
  --port 8080 \
  --threads 8 \
  --threads-batch 8 \
  --ctx-size 2048 \
  --parallel 1 \
  --load-mode mlock
```

Benchmark:

```text
--threads 4
--threads 6
--threads 8
```

Keep:

```text
--threads-batch 8
```

during the comparison.

---

# 10. CPU-Dependent Attributes

When changing the VM CPU allocation, review the following values:

| Attribute | Change required | Description |
|---|---|---|
| `BUILD_THREADS` | Optional | Controls compilation speed only |
| `GGML_NATIVE` | Normally no | Depends on CPU compatibility, not vCPU count |
| `--cpus` | Yes | Limits CPU resources assigned to the container |
| `OMP_NUM_THREADS` | Yes | Controls OpenMP thread availability |
| `OPENBLAS_NUM_THREADS` | Benchmark | Keep at `1` initially to avoid nested oversubscription |
| `--threads` | Yes, then benchmark | Controls token-generation threads |
| `--threads-batch` | Yes | Controls prompt and batch-processing threads |
| `--parallel` | Normally no | Keep at `1` on small CPU-only systems |
| `--memory` | Review | Increase when model size, context, or parallelism increases |
| `--ctx-size` | Normally no | Determined by prompt-size requirements |
| HTTP timeout | Review | Must exceed the measured inference duration |

Typical starting values:

| VM size | `--cpus` | `OMP_NUM_THREADS` | `--threads` | `--threads-batch` |
|---:|---:|---:|---:|---:|
| 4 vCPU | 4 | 4 | 4 | 4 |
| 6 vCPU | 6 | 6 | 6 | 6 |
| 8 vCPU | 8 | 8 | 8 | 8 |

The optimal `--threads` value may be lower than the vCPU count because performance depends on:

- Physical cores versus logical threads
- Simultaneous multithreading
- CPU generation
- Hypervisor scheduling
- CPU steal time
- Memory bandwidth
- NUMA topology
- Other workloads on the host

---

# 11. Configurable Start Script

Create a script directory:

```bash
mkdir -p "$HOME/llama-cpp/scripts"
```

Create:

```bash
vi "$HOME/llama-cpp/scripts/start-llama-server.sh"
```

Add:

```bash
#!/usr/bin/env bash

set -euo pipefail

CONTAINER_NAME="${CONTAINER_NAME:-llama-cpp-qwen}"
LLAMA_IMAGE="${LLAMA_IMAGE:-localhost/llama-cpp-qwen:1.0.0-native}"

LLAMA_CPU_COUNT="${LLAMA_CPU_COUNT:-4}"
LLAMA_THREADS="${LLAMA_THREADS:-${LLAMA_CPU_COUNT}}"
LLAMA_THREADS_BATCH="${LLAMA_THREADS_BATCH:-${LLAMA_CPU_COUNT}}"

LLAMA_MEMORY="${LLAMA_MEMORY:-8g}"
LLAMA_CONTEXT_SIZE="${LLAMA_CONTEXT_SIZE:-2048}"
LLAMA_PARALLEL="${LLAMA_PARALLEL:-1}"

LLAMA_HOST_PORT="${LLAMA_HOST_PORT:-8080}"
LLAMA_CONTAINER_PORT="${LLAMA_CONTAINER_PORT:-8080}"
LLAMA_BIND_ADDRESS="${LLAMA_BIND_ADDRESS:-127.0.0.1}"

OPENBLAS_THREADS="${OPENBLAS_THREADS:-1}"
OMP_THREADS="${OMP_THREADS:-${LLAMA_CPU_COUNT}}"

MODEL_DIRECTORY="${MODEL_DIRECTORY:-${HOME}/llama-cpp/models}"
MODEL_FILE="${MODEL_FILE:-qwen2.5-3b-instruct-q4_k_m.gguf}"
MODEL_PATH="${MODEL_DIRECTORY}/${MODEL_FILE}"

if [[ ! -f "${MODEL_PATH}" ]]; then
    echo "ERROR: Model file not found: ${MODEL_PATH}" >&2
    exit 1
fi

if ! [[ "${LLAMA_CPU_COUNT}" =~ ^[1-9][0-9]*$ ]]; then
    echo "ERROR: LLAMA_CPU_COUNT must be a positive integer." >&2
    exit 1
fi

if ! [[ "${LLAMA_THREADS}" =~ ^[1-9][0-9]*$ ]]; then
    echo "ERROR: LLAMA_THREADS must be a positive integer." >&2
    exit 1
fi

if ! [[ "${LLAMA_THREADS_BATCH}" =~ ^[1-9][0-9]*$ ]]; then
    echo "ERROR: LLAMA_THREADS_BATCH must be a positive integer." >&2
    exit 1
fi

if ! podman image exists "${LLAMA_IMAGE}"; then
    echo "ERROR: Container image not found: ${LLAMA_IMAGE}" >&2
    exit 1
fi

podman run --detach \
  --name "${CONTAINER_NAME}" \
  --replace \
  --restart=unless-stopped \
  --publish "${LLAMA_BIND_ADDRESS}:${LLAMA_HOST_PORT}:${LLAMA_CONTAINER_PORT}" \
  --volume "${MODEL_DIRECTORY}:/models:ro,Z" \
  --cpus "${LLAMA_CPU_COUNT}" \
  --memory "${LLAMA_MEMORY}" \
  --ulimit memlock=-1:-1 \
  --env OPENBLAS_NUM_THREADS="${OPENBLAS_THREADS}" \
  --env OMP_NUM_THREADS="${OMP_THREADS}" \
  --security-opt no-new-privileges \
  "${LLAMA_IMAGE}" \
  --model "/models/${MODEL_FILE}" \
  --host 0.0.0.0 \
  --port "${LLAMA_CONTAINER_PORT}" \
  --threads "${LLAMA_THREADS}" \
  --threads-batch "${LLAMA_THREADS_BATCH}" \
  --ctx-size "${LLAMA_CONTEXT_SIZE}" \
  --parallel "${LLAMA_PARALLEL}" \
  --load-mode mlock

echo "Container name: ${CONTAINER_NAME}"
echo "Image: ${LLAMA_IMAGE}"
echo "Endpoint: http://${LLAMA_BIND_ADDRESS}:${LLAMA_HOST_PORT}"
echo "CPU allocation: ${LLAMA_CPU_COUNT}"
echo "Generation threads: ${LLAMA_THREADS}"
echo "Batch threads: ${LLAMA_THREADS_BATCH}"
echo "Model: ${MODEL_PATH}"
```

Make it executable:

```bash
chmod 0755 "$HOME/llama-cpp/scripts/start-llama-server.sh"
```

Example for four vCPUs:

```bash
export LLAMA_CPU_COUNT=4
export LLAMA_THREADS=4
export LLAMA_THREADS_BATCH=4
export OMP_THREADS=4
export LLAMA_MEMORY=8g
export LLAMA_IMAGE="localhost/llama-cpp-qwen:1.0.0-native"

"$HOME/llama-cpp/scripts/start-llama-server.sh"
```

Example for six vCPUs:

```bash
export LLAMA_CPU_COUNT=6
export LLAMA_THREADS=6
export LLAMA_THREADS_BATCH=6
export OMP_THREADS=6
export LLAMA_MEMORY=8g
export LLAMA_IMAGE="localhost/llama-cpp-qwen:1.0.0-native"

"$HOME/llama-cpp/scripts/start-llama-server.sh"
```

---

# 12. Validate the Connected Deployment

Check the container:

```bash
podman ps --filter name=llama-cpp-qwen
```

Review logs:

```bash
podman logs --tail 200 llama-cpp-qwen
```

Follow logs:

```bash
podman logs --follow llama-cpp-qwen
```

Check the port:

```bash
podman port llama-cpp-qwen
```

Test health:

```bash
curl --fail http://127.0.0.1:8080/health
```

Test server properties:

```bash
curl --fail http://127.0.0.1:8080/props
```

---

# 13. API Test and Output Optimization

Use a compact classification response and a low output-token limit.

```bash
curl --fail \
  --request POST \
  --header "Content-Type: application/json" \
  --data '{
    "messages": [
      {
        "role": "system",
        "content": "Classify banking customer enquiries and return compact JSON only."
      },
      {
        "role": "user",
        "content": "My debit card was charged twice for the same transaction."
      }
    ],
    "temperature": 0,
    "max_tokens": 80,
    "stream": false
  }' \
  http://127.0.0.1:8080/v1/chat/completions
```

For streaming:

```bash
curl --no-buffer \
  --request POST \
  --header "Content-Type: application/json" \
  --data '{
    "messages": [
      {
        "role": "system",
        "content": "Classify banking customer enquiries and return compact JSON only."
      },
      {
        "role": "user",
        "content": "My debit card was charged twice for the same transaction."
      }
    ],
    "temperature": 0,
    "max_tokens": 80,
    "stream": true
  }' \
  http://127.0.0.1:8080/v1/chat/completions
```

Streaming improves perceived latency but does not increase the underlying token-generation rate.

Recommended response characteristics:

- JSON only
- No Markdown
- No restatement of the enquiry
- No long explanation
- `temperature: 0`
- `max_tokens: 40–80`
- Short `reason` field when required

Example:

```json
{
  "type": "Complaint",
  "department": "Cards",
  "category": "Dispute",
  "priority": "High",
  "confidence": 0.91,
  "human_review_required": false
}
```

---

# 14. Performance Benchmarking

Use the same:

- Image
- Model
- Prompt
- Customer enquiry
- Context size
- Output-token limit
- Temperature
- Parallelism
- Host workload

For each thread configuration:

1. Start or replace the container.
2. Submit one warm-up request.
3. Submit the same request at least three times.
4. Record the timing output.
5. Compare generation tokens per second.
6. Review CPU steal time, swap, and memory pressure.
7. Retain the best repeatable result.

The relevant log line resembles:

```text
eval time = 90462.89 ms / 93 tokens
972.72 ms per token
1.03 tokens per second
```

Compare:

```text
tokens per second
```

Suggested test matrix:

| VM | Test values for `--threads` | Fixed `--threads-batch` |
|---:|---|---:|
| 4 vCPU | 2, 3, 4 | 4 |
| 6 vCPU | 4, 5, 6 | 6 |
| 8 vCPU | 4, 6, 8 | 8 |

---

# 15. Monitor CPU, Memory, and Storage

Monitor container resources:

```bash
podman stats llama-cpp-qwen
```

Monitor individual CPUs:

```bash
mpstat -P ALL 1
```

Review `%steal`:

| `%steal` | Assessment |
|---:|---|
| 0–2% | Healthy |
| 2–5% | Noticeable contention |
| 5–10% | Significant contention |
| Above 10% | Serious host oversubscription |

Check CPU pressure:

```bash
cat /proc/pressure/cpu
```

Check memory and swap:

```bash
free -h
swapon --show
vmstat 1
```

The `si` and `so` values should remain zero or close to zero during inference.

Check the model filesystem:

```bash
df -T "$HOME/llama-cpp/models"

findmnt -T \
  "$HOME/llama-cpp/models/qwen2.5-3b-instruct-q4_k_m.gguf"
```

Test sequential read performance:

```bash
dd \
  if="$HOME/llama-cpp/models/qwen2.5-3b-instruct-q4_k_m.gguf" \
  of=/dev/null \
  bs=64M \
  status=progress
```

Prefer local storage over slow NFS, shared storage, or highly contended virtual disks.

---

# 16. Export the Podman Image

Create the export directory:

```bash
mkdir -p "$HOME/llama-cpp-export"
```

Save the image:

```bash
podman save \
  --format oci-archive \
  --output "$HOME/llama-cpp-export/llama-cpp-qwen-1.0.0-native.oci.tar" \
  localhost/llama-cpp-qwen:1.0.0-native
```

Generate a checksum:

```bash
cd "$HOME/llama-cpp-export"

sha256sum \
  llama-cpp-qwen-1.0.0-native.oci.tar \
  > llama-cpp-qwen-1.0.0-native.oci.tar.sha256
```

Optional compression:

```bash
gzip --keep --best \
  llama-cpp-qwen-1.0.0-native.oci.tar

sha256sum \
  llama-cpp-qwen-1.0.0-native.oci.tar.gz \
  > llama-cpp-qwen-1.0.0-native.oci.tar.gz.sha256
```

Transfer either:

```text
llama-cpp-qwen-1.0.0-native.oci.tar
llama-cpp-qwen-1.0.0-native.oci.tar.sha256
```

or:

```text
llama-cpp-qwen-1.0.0-native.oci.tar.gz
llama-cpp-qwen-1.0.0-native.oci.tar.gz.sha256
```

---

# 17. Transfer to the Air-Gapped Environment

Transfer through the approved secure-media process:

- OCI image archive
- Image SHA-256 checksum
- GGUF model file, when not already present
- Model SHA-256 checksum
- Deployment documentation
- Software bill of materials, where required
- Security-scanning report, where required
- Approved llama.cpp source revision record

Create an import directory on the air-gapped server:

```bash
mkdir -p "$HOME/llama-cpp-import"
```

---

# 18. Verify and Import the Image

For an uncompressed archive:

```bash
cd "$HOME/llama-cpp-import"

sha256sum --check \
  llama-cpp-qwen-1.0.0-native.oci.tar.sha256
```

For a compressed archive:

```bash
cd "$HOME/llama-cpp-import"

sha256sum --check \
  llama-cpp-qwen-1.0.0-native.oci.tar.gz.sha256

gunzip \
  llama-cpp-qwen-1.0.0-native.oci.tar.gz
```

Import the image:

```bash
podman load \
  --input "$HOME/llama-cpp-import/llama-cpp-qwen-1.0.0-native.oci.tar"
```

Verify:

```bash
podman images

podman image inspect \
  localhost/llama-cpp-qwen:1.0.0-native
```

No internet access is required for `podman load`.

---

# 19. Prepare the Model on the Air-Gapped Server

Create the directory:

```bash
mkdir -p "$HOME/llama-cpp/models"
```

Place the model at:

```text
$HOME/llama-cpp/models/qwen2.5-3b-instruct-q4_k_m.gguf
```

Verify:

```bash
ls -lh \
  "$HOME/llama-cpp/models/qwen2.5-3b-instruct-q4_k_m.gguf"
```

Validate its checksum:

```bash
sha256sum \
  "$HOME/llama-cpp/models/qwen2.5-3b-instruct-q4_k_m.gguf"
```

Set permissions:

```bash
chmod 0644 \
  "$HOME/llama-cpp/models/qwen2.5-3b-instruct-q4_k_m.gguf"

chmod 0755 "$HOME/llama-cpp"
chmod 0755 "$HOME/llama-cpp/models"
```

---

# 20. Start the Air-Gapped Container

For a six-vCPU target:

```bash
podman run --detach \
  --name llama-cpp-qwen \
  --replace \
  --restart=unless-stopped \
  --publish 127.0.0.1:8080:8080 \
  --volume "$HOME/llama-cpp/models:/models:ro,Z" \
  --cpus 6 \
  --memory 8g \
  --ulimit memlock=-1:-1 \
  --env OPENBLAS_NUM_THREADS=1 \
  --env OMP_NUM_THREADS=6 \
  --security-opt no-new-privileges \
  localhost/llama-cpp-qwen:1.0.0-native \
  --model /models/qwen2.5-3b-instruct-q4_k_m.gguf \
  --host 0.0.0.0 \
  --port 8080 \
  --threads 6 \
  --threads-batch 6 \
  --ctx-size 2048 \
  --parallel 1 \
  --load-mode mlock
```

For a four-vCPU target, change:

```diff
- --cpus 6
+ --cpus 4

- --env OMP_NUM_THREADS=6
+ --env OMP_NUM_THREADS=4

- --threads 6
+ --threads 4

- --threads-batch 6
+ --threads-batch 4
```

For an eight-vCPU target, change:

```diff
- --cpus 6
+ --cpus 8

- --memory 8g
+ --memory 10g

- --env OMP_NUM_THREADS=6
+ --env OMP_NUM_THREADS=8

- --threads 6
+ --threads 8

- --threads-batch 6
+ --threads-batch 8
```

Benchmark `--threads` after changing the CPU allocation.

---

# 21. Network and Security

## Local-only binding

Use:

```bash
--publish 127.0.0.1:8080:8080
```

when the Java AI Worker runs on the same host.

The worker endpoint is:

```text
http://127.0.0.1:8080/v1/chat/completions
```

## Remote internal access

Use:

```bash
--publish 8080:8080
```

only when another approved server must connect.

For remote access, use:

- Internal reverse proxy
- IBM ACE
- Internal API gateway
- TLS or mutual TLS
- Source-restricted firewall rules
- Service authentication
- Network segmentation

The server may warn when CORS allows all origins and no API key is configured. Do not expose the service broadly without compensating controls.

---

# 22. SELinux

The model mount uses:

```bash
--volume "$HOME/llama-cpp/models:/models:ro,Z"
```

- `ro`: read-only
- `Z`: private SELinux label
- `z`: shared SELinux label for use by multiple containers

Do not disable SELinux to resolve volume-access problems.

---

# 23. Request Timeout

CPU-only inference may require a long HTTP timeout.

The Java AI Worker should configure:

- Connection timeout
- Read timeout
- Overall inference timeout
- Cancellation handling
- Retry policy
- IBM MQ processing timeout
- Dead-letter handling

For a slow four-vCPU baseline, an initial read timeout may need to be:

```text
180 seconds
```

The final value should be based on:

```text
prompt-processing time
+ output-token generation time
+ operational safety margin
```

Avoid retrying while the original inference request is still active.

---

# 24. Container Management

View the container:

```bash
podman ps --all \
  --filter name=llama-cpp-qwen
```

Stop:

```bash
podman stop llama-cpp-qwen
```

Start:

```bash
podman start llama-cpp-qwen
```

Restart:

```bash
podman restart llama-cpp-qwen
```

Review logs:

```bash
podman logs --tail 200 llama-cpp-qwen
```

Remove the container:

```bash
podman stop llama-cpp-qwen
podman rm llama-cpp-qwen
```

Remove the image:

```bash
podman rmi \
  localhost/llama-cpp-qwen:1.0.0-native
```

---

# 25. Firewall

No firewall change is required for:

```bash
--publish 127.0.0.1:8080:8080
```

When the service is published on all interfaces:

```bash
--publish 8080:8080
```

a firewall rule may be required.

A broad example is:

```bash
sudo firewall-cmd \
  --permanent \
  --add-port=8080/tcp

sudo firewall-cmd --reload
```

Prefer source-restricted rules rather than opening port `8080` broadly.

---

# 26. Operational Recommendations

- Pin the llama.cpp source revision.
- Verify CPU compatibility before using a native image.
- Retain a portable image as a fallback.
- Keep the model outside the container image.
- Mount the model read-only.
- Bind the server to `127.0.0.1` where possible.
- Keep `OPENBLAS_NUM_THREADS=1` initially.
- Align `OMP_NUM_THREADS` with the assigned vCPUs.
- Benchmark `--threads` rather than assuming the highest value is fastest.
- Keep `--parallel 1` on small CPU-only VMs.
- Use `--ctx-size 2048` unless the prompt requires more.
- Use `--load-mode mlock` with Podman `--ulimit memlock=-1:-1` when the host permits memory locking.
- Keep generated JSON compact.
- Use `temperature: 0`.
- Limit `max_tokens`.
- Configure a timeout based on measured performance.
- Monitor CPU steal time, swap, and storage latency.
- Retain OCI image and model checksums.
- Scale horizontally for higher throughput rather than increasing concurrency on a small VM.
