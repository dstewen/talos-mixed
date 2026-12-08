# AI Workloads Analysis

**Version:** 2.1.0 (2026-12-08) — Added memini/litellm/rerank implementation details, fixed LiteLLM rerank model routing (local vLLM primary + Cohere fallback)

---

## 1. DRA (Device Resource Allocation) — Current State

### Which Nodes Use DRA

| Driver | Nodes | Device Class | Architecture | Notes |
|--------|-------|-------------|-------------|-------|
| **Intel GPU Resource Driver** | nuc1, nuc2 | `gpu.intel.com` | amd64 | i965 driver (gen11) |
| **Intel GPU Resource Driver (Xe)** | ms1, ms2, ms3 (control-plane) | `gpu.intel.com` | amd64 | Xe driver on NUC-class nodes repurposed as CP |
| **NVIDIA DRA GPU Driver** | spark1, spark2 (DGX Spark) | `gpu.nvidia.com` | arm64 | Blackwell GPU via DRA driver helmrelease |
| **NVIDIA GPU Operator** | spark1, spark2 | (legacy device plugin) | arm64 | Device plugin disabled; replaced by DRA driver |

### DRA Allocation Method

**Intel GPUs — Whole GPU allocation only:**

Both `intel-gpu-resource-driver` and `intel-gpu-resource-driver-xe` use:
```yaml
devices:
  requests:
    - name: gpu
      exactly:
        deviceClassName: gpu.intel.com
        adminAccess: true
        allocationMode: All   # <-- WHOLE GPU
```

The `allocationMode: All` means **entire GPU is allocated to a single pod** — no MFA (Multi-Function Accelerator) / GPU slicing supported. `adminAccess: true` is required because Intel GPU DRA uses privileged operations.

**NVIDIA GPUs — Whole GPU allocation:**

LLMKube's `llmkube-models-gpu` template:
```yaml
devices:
  requests:
    - name: gpu
      exactly:
        deviceClassName: gpu.nvidia.com
        adminAccess: false   # <-- Standard, non-admin
        allocationMode: All  # <-- WHOLE GPU
```

The NVIDIA DRA driver (`dra-driver-nvidia-gpu`) has `gpuResourcesEnabledOverride: true` to expose GPU resources via DRA instead of the legacy device plugin. Also set to **whole GPU only**.

### NFD (Node Feature Discovery) Rules

Only one GPU-related NFD rule exists:
```yaml
# intel-gpu-device.yaml
matchFeatures:
  - feature: pci.device
    matchExpressions:
      class: ["0300", "0380", "a7a0"]
      vendor: ["8086"]
```
This labels nodes with `intel.feature.node.kubernetes.io/gpu: true` when an Intel PCI GPU (class 0300/0380, vendor 8086) is present. No NFD rule exists for NVIDIA GPU detection on the spark nodes.


---

## 2. AI Workloads — Current Deployment

### vLLM (NVIDIA GPU — Spark Nodes) ⭐ Active

**Location:** spark1, spark2 (DGX Spark arm64, GB10, 128GB unified memory, SM121)
**GPU:** NVIDIA Blackwell via DRA (`gpu.nvidia.com`)
**Model format:** safetensors (NVFP4 and FP8 quantization)
**Runtime:** vLLM with custom image (`eugr/spark-vllm-b12x`)
**GPU sharing:** None — whole GPU per inference service
**Model cache:** 300GB CephFS shared cache

**Active InferenceServices:**

| Model | Service | Quantization | Context | Spark Node | Status |
|-------|---------|-------------|---------|------------|--------|
| **Qwen3.6-35B-A3B-FP8** | `qwen36-35b-a3b-fp8` | FP8 KV cache | 262K | spark2 | **PRIMARY — Active** |
| **Qwen4-35B-A3B-NVFP4** | `qwen4-35b-nvfp4` | NVFP4 (MTP k=3) | 262K | spark2 | Active (not wired into agents) |
| **Gemma-4-26B-A4B-NVFP4** | `gemma4-26b-a4b-nvfp4` | NVFP4 + MTP | 262K | spark1 | Active |
| **Qwen3-Coder-Next-FP8** | `qwen3-coder-next-fp8` | FP8 KV cache | 128K | any NVIDIA | Active (not wired into agents) |

### LiteLLM Proxy
- **Location:** Control-plane nodes (ms1, ms2, ms3) — via `nodeAffinity: control-plane`
- **Replicas:** 3 (HA)
- **Database:** External PostgreSQL (postgres18, hosted on postgres18-rw.database.svc)
- **Routing:** Redis-based least-busy routing + fallback to local gemma4-26b-a4b-nvfp4
- **Models served:** 50+ — mixed cloud APIs (Gemini, Groq) and local (llmkube vLLM)

### Ollama (Intel iGPU — Vulkan)
- **Location:** ms2 (single instance)
- **GPU:** Intel iGPU via Vulkan (`OLLAMA_INTEL_GPU: true`, `OLLAMA_VULKAN: 1`)
- **DRA:** Yes — claims `gpu` via ResourceClaimTemplate `ollama-gpu`
- **Replicas:** 1 (single Pod)
- **Models:** Hosted on 500GB Ceph PVC (`ollama-models-pvc`)
- **Status:** Still active but legacy — being replaced by vLLM

