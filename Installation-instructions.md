<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Build and Deploy llama.cpp with Podman in an Air-Gapped Environment</h1><h2>1. Overview</h2><p>This procedure builds a CPU-only llama.cpp server container with:</p><ul><li><p>Ubuntu 24.04</p></li><li><p>OpenBLAS acceleration</p></li><li><p>CPU-only inference</p></li><li><p>HTTP server on port <code inline="">8080</code></p></li><li><p>Six CPU threads</p></li><li><p>Qwen 2.5 3B Instruct GGUF model</p></li><li><p>Podman-compatible image packaging</p></li><li><p>Offline transfer using <code inline="">podman save</code> and <code inline="">podman load</code></p></li></ul><p>The model is expected to exist on the air-gapped server at:</p><pre><code class="language-bash">$HOME/llama-cpp/models/qwen2.5-3b-instruct-q4_k_m.gguf
</code></pre>
<p> Download from: <a href="https://huggingface.co/Qwen/Qwen2.5-3B-Instruct-GGUF">  https://huggingface.co/Qwen/Qwen2.5-3B-Instruct-GGUF </a>
<p>The model is not embedded in the image. It is mounted from the host when the container starts. This keeps the container image smaller and allows the model to be replaced independently.</p><hr><h1>2. Corrected Containerfile</h1><p>Create a working directory on the internet-connected build server:</p><pre><code class="language-bash">mkdir -p "$HOME/llama-cpp-container"
cd "$HOME/llama-cpp-container"
</code></pre><p>Create a file named <code inline="">Containerfile</code>:</p><pre><code class="language-dockerfile">FROM ubuntu:24.04 AS builder

ARG DEBIAN_FRONTEND=noninteractive
ARG LLAMA_CPP_REF=master

