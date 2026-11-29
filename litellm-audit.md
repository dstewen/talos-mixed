# LiteLLM Deep Read — Audit Report
**Date:** 2026-11-28  
**Source:** `talos-mixed` main `62d4c979` (pulled at 801599ab → 62d4c979)

---

## File Inventory

### LiteLLM (ai/litellm/)
| File | Description |
|------|-------------|
| `app/litellmproxy.yaml` | LiteLLMProxy CRD — the proxy config |
| `app/models/rerank.yaml` | Manual LiteLLMModel `rerank` + InferenceService (vLLM on spark2) |
| `app/models/embed.yaml` | Manual LiteLLMModel `embed` + InferenceService (vLLM on spark2) |
| `app/models/*.yaml` | ~47 other LiteLLMModels (cloud APIs, ollama-rig, local models) |
| `app/virtualkeys/*.yaml` | Virtual keys (memini, openclaw-test) |
| `app/externalsecret.yaml` | Secret for API keys |
| `app/pvc.yaml` | UI PVC |

### llmkube (ai/llmkube/)
| File | Description |
|------|-------------|
| `app/models/model-qwen-embedding.yaml` | InferenceService `qwen3-embedding` (llamacpp, Intel GPU) |
| `app/models/model-bge-reranker-v2-m3-GGUF.yaml` | InferenceService `bge-reranker-v2-m3` (llamacpp, Intel GPU) |
| `app/models/*.yaml` | ~10 other InferenceServices |

### LiteLLM Operator (ai/litellm-operator/)
| File | Description |
|------|-------------|
| `app/helmrelease.yaml` | `llmkube.autoRegister: true` |

---

## Findings vs Documentation

### 🔴 CRITICAL: Deprecated `vllm/` prefix in proxy config

**Location:** `litellmproxy.yaml` line 150-157

```yaml
extraConfig:
    model_list:
      - model_name: rerank
        litellm_params:
          model: vllm/rerank              # ← DEPRECATED per LiteLLM docs
          api_base: http://rerank.ai.svc.cluster.local:8000/v1
      - model_name: embed
        litellm_params:
          model: vllm/embedding           # ← DEPRECATED per LiteLLM docs
          api_base: http://embed.ai.svc.cluster.local:8000/v1
```

**LiteLLM docs say** ([providers/vllm](https://docs.litellm.ai/docs/providers/vllm)):
> Provider Route on LiteLLM: **hosted_vllm/** (for OpenAI compatible server), **vllm/ ([DEPRECATED] for vLLM sdk usage)**

**Should be:**
```yaml
      - model_name: rerank
        litellm_params:
          model: hosted_vllm/rerank
          api_base: http://rerank.ai.svc.cluster.local:8000
      - model_name: embed
        litellm_params:
          model: hosted_vllm/embed
          api_base: http://embed.ai.svc.cluster.local:8000
```

**Why it matters:** The `vllm/` prefix was for the old vLLM SDK client. The OpenAI-compatible vLLM server (which llmkube deploys) uses `hosted_vllm/`. With the deprecated prefix, LiteLLM uses a different code path that doesn't properly route through the OpenAI-compatible endpoint, causing the `"Unsupported provider: openai"` error memini sees.

---

### 🔴 CRITICAL: Duplicate model names from auto-registration

**The `litellm-operator` has `llmkube.autoRegister: true`**

From the operator docs:
> When an InferenceService reaches status.phase=Ready with an endpoint, the operator creates a LiteLLMModel named after it... params.model is openai/<modelRef>

This means llmkube auto-registers these LiteLLMModel resources from the InferenceServices:

| InferenceService | Auto-registered LiteLLMModel | params.model |
|---|---|---|
| `rerank` (vLLM, spark2) | LiteLLMModel `rerank` | `openai/rerank` |
| `embed` (vLLM, spark2) | LiteLLMModel `embed` | `openai/embed` |
| `qwen3-embedding` (llamacpp) | LiteLLMModel `qwen3-embedding` | `openai/qwen3-embedding` |
| `bge-reranker-v2-m3` (llamacpp) | LiteLLMModel `bge-reranker-v2-m3` | `openai/bge-reranker-v2-m3` |

**Conflict:** The manual `litellm/app/models/rerank.yaml` defines a LiteLLMModel named `rerank` with `model: vllm/rerank`. The llmkube auto-registration also creates a LiteLLMModel named `rerank` with `model: openai/rerank`.

**Two resources with the same `model_name`** — the operator says "never overwrites a same-named model it does not own" so the manually-created one takes precedence and the auto-registered duplicate is skipped (with a log message). But this is fragile and the duplicate still clutters the namespace.

---

### ⚠️ Path collision: `api_base` already includes `/v1` + endpoint path

**Manual vLLM InferenceServices:**
- `litellm/app/models/rerank.yaml` endpoint: `path: /v1/rerank, port: 8000`
- `litellm/app/models/embed.yaml` endpoint: `path: /v1/embeddings, port: 8000`

**LiteLLM proxy config:**
```yaml
api_base: http://rerank.ai.svc.cluster.local:8000/v1
```

If the endpoint path gets appended, the full URL becomes:
```
http://rerank.ai.svc.cluster.local:8000/v1 + /v1/rerank = /v1/v1/rerank
```

**Double `/v1`** — LiteLLM would try to hit `/v1/v1/rerank` which doesn't exist. The auto-registered models strip the `/v1` per operator docs ("trimmed to its /v1 root"), but the manual config has it wrong.

---

### ⚠️ llama.cpp InferenceServices not connected to LiteLLM

The InferenceServices in `llmkube/app/models/` for `qwen3-embedding` and `bge-reranker-v2-m3` are llama.cpp-based (not vLLM). They auto-register via the llmkube operator as additional LiteLLMModel resources with:
- `model: openai/qwen3-embedding`, api_base → `http://qwen3-embedding.ai.svc.cluster.local:8080`
- `model: openai/bge-reranker-v2-m3`, api_base → `http://bge-reranker-v2-m3.ai.svc.cluster.local:8080`

These would be **additional** embed/rerank endpoints available in LiteLLM. They serve on port 8080 (llamacpp default) vs 8000 (vllm default).

---

### ✅ ollama-rig models — correct

All ollama-rig models use `model: ollama-rig/<name>` — matches LiteLLM's ollama provider. No issues.

### ✅ Cloud API models — correct

Google AI, Groq, etc. use standard LiteLLM provider prefixes (`google-ai/`, `groq-ai/`). No issues.

### ✅ llmkube HelmRelease — correct

`llmkube.autoRegister: true` is set on the operator. ModelCache is shared mode on CephFS (300Gi).

### ✅ LiteLLMOperator HelmRelease — correct

Standard operator config with logLevel=info.

---

## Summary of Issues to Fix

1. **`vllm/` → `hosted_vllm/`** The `extraConfig.model_list` in `litellmproxy.yaml` uses deprecated `vllm/rerank` and `vllm/embedding`. Should be `hosted_vllm/rerank` and `hosted_vllm/embed`.

2. **Remove `/v1` from api_base** The api_base URLs include `/v1` but the InferenceService endpoint paths also start with `/v1`. The api_base should be just the service URL.

3. **Duplicate `model_name` conflict** Manual `rerank` and `embed` LiteLLMModels conflict with auto-registered ones from llmkube InferenceServices. The manual ones take precedence, but consider renaming one set for clarity.