### Intel GPU Models (nuc1, nuc2)

| Model | Service | Format | Notes |
|-------|---------|--------|-------|
| **Qwen3-Embedding-0.6B** | `embed` | GGUF Q8_0 | memini embedding |
| **Qwen3-Reranker-0.6B** | `rerank` | GGUF Q8_0 | memini reranking |

### Other AI Services

| Service | GPU | Runtime | Notes |
|---------|-----|---------|-------|
| **Immich ML** | nuc1 (Intel i965) | OpenVINO | Face detection, object tagging |
| **ComfyUI** | Intel iGPU | Stable Diffusion | Image generation |
| **OpenWebUI** | CPU | Ollama | Legacy — will be replaced by vLLM |


---

## 3. Qwen4-35B-A3B — Community Benchmark Analysis

### 3.1 Architecture Overview

| Property | Qwen3.6-35B-A3B | Qwen4-35B-A3B |
|----------|----------------|---------------|
| Architecture | Sparse Mixture of Experts | **Gated DeltaNet linear attention + Qwen Sparse Attention (3:1)** |
| Total params | 35B | 35B (+20B N-gram embeddings +2B MTP) |
| Active params/token | 3B | 3B |
| Native context | 262K | **1,048,576** (1M!) |
| Multimodal | No | **Yes** (vision + text) |
| MTP (speculative) | No | **2B module, k=3** |
| NVFP4 support | Yes (via N-gram embeddings + 2B MTP) | — |
| Tool call parser | `qwen3_xml` | `qwen4` |
| Reasoning parser | `qwen3` | `qwen4` |

### 3.2 DGX Spark Benchmarks (from multiple sources)

| Model | Format | Single-request decode | Single-request TTFT | Source |
|-------|--------|----------------------|---------------------|--------|
| **Qwen3.6-35B-A3B** | BF16 | 29.8 tok/s | 0.40s | pi3g (v0.29.0) |
| **Qwen3.6-35B-A3B-NVFP4** | NVFP4 | **76.4 tok/s** | 0.19s | pi3g (v0.29.0) |
| **Qwen4-35B-A3B** | FP8 KV cache | ~40-44 tok/s | ~0.30-0.35s | hwbusters (1x Spark, BF16), dev48 (FP8: 32 tok/s) |
| **Qwen4-35B-A3B** | NVFP4 | ~61.9 tok/s | — | NVIDIA forum (SGLang + DFlash2) |
| **Qwen4-35B-A3B** | NVFP4 | ~106 tok/s | — | Reddit (unspecified backend) |
| **Qwen4-35B-A3B** | NVFP4 | ~125 tok/s | — | Medium (unspecified) |

**Key findings:**
- Qwen3.6-NVFP4 at **76.4 tok/s** is the fastest single-request decode recorded on a single DGX Spark
- Qwen4's FP8 KV cache variant runs at ~40-44 tok/s single-request (hwbusters) — noticeably slower than Qwen3.6-NVFP4 at ~76 tok/s
- Qwen4's NVFP4 variant reports vary wildly: **61.9 tok/s** (SGLang+DFlash2 on NVIDIA forums), **106 tok/s** (Reddit), **125 tok/s** (Medium) — but these use different backends (SGLang vs vLLM) and may not be directly comparable
- **Critical compatibility issue:** The GB10's SM121 compute capability is not supported by NVFP4 QSA kernels (designed for SM120). vLLM's merged recipe uses `--kv-cache-dtype fp8` instead. The `nvfp4` kernels require Cake sources on GB10.

### 3.3 Multi-Node Performance (4x DGX Spark cluster)

| Model | Setup | Decode (tok/s) | Batch 1 req (tok/s) | Batch 2 req (tok/s) |
|-------|-------|----------------|-------------------|-------------------|
| Qwen3.8-Flash-Next | 4x Spark NVFP4 TP+EP | 52-54 | 110-140 | 115-135 |
| Qwen4-35B-A3B BF16 | 4x Spark TP | **68-69** | 142-154 | 142-176 |
| Qwen4-35B-A3B FP8 | 4x Spark TP | **71-73** | 144-156 | 144-173 |
| Qwen4-35B-A3B FP8 | 1x Spark TP | **41-44** | 81-93 | 86-98 |

### 3.4 Quality Comparison

| Task | Qwen3.8-Flash-Next (default thinking) | Qwen4 BF16 (default thinking) | Qwen4 FP8 (default thinking) |
|------|---------------------------------------|-------------------------------|------------------------------|
| JavaScript | 6/8 | 6/8 | 8/8 |
| Reasoning | 11/12 | 12/12 | 12/12 |
| Tools | 7/8 | 8/8 | 8/8 |
| Vision | 8/8 | 8/8 | 6/8 |
| Benign questions | 5/5 | 5/5 | 5/5 |