RUN apt-get update &amp;&amp; apt-get install -y --no-install-recommends \
        build-essential \
        cmake \
        git \
        libopenblas-dev \
        libssl-dev \
        pkg-config \
        ca-certificates \
    &amp;&amp; rm -rf /var/lib/apt/lists/*

RUN git clone https://github.com/ggml-org/llama.cpp.git /src/llama.cpp \
    &amp;&amp; cd /src/llama.cpp \
    &amp;&amp; git checkout "${LLAMA_CPP_REF}"

WORKDIR /src/llama.cpp

RUN cmake -S . -B build \
        -DCMAKE_BUILD_TYPE=Release \
        -DGGML_BLAS=ON \
        -DGGML_BLAS_VENDOR=OpenBLAS \
        -DGGML_NATIVE=OFF \
        -DLLAMA_CURL=OFF \
    &amp;&amp; cmake --build build \
        --config Release \
        --target llama-server \
        --parallel 6

FROM ubuntu:24.04

ARG DEBIAN_FRONTEND=noninteractive

RUN apt-get update &amp;&amp; apt-get install -y --no-install-recommends \
        libopenblas0 \
        libgomp1 \
        ca-certificates \
    &amp;&amp; rm -rf /var/lib/apt/lists/*

COPY --from=builder /src/llama.cpp/build/bin/ /opt/llama.cpp/bin/

RUN find /opt/llama.cpp/bin -maxdepth 1 -type f -name 'lib*.so*' \
        -exec cp -a {} /usr/local/lib/ \; \
    &amp;&amp; ln -s /opt/llama.cpp/bin/llama-server /usr/local/bin/llama-server \
    &amp;&amp; ldconfig

RUN mkdir -p /models \
    &amp;&amp; useradd --system \
        --uid 10001 \
        --home-dir /nonexistent \
        --shell /usr/sbin/nologin \
        llama

USER 10001

EXPOSE 8080

ENTRYPOINT ["/usr/local/bin/llama-server"]
</code></pre><h2>Portability note</h2><p>The corrected Containerfile uses:</p><pre><code class="language-dockerfile">-DGGML_NATIVE=OFF
</code></pre><p>This produces a more portable CPU build.</p><p>Use <code inline="">-DGGML_NATIVE=ON</code> only when:</p><ul><li><p>The connected build server and air-gapped server use compatible processors.</p></li><li><p>The image will not be moved to machines with older CPU instruction sets.</p></li><li><p>Maximum CPU-specific optimization is more important than portability.</p></li></ul><hr><h1>3. Pin the llama.cpp Version</h1><p>For a repeatable production build, do not permanently use:</p><pre><code class="language-dockerfile">ARG LLAMA_CPP_REF=master
</code></pre><p>Use an approved llama.cpp release tag or commit SHA instead.</p><p>For example:</p><pre><code class="language-bash">export LLAMA_CPP_REF="&lt;APPROVED_TAG_OR_COMMIT&gt;"
</code></pre><p>The exact source revision should be recorded in:</p><ul><li><p>The image tag</p></li><li><p>The release notes</p></li><li><p>The software bill of materials</p></li><li><p>The deployment documentation</p></li></ul><hr><h1>4. Build the Podman Image</h1><p>Run the following command on the internet-connected build server:</p><pre><code class="language-bash">cd "$HOME/llama-cpp-container"

podman build \
  --pull=always \
  --build-arg LLAMA_CPP_REF="${LLAMA_CPP_REF:-master}" \
  --tag llama-cpp-qwen:1.0.0 \
  --file Containerfile \
  .
</code></pre><p>Verify that the image was created:</p><pre><code class="language-bash">podman images
</code></pre><p>Expected image name:</p><pre><code class="language-text">localhost/llama-cpp-qwen:1.0.0
</code></pre><p>Inspect the image:</p><pre><code class="language-bash">podman image inspect localhost/llama-cpp-qwen:1.0.0
</code></pre><hr><h1>5. Test the Image on the Connected Server</h1><h2>5.1 Prepare the model directory</h2><pre><code class="language-bash">mkdir -p "$HOME/llama-cpp/models"
</code></pre><p>Verify that the model exists:</p><pre><code class="language-bash">ls -lh \
  "$HOME/llama-cpp/models/qwen2.5-3b-instruct-q4_k_m.gguf"
</code></pre><h2>5.2 Start the test container</h2><pre><code class="language-bash">podman run --detach \
  --name llama-cpp-qwen \
  --publish 8080:8080 \
  --volume "$HOME/llama-cpp/models:/models:ro,Z" \
  --cpus 6 \
  --memory 8g \
  localhost/llama-cpp-qwen:1.0.0 \
  --model /models/qwen2.5-3b-instruct-q4_k_m.gguf \
  --host 0.0.0.0 \
  --port 8080 \
  --threads 6 \
  --threads-batch 6 \
  --ctx-size 4096 \
  --parallel 1
</code></pre><h3>Parameter explanation</h3>
Parameter | Purpose
-- | --
--detach | Runs the container in the background
--name | Assigns a stable container name
--publish 8080:8080 | Maps host port 8080 to the llama.cpp server
--volume ...:/models:ro,Z | Mounts the host model directory read-only and applies a private SELinux label
--cpus 6 | Limits the container to six CPU cores
--memory 8g | Places an 8 GB memory limit on the container
--model | Selects the GGUF model file
--host 0.0.0.0 | Makes the server listen on all container interfaces
--port 8080 | Runs llama-server on port 8080
--threads 6 | Uses six CPU threads for token generation
--threads-batch 6 | Uses six threads for prompt and batch processing
--ctx-size 4096 | Configures a 4,096-token context window
--parallel 1 | Processes one inference sequence concurrently

<p>The official llama.cpp server documentation follows the same basic model: mount a model directory, publish port 8080, select the model with <code inline="">-m</code> or <code inline="">--model</code>, and bind the server to <code inline="">0.0.0.0</code>.</p><h2>5.3 Review startup logs</h2><pre><code class="language-bash">podman logs --follow llama-cpp-qwen
</code></pre><p>Look for messages confirming:</p><ul><li><p>The GGUF model was loaded.</p></li><li><p>OpenBLAS was initialized.</p></li><li><p>The HTTP server is listening on port 8080.</p></li><li><p>No shared-library loading errors occurred.</p></li></ul><p>Press <code inline="">Ctrl+C</code> to stop following the logs. This does not stop the container.</p><h2>5.4 Check container status</h2><pre><code class="language-bash">podman ps --filter name=llama-cpp-qwen
</code></pre><h2>5.5 Test the health endpoint</h2><p>From the Podman host:</p><pre><code class="language-bash">curl --fail http://127.0.0.1:8080/health
</code></pre><p>A successful response should indicate that the model server is ready.</p><h2>5.6 Test the OpenAI-compatible API</h2><pre><code class="language-bash">curl --fail \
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
</code></pre><h2>5.7 Stop and remove the test container</h2><pre><code class="language-bash">podman stop llama-cpp-qwen
podman rm llama-cpp-qwen
</code></pre><p>The image remains available after the container is removed.</p><hr><h1>6. Export the Podman Image</h1><h2>6.1 Create an export directory</h2><pre><code class="language-bash">mkdir -p "$HOME/llama-cpp-export"
</code></pre><h2>6.2 Save the image as an OCI archive</h2><pre><code class="language-bash">podman save \
  --format oci-archive \
  --output "$HOME/llama-cpp-export/llama-cpp-qwen-1.0.0.oci.tar" \
  localhost/llama-cpp-qwen:1.0.0
</code></pre><p>Verify the archive:</p><pre><code class="language-bash">ls -lh "$HOME/llama-cpp-export/llama-cpp-qwen-1.0.0.oci.tar"
</code></pre><h2>6.3 Generate a SHA-256 checksum</h2><pre><code class="language-bash">cd "$HOME/llama-cpp-export"

sha256sum llama-cpp-qwen-1.0.0.oci.tar \
  &gt; llama-cpp-qwen-1.0.0.oci.tar.sha256
</code></pre><p>Review the checksum:</p><pre><code class="language-bash">cat llama-cpp-qwen-1.0.0.oci.tar.sha256
</code></pre><h2>6.4 Optional: compress the archive</h2><p>OCI archives are TAR files and may be large. Compress the archive for transfer:</p><pre><code class="language-bash">gzip --keep --best llama-cpp-qwen-1.0.0.oci.tar
</code></pre><p>Generate a checksum for the compressed file:</p><pre><code class="language-bash">sha256sum llama-cpp-qwen-1.0.0.oci.tar.gz \
  &gt; llama-cpp-qwen-1.0.0.oci.tar.gz.sha256
</code></pre><p>Transfer either:</p><pre><code class="language-text">llama-cpp-qwen-1.0.0.oci.tar
llama-cpp-qwen-1.0.0.oci.tar.sha256
</code></pre><p>or:</p><pre><code class="language-text">llama-cpp-qwen-1.0.0.oci.tar.gz
llama-cpp-qwen-1.0.0.oci.tar.gz.sha256
</code></pre><p>Do not transfer both formats unless required.</p><hr><h1>7. Transfer Files to the Air-Gapped Environment</h1><p>Transfer the following through the organization’s approved secure media process:</p><ol><li><p>Podman image archive</p></li><li><p>SHA-256 checksum file</p></li><li><p>Approved GGUF model file, when it is not already present</p></li><li><p>Deployment instructions</p></li><li><p>Software bill of materials, when required</p></li><li><p>Security or malware scan report, when required</p></li></ol><p>The required model file is:</p><pre><code class="language-text">qwen2.5-3b-instruct-q4_k_m.gguf
</code></pre><p>On the air-gapped server, place the transferred files in a staging directory:</p><pre><code class="language-bash">mkdir -p "$HOME/llama-cpp-import"
</code></pre><p>Example expected content:</p><pre><code class="language-text">$HOME/llama-cpp-import/
├── llama-cpp-qwen-1.0.0.oci.tar
└── llama-cpp-qwen-1.0.0.oci.tar.sha256
</code></pre><hr><h1>8. Verify the Archive on the Air-Gapped Server</h1><p>Change to the import directory:</p><pre><code class="language-bash">cd "$HOME/llama-cpp-import"
</code></pre><p>Verify the checksum:</p><pre><code class="language-bash">sha256sum --check llama-cpp-qwen-1.0.0.oci.tar.sha256
</code></pre><p>Expected result:</p><pre><code class="language-text">llama-cpp-qwen-1.0.0.oci.tar: OK
</code></pre><p>Do not import the image if checksum validation fails.</p><p>For a compressed archive, use:</p><pre><code class="language-bash">sha256sum --check llama-cpp-qwen-1.0.0.oci.tar.gz.sha256
gunzip llama-cpp-qwen-1.0.0.oci.tar.gz
</code></pre><hr><h1>9. Import the Image into Podman</h1><p>Load the OCI archive:</p><pre><code class="language-bash">podman load \
  --input "$HOME/llama-cpp-import/llama-cpp-qwen-1.0.0.oci.tar"
</code></pre><p>Verify the imported image:</p><pre><code class="language-bash">podman images
</code></pre><p>The expected image should resemble:</p><pre><code class="language-text">localhost/llama-cpp-qwen   1.0.0
</code></pre><p>Inspect it:</p><pre><code class="language-bash">podman image inspect localhost/llama-cpp-qwen:1.0.0
</code></pre><p>No internet connection is required for <code inline="">podman load</code>.</p><hr><h1>10. Prepare the Model on the Air-Gapped Server</h1><p>Create the model directory:</p><pre><code class="language-bash">mkdir -p "$HOME/llama-cpp/models"
</code></pre><p>Place the model at:</p><pre><code class="language-text">$HOME/llama-cpp/models/qwen2.5-3b-instruct-q4_k_m.gguf
</code></pre><p>Verify it:</p><pre><code class="language-bash">ls -lh \
  "$HOME/llama-cpp/models/qwen2.5-3b-instruct-q4_k_m.gguf"
</code></pre><p>Generate or validate its checksum according to the organization’s model-governance procedure:</p><pre><code class="language-bash">sha256sum \
  "$HOME/llama-cpp/models/qwen2.5-3b-instruct-q4_k_m.gguf"
</code></pre><p>Make the model readable by the container process:</p><pre><code class="language-bash">chmod 0644 \
  "$HOME/llama-cpp/models/qwen2.5-3b-instruct-q4_k_m.gguf"
</code></pre><p>Allow directory traversal:</p><pre><code class="language-bash">chmod 0755 "$HOME/llama-cpp"
chmod 0755 "$HOME/llama-cpp/models"
</code></pre><hr><h1>11. Start the Container on the Air-Gapped Server</h1><h2>Recommended six-vCPU command</h2><pre><code class="language-bash">podman run --detach \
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
</code></pre><h2>More restrictive local-only port binding</h2><p>When only software on the same server needs to access llama.cpp, bind the port to loopback:</p><pre><code class="language-bash">podman run --detach \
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
</code></pre><p>The loopback-bound option is preferred when the Java AI Worker is running on the same server.</p><hr><h1>12. RHEL 9 and SELinux Considerations</h1><p>The volume specification uses:</p><pre><code class="language-bash">:ro,Z
</code></pre><p>Its meaning is:</p><ul><li><p><code inline="">ro</code>: mount the model directory read-only.</p></li><li><p><code inline="">Z</code>: apply a private SELinux label for this container.</p></li></ul><p>Example:</p><pre><code class="language-bash">--volume "$HOME/llama-cpp/models:/models:ro,Z"
</code></pre><p>Do not manually disable SELinux to resolve volume-access issues.</p><p>If several containers must share the same model directory, use lowercase <code inline="">z</code> instead:</p><pre><code class="language-bash">--volume "$HOME/llama-cpp/models:/models:ro,z"
</code></pre><p>Use <code inline="">Z</code> for a private mount and <code inline="">z</code> for a shared mount.</p><hr><h1>13. Validate the Air-Gapped Deployment</h1><h2>Check container status</h2><pre><code class="language-bash">podman ps --filter name=llama-cpp-qwen
</code></pre><h2>Review logs</h2><pre><code class="language-bash">podman logs --tail 200 llama-cpp-qwen
</code></pre><p>Follow logs continuously:</p><pre><code class="language-bash">podman logs --follow llama-cpp-qwen
</code></pre><h2>Check the published port</h2><pre><code class="language-bash">podman port llama-cpp-qwen
</code></pre><p>Expected output:</p><pre><code class="language-text">8080/tcp -&gt; 0.0.0.0:8080
</code></pre><p>or, for a local-only binding:</p><pre><code class="language-text">8080/tcp -&gt; 127.0.0.1:8080
</code></pre><h2>Test health</h2><pre><code class="language-bash">curl --fail http://127.0.0.1:8080/health
</code></pre><h2>Test model metadata</h2><pre><code class="language-bash">curl --fail http://127.0.0.1:8080/props
</code></pre><h2>Test completion</h2><pre><code class="language-bash">curl --fail \
  --request POST \
  --header "Content-Type: application/json" \
  --data '{
    "messages": [
      {
        "role": "system",
        "content": "Classify banking customer enquiries."
      },
      {
        "role": "user",
        "content": "My mobile banking password is not working."
      }
    ],
    "temperature": 0.1,
    "max_tokens": 128
  }' \
  http://127.0.0.1:8080/v1/chat/completions
</code></pre><hr><h1>14. Container Management Commands</h1><h2>View the container</h2><pre><code class="language-bash">podman ps --all --filter name=llama-cpp-qwen
</code></pre><h2>Stop the container</h2><pre><code class="language-bash">podman stop llama-cpp-qwen
</code></pre><h2>Start an existing stopped container</h2><pre><code class="language-bash">podman start llama-cpp-qwen
</code></pre><h2>Restart the container</h2><pre><code class="language-bash">podman restart llama-cpp-qwen
</code></pre><h2>View logs</h2><pre><code class="language-bash">podman logs --tail 200 llama-cpp-qwen
</code></pre><h2>Remove the container</h2><pre><code class="language-bash">podman stop llama-cpp-qwen
podman rm llama-cpp-qwen
</code></pre><h2>Remove the image</h2><pre><code class="language-bash">podman rmi localhost/llama-cpp-qwen:1.0.0
</code></pre><hr><h1>15. Firewall Configuration</h1><p>When another server must access port 8080 and the host uses <code inline="">firewalld</code>, permit the port only from approved network zones or source addresses.</p><p>A broad port opening would be:</p><pre><code class="language-bash">sudo firewall-cmd \
  --permanent \
  --add-port=8080/tcp

sudo firewall-cmd --reload
</code></pre><p>For a banking environment, a source-restricted firewall rule or an internal reverse proxy with TLS is preferable to exposing port 8080 broadly.</p><p>Do not add a firewall rule when using:</p><pre><code class="language-bash">--publish 127.0.0.1:8080:8080
</code></pre><p>because that configuration is intentionally local-only.</p><hr><h1>16. Optional OpenBLAS Thread Environment</h1><p>The llama.cpp thread settings normally provide the primary inference controls. OpenBLAS thread behaviour can additionally be constrained with environment variables:</p><pre><code class="language-bash">--env OPENBLAS_NUM_THREADS=6 \
--env OMP_NUM_THREADS=6
</code></pre><p>Example:</p><pre><code class="language-bash">podman run --detach \
  --name llama-cpp-qwen \
  --replace \
  --restart=unless-stopped \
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
</code></pre><p>Monitor actual CPU consumption before retaining these environment variables. Excessive nested threading can reduce performance rather than improve it.</p><hr><h1>17. Recommended Production Command</h1><p>For a six-vCPU server where the Java AI Worker accesses llama.cpp locally:</p><pre><code class="language-bash">podman run --detach \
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
</code></pre><p>The Java AI Worker can then use:</p><pre><code class="language-text">http://127.0.0.1:8080/v1/chat/completions
</code></pre><hr><h1>18. Important Operational Notes</h1><ul><li><p>Do not include the GGUF model in the container image unless immutable image packaging is an explicit requirement.</p></li><li><p>Pin the llama.cpp source revision before production deployment.</p></li><li><p>Retain the container image checksum and model checksum.</p></li><li><p>Build with <code inline="">GGML_NATIVE=OFF</code> when the target CPU may differ from the build server.</p></li><li><p>Use a read-only model mount.</p></li><li><p>Bind to <code inline="">127.0.0.1</code> when only local applications need inference access.</p></li><li><p>Place TLS termination in IBM ACE, an internal reverse proxy, or another approved gateway if remote network access is required.</p></li><li><p>Do not expose llama.cpp directly to external or untrusted networks.</p></li><li><p>Run load tests before increasing <code inline="">--parallel</code>.</p></li><li><p>A value of <code inline="">--parallel 1</code> is appropriate for a six-vCPU baseline where predictable latency is more important than concurrent throughput.</p></li><li><p>Increasing <code inline="">--ctx-size</code> raises memory usage and prompt-processing time.</p></li><li><p>Keep the image archive available for disaster recovery and server rebuilds.</p></li></ul></body></html><!--EndFragment-->
</body>
</html>