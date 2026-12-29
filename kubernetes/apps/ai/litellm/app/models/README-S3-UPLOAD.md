# S3 Model Upload Instructions

## Pre-stage model files to NAS (192.168.10.198:9000)

Run these commands from your local machine (where model files are stored).

### 1. Install MinIO Client

```bash
# macOS
brew install minio/stable/mc

# Linux
wget https://dl.min.io/client/mc/release/linux-amd64/mc
chmod +x mc
sudo mv mc /usr/local/bin/
```

### 2. Configure alias to NAS

```bash
# Replace these with your actual credentials
export S3_ACCESS_KEY="your-access-key"
export S3_SECRET_KEY="your-secret-key"

mc alias set nas http://192.168.10.198:9000 "$S3_ACCESS_KEY" "$S3_SECRET_KEY"
```

### 3. Create bucket (if not exists)

```bash
mc mb --ignore-existing nas/llm-models
```

### 4. Download models locally first

```bash
# Install HuggingFace CLI
pip install -U "huggingface_hub[cli]"
export HF_TOKEN="your-hf-token"

# Download each model to a local directory
mkdir -p /tmp/models && cd /tmp/models

# Gemma-4-26B (safetensors - many files)
huggingface-cli download nvidia/Gemma-4-26B-A4B-NVFP4 --local-dir gemma4-26b-a4b-nvfp4

# Qwen3.6-35B-A3B-FP8 (safetensors - many files)
huggingface-cli download Qwen/Qwen3.6-35B-A3B-FP8 --local-dir qwen36-35b-a3b-fp8

# Qwen3-Coder-Next-FP8 (GGUF - single file)
huggingface-cli download Qwen/Qwen3-Coder-Next-FP8 --local-dir qwen3-coder-next-fp8

# Qwen4-35B-A3B-NVFP4 (GGUF - sharded)
huggingface-cli download local-inference-lab/Qwen4-35B-A3B-NVFP4 --local-dir qwen4-35b-a3b-nvfp4
```

### 5. Upload all models to NAS

```bash
# Upload entire models directory
mc cp -r --quiet /tmp/models nas/llm-models/
```

### 6. Verify

```bash
mc tree nas/llm-models
```

## Estimated upload times (NAS gigabit link)

| Model | Format | Size (approx) | Upload time |
|---|---|---|---|
| gemma4-26b-a4b-nvfp4 | safetensors | ~14 GB | ~2 min |
| qwen36-35b-a3b-fp8 | safetensors | ~20 GB | ~3 min |
| qwen3-coder-next-fp8 | GGUF | ~20 GB | ~3 min |
| qwen4-35b-a3b-nvfp4 | GGUF (2-shard) | ~18 GB | ~3 min |

**Total: ~10 minutes** for all models.

## Kubernetes Job (alternative)

If you prefer to run the upload from within the cluster, see:
- `s3-model-upload-job.yaml` — uses `minio/mc` to upload from a PVC mount
- `model-upload-pvc.yaml` — provides the PVC for the job

To use the cluster job:
1. Populate the PVC with model files (via NFS share or node mount)
2. Apply `model-upload-pvc.yaml` and `s3-model-upload-job.yaml`
3. The job uploads everything to the NAS