**Key finding:** Qwen4 shows slightly better coding and reasoning quality than Qwen3.8-Flash-Next, but the FP8 variant has weaker vision performance. The default thinking setting is critical — Qwen4 is **much more verbose with thinking enabled** (8 min vs 82 min for Flash-Next default thinking on the hwbusters test), and turns off most thinking benefits with thinking off.

### 3.5 What This Means for Your Setup

| Metric | Qwen3.6-35B-A3B-FP8 (your current) | Qwen4-35B-A3B-NVFP4 (deployed, not wired) |
|--------|-----------------------------------|-------------------------------------------|
| **Single-request speed** | ~30 tok/s (BF16 weights, FP8 KV) | ~40-44 tok/s (FP8 KV) or ~62-125 (NVFP4, but backend-dependent) |
| **VRAM usage** | ~67GB (BF16 weights) | ~22GB (NVFP4) or ~29GB (FP8) |
| **Context** | 262K | 1M |
| **Vision** | No | Yes |
| **Tool calling** | qwen3_xml | qwen4 parser (improved) |
| **Reasoning** | Qwen3 reasoning parser | Qwen4 reasoning parser |
| **DGX Spark compatibility** | ✅ Proven | ⚠️ NVFP4 QSA kernels target SM120, GB10 is SM121 |
| **OpenClaw wiring** | ✅ Active primary model | ❌ Not in configmap, no LiteLLMModel alias |

### 3.6 Deployment Status in Your Cluster

**What's deployed:**
- `qwen36-35b-a3b-fp8.yaml` — Model + InferenceService on spark2 ✅
- `qwen4-35b-nvfp4.yaml` — Model + InferenceService on spark2 ✅ (but uses `instanttensor` load format, `qwen4` parser)
- `gemma4-26b-a4b-nvfp4.yaml` — Model + InferenceService on spark1 ✅

**What's missing for Qwen4:**
- No `LiteLLMModel` CRD to expose it to the proxy
- Not referenced in `openclaw.json` configmap at all
- Currently serving only the InferenceService — accessible to other pods but not to agents


---

## 4. Control Plane iGPU Value Analysis

### Current State of Control Plane (ms1, ms2, ms3)
- **Role:** Control-plane nodes (etcd, API server, scheduler, controller-manager)
- **iGPU:** Each has Intel integrated GPU (NUC-class hardware)
- **Taints:** `node-role.kubernetes.io/control-plane:NoSchedule` **TOLERATED** — taints are deleted in `talos/main/control-plane/00-cluster.yaml`
- **DRA driver:** `intel-gpu-resource-driver-xe` is affinity-bound to control-plane nodes
- **Ollama:** Single legacy instance on **ms2** only (Intel iGPU via Vulkan) — being replaced by vLLM

### Value of Enabling DRA on Control Plane Nodes

**What you already have:**
- Ollama: **1 legacy Pod on ms2 only** — consuming iGPU memory on one of three CP nodes
- The `intel-gpu-resource-driver-xe` helmrelease targets CP nodes (ms1–3) — **all three have DRA drivers but only ms2 uses the GPU**
- LiteLLM proxy: 3 replicas on CP nodes — pure CPU workload, no competition
- ms1 and ms3: iGPUs completely idle (DRA driver installed but no workloads claiming GPUs)
- vLLM: **Already proven on Spark nodes** via llmkube (`eugr/spark-vllm-b12x` image) — this is the serving runtime pattern to follow

**Potential additional value:**

| Use Case | Value | Complexity |
|----------|-------|------------|
| **vLLM inference on ms1+ms3 (CPU)** | **HIGH** — ms1+ms3 have zero AI workloads; all 3 MS nodes idle (~12+ CPU cores total). Deploy CPU-only vLLM instances for embedding/reranking alongside the Spark vLLM instances. Already proven pattern on Spark nodes. | Low — llmkube already configured on cluster |
| **iGPU inference (Intel Xe via Vulkan)** | **MEDIUM** — 2 unused iGPUs (ms1, ms3) with DRA drivers. Serve quantized models (up to 7B) via llmkube + llamacpp Vulkan backend. Same pattern as embed/rerank on Intel GPUs. | Medium — need Model/InferenceService CRDs for Intel GPU |
| **vLLM embedding/reranker on CP** | **HIGH** — Memini needs CPU inference for embed + rerank. CP nodes ideal: idle CPU cores on ms1,ms3 + spare RAM on ms2. Deploy via llmkube (same infrastructure as Spark vLLM). | Low — llmkube already running |
| **Assessment model (Qwen4-35B-A3B on Spark)** | **MEDIUM** — Use Qwen4 on spark2 (already deployed) as assessment model for memini. No-thinking variant needed. | Low — just need LiteLLMModel alias |

**Recommendation:** Deploy vLLM (via llmkube) on ms1 and ms3 — CPU-only instances for embedding/reranking, and Intel Xe iGPU instances via Vulkan for the assessment model. This turns 3 idle CP nodes into a single 3-node inference pool, replacing the legacy Ollama on ms2 and giving you 3 iGPUs + 288GB RAM for memini models, agent context models, and light workload inference.


---

## 5. DRA Gaps & Opportunities

### Missing DRA Configuration
1. **No NVIDIA slicing** — NVIDIA DRA could use `nvidia.com/gpu` with MFA for GPU partitioning (e.g., 1/2 GPU per pod). Currently only whole-GPU allocation.
2. **No AMD GPU driver** — AMD GPU nodes are not in the cluster.
3. **NFD gap** — No NFD rule for NVIDIA GPU detection on spark nodes.

### GPU Node Summary

| Node | GPU Type | DRA Driver | Alloc Mode | Workloads |
|------|----------|-----------|------------|-----------|
| nuc1 | Intel i965 | intel-gpu-resource-driver | Whole | Immich ML |
| nuc2 | Intel i965 | intel-gpu-resource-driver | Whole | (idle) |
| ms1 | Intel (Xe) | intel-gpu-resource-driver-xe | Whole | LiteLLM |
| ms2 | Intel (Xe) | intel-gpu-resource-driver-xe | Whole | Ollama (legacy), LiteLLM |
| ms3 | Intel (Xe) | intel-gpu-resource-driver-xe | Whole | LiteLLM |
| spark1 | NVIDIA Blackwell | dra-driver-nvidia-gpu | Whole | LLMKube (vLLM) |
| spark2 | NVIDIA Blackwell | dra-driver-nvidia-gpu | Whole | LLMKube (vLLM) |
| blade1-8 | (varies) | N/A | N/A | No GPU workloads currently |

### GB10 SM121 Compatibility Notes (Dec 2026)

The DGX Spark GB10 uses SM121 compute capability, not SM120a. This has important implications for quantization support:

| Feature | SM120a | SM121 (GB10) |
|---------|--------|-------------|
| NVFP4 QSA K/V cache | ✅ Supported | ❌ Kernels target SM120 only |
| FP8 K/V cache | ✅ Supported | ✅ Supported |
| NVFP4 experts | ✅ Supported | ✅ Supported (via ModelOpt) |
| DFlash2 speculative decoding | ✅ | ⚠️ Works with `--block-size` = 12 (multiple of 4) |
| vLLM qwen4 recipe | ✅ | ✅ (uses FP8 KV cache, not NVFP4) |

**Key constraint:** Qwen4's `--kv-cache-dtype fp8` is mandatory on GB10 because NVFP4 QSA kernels target SM120a. The `nvfp4` kernel sources require the Cake compiler, which is not available in standard vLLM images on GB10.


---

## 6. Memini & Lossless-Claw — Implementation

### Background

**Memini** is OpenClaw's long-term memory layer: it embeds messages into vectors, scores their salience with an LLM, stores them in SQLite, and injects relevant memories back into agent context. Requires 3 models.

**Lossless-Claw** is OpenClaw's context compression plugin: it monitors context window usage and when triggered, sends the full conversation to a summary model that outputs a compressed version. The agent continues seamlessly with the smaller context. Requires 1 model.

**Reference:** [joryirving/home-ops](https://github.com/joryirving/home-ops) has these deployed in production with their config in `openclaw.json`.

### Architecture Decision

| Component | Model | Size | Serving | Where | Why |
|-----------|-------|------|---------|-------|-----|
| **Embedding** | Qwen3-Embedding-0.6B | 0.6B | CPU (vLLM) | MS nodes (CP, 96GB RAM) | Purpose-built, tiny, 3 replicas for concurrency. No GPU needed. |
| **Reranker** | bge-reranker-v2-m3 | ~420M | CPU (vLLM) | MS nodes (CP, 96GB RAM) | Purpose-built, tiny, 3 replicas. No GPU needed. |
| **Assessment** | Qwen4-35B-A3B (no-thinking) | 35B | vLLM (Spark2) | Spark2 (NVIDIA GPU) | **Updated from Qwen3.6**: Qwen4 has better coding/reasoning, same model family as primary agent model. No-thinking variant via LiteLLMModel alias. |
| **Summary** | Gemma2-9B Q4 | ~4.5GB VRAM | CUDA (vLLM) | Gaming 3060 Ti (8GB) | Gemma produces better compression summaries than Qwen. Fits comfortably on 8GB VRAM. Lossless-claw needs compression quality, not semantic reasoning. |

**Why not Spark nodes?** They're running the big AI models via vLLM. Memini/lossless-claw are background utility tasks — running them on dedicated smaller hardware prevents competition for GPU resources.

**Why Gemma for summarization?** Gemma2-9B is specifically strong at instruction-following and dense text compression. It produces more concise, higher-quality summaries per token than Qwen3.8-Flash, which is optimized for reasoning, not compression.

**Why Qwen for assessment?** Memini's assessment model needs to understand conversation semantics — "is this a fact worth keeping, or just chat?" Using `qwen4-35b-a3b` (the same model family as your primary agent model) gives better semantic alignment with the chat models your agents use. The assessment/distillation functions need structured JSON output, not extended reasoning chains — hence the `no-thinking` variant via LiteLLMModel `chat_template_kwargs`.

### Implementation Order & Dependencies

```
Phase 1: Embedding + Reranker (CPU, MS nodes)
  ├── Dependency: Qwen3-Embedding-0.6B model file
  ├── Dependency: bge-reranker-v2-m3 model file
  ├── Dependency: LiteLLMModel CRDs for `embed` and `rerank`
  └── Dependency: OpenClaw memini plugin installed
  └── Test: Can memini embed messages and retrieve via similarity search?

Phase 2: Assessment Model (Qwen4-35B-A3B no-thinking, vLLM on Spark)
  ├── Dependency: Phase 1 complete (embedding + reranker must work)
  ├── Dependency: Qwen4-35B-A3B no-thinking LiteLLMModel alias
  ├── Dependency: vLLM instance on spark2 (already deployed)
  └── Test: Can memini assess message salience and decide what to store?

Phase 3: Summary Model (Gemma2-9B, Gaming 3060 Ti)
  ├── Dependency: Phase 1 complete (embedding + reranker must work)
  ├── Dependency: Gemma2-9B Q4 model file (~4.5GB)
  ├── Dependency: vLLM instance on gaming rig (via llmkube or direct deployment)
  ├── Dependency: LiteLLMModel for summary model
  └── Test: Can lossless-claw compress a 100k-token context into a summary?

Phase 4: OpenClaw Configuration
  ├── Dependency: All 4 models serving via LiteLLM
  ├── Dependency: `openclaw.json` updated with memini + lossless-claw config
  ├── Plugin installation: memini, lossless-claw
  └── Test: 9-agent setup with memini memory injection and lossless-claw compression
```

### Step 1: Prepare Model Files

```bash
# Qwen3-Embedding-0.6B Q8_0
wget -O /path/to/models/qwen3-embedding-0.6b-Q8_0.gguf \
  https://huggingface.co/Qwen/Qwen3-Embedding-0.6B/resolve/main/qwen3-embedding-0.6b-q8_0.gguf

# bge-reranker-v2-m3 Q8_0
wget -O /path/to/models/bge-reranker-v2-m3-Q8_0.gguf \
  https://huggingface.co/gpustack/bge-reranker-v2-m3-GGUF/resolve/main/bge-reranker-v2-m3-Q8_0.gguf

# Qwen3.6-35B-A3B-FP8 (no-thinking variant)
# Already deployed as LiteLLMModel alias: qwen36-35b-a3b-fp8-no-thinking
# Same InferenceService as qwen36-35b-a3b-fp8, with thinking disabled via chat_template_kwargs

# Gemma2-9B Q4 (for gaming rig)
wget -O /path/to/models/gemma2-9b-Q4_K_M.gguf \
  https://huggingface.co/bartowski/Llama-3.3-70B-Instruct-GGUF  # replace with actual Gemma2-9B quantized
```

### Step 2: Create LiteLLMModel CRDs (Phase 1)

```yaml
# kubernetes/apps/base/llm/litellm/models/embed.yaml
---
apiVersion: litellm.home-operations.com/v1alpha1
kind: LiteLLMModel
metadata:
  name: embed
spec:
  modelName: embed
  params:
    model: openai/qwen3-embedding
    apiBase: http://qwen3-embedding.ai.svc.cluster.local:8080/v1
    apiKey: sk-llmkube-noauth
  info:
    mode: embedding
    maxInputTokens: 32768
    dimensions: 1024
```

```yaml
# kubernetes/apps/base/llm/litellm/models/rerank.yaml
---
apiVersion: litellm.home-operations.com/v1alpha1
kind: LiteLLMModel
metadata:
  name: rerank
spec:
  modelName: rerank
  params:
    model: openai/bge-reranker-v2-m3
    apiBase: http://bge-reranker.ai.svc.cluster.local:8080/v1
    apiKey: sk-llmkube-noauth
  info:
    mode: reranker
    maxInputTokens: 8192
```

### Step 3: Deploy vLLM via llmkube on ms1, ms3

Deploy vLLM (via llmkube) on ms1–3 using the same pattern as Spark nodes. Two deployment types:
- **CPU-only instances** — for embedding/reranker workloads (no GPU needed)
- **iGPU instances** (Intel Xe via Vulkan) — for assessment model

```yaml
# CPU vLLM instance for embedding/reranker (3 replicas across ms1–3)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: vllm-embedding  # CPU, 3 replicas
spec:
  replicas: 3
  selector:
    matchLabels:
      app: vllm-embedding
  template:
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - key: kubernetes.io/hostname
                operator: In
                values: [ms1, ms2, ms3]
      containers:
      - name: vllm
        image: eugr/spark-vllm-b12x  # same image as Spark nodes
        env:
        - name: VLLM_CPU_ENABLE
          value: "true"  # CPU inference
        - name: MODEL_PATH
          value: "/models/qwen3-embedding-0.6b"
        resources:
          requests:
            cpu: "4"
            memory: "16Gi"
          limits:
            memory: "32Gi"
```

### Step 4: Create llmkube Model/InferenceService CRDs

For embedding and reranker models, create Model + InferenceService (CPU, targeting ms1–3):

### Step 5: OpenClaw Configuration (✅ Completed)

Memini is installed as an OpenClaw plugin (`clawhub:@eleboucher/memini`) via init container and configured in the HelmRelease values.

**memini HelmRelease config** (`kubernetes/apps/ai/memini/app/helmrelease.yaml`):

| Setting | Value | Notes |
|---------|-------|-------|
| Backend | `sqlite` | Single-node store (no Postgres needed for single-user) |
| Default namespace | `default` | Agent workspace isolation |
| Embed base URL | `http://litellm.ai:4000/v1` | LiteLLM proxy (Qwen3-Embedding-0.6B, 1024-dim, 32k ctx) |
| Embed model | `embed` | LiteLLMModel alias → `openai/qwen3-embedding` |
| Embed dims | `1024` | Matches Qwen3-Embedding-0.6B |
| Embed query prefix | `"Instruct: Given a user message, retrieve relevant past memories\nQuery: "` | Required by Qwen3-Embedding |
| Embed API key | From `litellm-key-memini` secret | Virtual key auth |
| LLM base URL | `http://litellm.ai:4000/v1` | LiteLLM proxy |
| LLM model | `qwen36-35b-a3b-fp8` | Assessment/distillation model (primary agent model) |
| LLM max tokens | `24576` | For long distillation output |
| Rerank | `http://litellm.ai:4000/v1` | LiteLLM proxy for reranking recall results |
| Rerank model | `rerank` | LiteLLMModel alias → local vLLM (primary) or Cohere (fallback) |
| Promote min access | `3` | working → episodic retier threshold |
| Short-term cap | `300` | Max working+episodic memories per namespace |
| Demote after | `72h` | Demote unused durables to episodic |

**LiteLLMModel aliases for memini:**

| Model | LiteLLMModel name | Route | CRD file |
|-------|------------------|-------|----------|
| `embed` | `embed` | `openai/qwen3-embedding` → `qwen3-embedding.ai.svc:8080/v1` | `litellm/app/models/embed.yaml` |
| `rerank` | `a-rerank` (primary) | `hosted_vllm/BAAI/bge-reranker-v2-m3` → `rerank.ai.svc:8000` | `litellm/app/models/a-rerank-local.yaml` |
| `rerank` | `rerank` (fallback) | `cohere/rerank-english-v3.0` → `api.cohere.com` | `litellm/app/models/rerank.yaml` |
| Assessment | `qwen36-35b-a3b-fp8-no-thinking` | `litellm/qwen36-35b-a3b-fp8` with `chat_template_kwargs` | `litellm/app/models/qwen36-35b-a3b-fp8-no-thinking.yaml` |

**Background maintenance loops (from [memini docs](https://github.com/eleboucher/memini)):**

| Loop | Cadence | Job |
|------|---------|-----|
| Sweeper | hourly | Purge expired, evict over-cap short-term, tombstone GC, demote stale durables |
| Promoter | daily | Distill frequently-accessed short-term → durable semantic/procedural facts |
| Dedup job | daily | Merge near-duplicates that slipped past write-time dedup |
| Importance assessment | hourly | Backfill importance scores on durable rows (uses LiteLLM) |

**Fsck** (health maintenance CronJob) runs at `0 5 * * *` — must be suspended during backup/restore.

**How memini routing works:**
1. memini calls `http://litellm.ai:4000/v1/embeddings` → LiteLLM routes to `embed` LiteLLMModel → `openai/qwen3-embedding` → qwen3-embedding InferenceService (CPU, ms1-3)
2. memini calls `http://litellm.ai:4000/v1/rerank` → LiteLLM routes to `a-rerank` LiteLLMModel → `hosted_vllm/BAAI/bge-reranker-v2-m3` → rerank InferenceService (CPU, ms2)
3. memini calls `http://litellm.ai:4000/v1/chat/completions` with `qwen36-35b-a3b-fp8-no-thinking` → LiteLLM routes to primary agent model (vLLM on spark2)

The LiteLLMModel names `a-rerank` and `rerank` are alphabetical so the local vLLM instance sorts first and is tried before the Cohere API fallback.


---

## 7. Implementation History

This section documents the actual steps taken to deploy memini and lossless-claw, including issues encountered and their resolutions.

### Overview

Memini was deployed across 9 PRs between Nov 21–22, 2026. The implementation followed a phased approach: embedding → reranker → LiteLLMModel aliases → plugin configuration.

On Dec 8, the rerank model was fixed and made the primary for memini, with Cohere API as fallback. Multiple LiteLLMModel CRD fixes were needed to get vLLM rerank serving correctly.

### PR #836–841: Embedding Infrastructure

**PR #836** `bot/preloader-embeddings` — Initial preloader Job for model pre-staging on PVC
**PR #837** `bot/preloader-embeddings-fix` — Fixed preloader configuration
**PR #838** `bot/preloader-embeddings-cli-extras` — Added CLI extras to preloader
**PR #839** `bot/preloader-embeddings-python-api` — Switched to Python API script with heredoc for YAML quoting
**PR #840** `bot/preloader-embeddings-init-only` — Restructured preloader to init-container-only
**PR #841** `bot/preloader-embeddings-init-only` — Final preloader fix

### PR #842–843: Embed InferenceService — Image Crash

**Issue:** The `ggml-org/llama.cpp:server` Docker image ships with Intel SYCL backend (`libggml-sycl.so`) which crashes at startup on CPU-only nodes:

```
terminate called after throwing an instance of 'std::runtime_error'
  what(): can not find preferred GPU platform
PLEASE submit a bug report to https://software.intel.com/en-us/support/priority-support
```

**Resolution (PR #843):** Switched from `server` to `server-vulkan` image. The vulkan image has no SYCL; gracefully falls back to CPU if no Vulkan ICD present.

**Files changed:** `embed-1.yaml`, `embed-2.yaml`, `model.yaml`, `preloader-embeddings.yaml`

### PR #845: llama.cpp Image Update

**Issue:** Needed updated llama.cpp image for better CPU compatibility
**Resolution:** Updated from `56df0a7` → `8248767`

### PR #852–856: Reranker — Image & Config Issues

**PR #852** `fix: rerank uses server-vulkan image (not server-intel)`
- **Issue:** `server-intel` image crashes on CPU-only nodes (SYCL backend)
- **Fix:** Switched rerank-1 and rerank-2 to `server-vulkan` image

**PR #853 / #854** `fix: rerank uses GGUF model (not safetensors)`
- **Issue:** Reranker model was using safetensors format but llama.cpp needs GGUF
- **Fix:** Switched to `bge-reranker-v2-m3-FP16.gguf` from gpustack's GGUF repo

**PR #855** `fix: memini-rerank uses server-vulkan image (not server-intel)`
- **Issue:** All three memini-rerank pods were using `server-intel` or plain `server` image — both crash at startup on CPU nodes
- **Fix:** Updated to `server-vulkan` image

**PR #856** `fix: remove OpenMP thread affinity from memini-rerank`
- **Issue:** `GOMP_CPU_AFFINITY=0-11` causes libgomp thread creation failure on 4-core nodes (NUCs)
- **Fix:** Removed the env vars — llama.cpp already uses `--threads 6` and `-mb 0`

### PR #861: LiteLLM Virtual Key Activation

**Issue:** Memini needs to authenticate to LiteLLM for embed/rerank/LLM model access
**Resolution (PR #861):** Added `litellmkey.yaml` to the memini kustomization so the `LiteLLMVirtualKey` CRD creates a `litellm-key-memini` secret with a virtual key for memini.

### PR #862: LiteLLMModel Aliases for embed/rerank

**Issue:** Memini references model names `embed` and `rerank` but llmkube auto-registered them with suffixed names (`embed-1`/`embed-2`, `rerank-1`/`rerank-2`) because llmkube appends `-N` suffixes when there are multiple InferenceServices for the same model.

**Resolution (PR #862):** Created headless services and `LiteLLMModel` aliases:
- `embed-headless.yaml` — headless service for embed-1/2 pool (selector: `embed-pool: true`)
- `rerank-headless.yaml` — headless service for rerank-1/2 pool (selector: `rerank-pool: true`)
- `models/embed.yaml` — `LiteLLMModel` wrapping `embed` endpoint with `/v1/embeddings`
- `models/rerank.yaml` — `LiteLLMModel` wrapping `rerank` endpoint

### PR #863: Flux Kustomization Missing Resources

**Issue:** PR #862 added `embed.yaml` and `rerank.yaml` `LiteLLMModel` CRDs, but they were not being applied by Flux because the `models/kustomization.yaml` explicitly enumerates files to deploy.

**Resolution (PR #863):** Added `embed.yaml` and `rerank.yaml` to `models/kustomization.yaml` resources list.

### PR #864: LiteLLMModel Schema Fix

**Issue:** PR #863 added the embed `LiteLLMModel` CRD but used an invalid field `spec.info.endpoint`. The `LiteLLMModel` CRD schema defines `spec.info.mode: embedding` instead.

**Resolution (PR #864):** Changed `endpoint: /v1/embeddings` → `mode: embedding`.

### PR #866: OpenClaw Plugin Configuration

**Issue:** Memini is an OpenClaw plugin (`clawhub:@eleboucher/memini`), not just a K8s service. Lossless-claw (`@martian-engineering/lossless-claw`) is an npm plugin for context compression. Neither were installed/configured in the openclaw-test deployment.

**Resolution (PR #866):**
- **HelmRelease:** Added `clawhub:@eleboucher/memini` and `@martian-engineering/lossless-claw` to the init container plugin install commands
- **ConfigMap:** Added `memini` and `lossless-claw` to `plugins.allow`, configured `memini` with `base_url: http://memini.llm:8080` and per-agent namespace isolation, set `plugins.slots.memory: "memini"` and `plugins.slots.contextEngine: "lossless-claw"`
- **Memini HelmRelease:** Updated `MEMINI_LLM_MODEL` from `muse-glimmer` to `qwen36-35b-a3b-fp8-no-thinking` (same model family as agents, no-thinking variant ensures structured JSON output for memini assessment/distillation without extended reasoning chains)

### PR #945: Secret Migration

**Issue:** The litellm API key (`sk-9cAaHC_X5mJ1INnuTkZSFg`) was hardcoded in configmap.yaml
**Resolution:** ExternalSecret `openclaw-test-secret` provides `LITELLM_API_KEY` from 1Password. ConfigMap `apiKey` changed to `${LITELLM_API_KEY}` env var reference.

---

### Key Issues Summary

| Issue | Cause | Resolution |
|-------|-------|------------|
| **llama.cpp crashes on CPU nodes** | `server` image ships SYCL backend (`libggml-sycl.so`) | Use `server-vulkan` image (no SYCL; falls back to CPU) |
| **Wrong model format for reranker** | Used safetensors but llama.cpp needs GGUF | Switch to `bge-reranker-v2-m3-FP16.gguf` |
| **Thread affinity failure on 4-core nodes** | `GOMP_CPU_AFFINITY=0-11` exceeds available cores | Remove env var; llama.cpp uses `--threads N` flag instead |
| **Memini can't find embed/rerank models** | llmkube auto-suffixes names (`embed-1`, `embed-2`) | Create headless services + `LiteLLMModel` aliases |
| **Flux not applying new CRDs** | `kustomization.yaml` explicit resource list not updated | Add `embed.yaml` and `rerank.yaml` to resources |
| **Invalid LiteLLMModel schema** | Used `endpoint: /v1/embeddings` instead of `mode: embedding` | Use correct `mode: embedding` field |
| **Memini not installed in OpenClaw** | Was only a K8s service, not an OpenClaw plugin | Install `clawhub:@eleboucher/memini` via init container |
| **Non-existent LLM model** | `MEMINI_LLM_MODEL: muse-glimmer` doesn't exist | Changed to `qwen36-35b-a3b-fp8-no-thinking` (no-thinking variant of the primary agent model) |
| **Qwen3-Reranker-0.6B not a cross-encoder** | vLLM exposes `/rerank` only for CrossEncoder architecture; Qwen3-Reranker is a causal LLM | Switched to `BAAI/bge-reranker-v2-m3` (true cross-encoder) |
| **vLLM rerank endpoint path** | Original path was `/v1/rerank` but llmkube serves at `/rerank` | Fixed InferenceService args to use `/rerank` endpoint |
| **LiteLLMModel apiKeyRef format** | Cohere model used env var reference instead of `apiKeyRef` secret ref | Changed to proper `apiKeyRef: { name: litellm-secret, key: COHERE_API_KEY }` |
| **LiteLLMModel modelName format** | Was `cohere/rerank` (provider-prefixed) which LiteLLM rejected | Changed to bare `rerank` name, provider specified in `params.model` |
| **LiteLLMModel sort order** | `rerank.yaml` came before `a-rerank-local.yaml` alphabetically, so Cohere was primary | Renamed to `a-rerank-local.yaml` so local vLLM sorts first (primary), Cohere falls back |
| **vLLM ONE_DNN CPU ISA** | `ONE_DNN_MAX_CPU_ISA` default caused issues loading rerank model on Intel CPUs | Set `ONE_DNN_MAX_CPU_ISA=AVX2` in env |
| **vLLM model init** | `skipModelInit: true` was set but huggingface:// URLs need curl for model loading | Reverted to `skipModelInit: false` (default) |
| **vLLM dtype** | Rerank model was using `float16` | Changed to `bfloat16` for better numerical stability |

### Troubleshooting Checklist

For future deployments of llama.cpp models on Talos:

1. **Image:** Always use `server-vulkan`, NEVER `server` or `server-intel` (SYCL crash on CPU-only nodes)
2. **Model format:** GGUF for llama.cpp, safetensors for vLLM
3. **Thread affinity:** Don't set `GOMP_CPU_AFFINITY` on 4-core nodes — use `--threads N` flag instead
4. **Model source:** Must be `pvc://embeddings/...` (not `pvc://llmkube/...` — wrong PVC)
5. **Preloader:** Writes to PVC root (`/pvc/Qwen/...`), not `/models/...`
6. **ModelCache claimName:** Must be `embeddings`, not `llmkube`
7. **LiteLLMModel aliases:** Required when llmkube auto-suffixes model names (e.g., `embed-1`, `embed-2`) but the consumer expects bare names (`embed`)
8. **Flux kustomization:** Always check that new CRD files are added to the kustomization's `resources:` list
9. **LiteLLMModel schema:** Use `mode: embedding` or `mode: reranker`, NOT `endpoint: /v1/embeddings`
10. **vLLM cross-encoder for rerank:** Only CrossEncoder architecture models support vLLM's `/rerank` endpoint. Qwen3-Reranker-0.6B is a causal LLM — use `BAAI/bge-reranker-v2-m3` or similar cross-encoder models.
11. **LiteLLMModel naming for primary/fallback:** Use alphabetical naming (`a-` prefix) to control model sort order. Primary model should sort first alphabetically.
12. **vLLM ONE_DNN:** For Intel CPUs, set `ONE_DNN_MAX_CPU_ISA=AVX2` in env to avoid ISA issues.
13. **vLLM dtype for rerank:** Use `bfloat16` for better numerical stability with reranker models.
