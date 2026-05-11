# Codex OCI Model Lab

Codex OCI Model Lab is a Codex skill for repeatable LLM hosting on Oracle Cloud Infrastructure GPU Compute.

It helps Codex turn a messy model bring-up session into a structured loop:

```text
ask intake questions -> inspect the model source -> locate or download weights -> choose a runtime -> build a deployment spec -> smoke test -> diagnose failures -> save the known-good setup
```

The goal is not to hide OCI or model-serving complexity. The goal is to make each attempt observable, repeatable, and easy to improve the next time.

## What It Does

This skill guides Codex through:

- asking for the model source, revision, cache location, runtime preference, OCI target, and shutdown behavior
- checking the local developer environment for OCI CLI, Docker, SSH, Python, GPU tools, and Hugging Face credentials
- inspecting model sources from Hugging Face, local folders, OCI Object Storage, or direct URLs
- resolving where model weights should live on the physical machine
- downloading or syncing model weights when the user approves it
- estimating rough GPU memory fit
- choosing between vLLM, TGI, llama.cpp, and Triton
- generating a reusable deployment spec
- running OpenAI-compatible smoke tests
- classifying common startup failures like CUDA issues, VRAM OOM, gated model auth, missing tokenizer files, disk issues, and unsupported quantization

## Why This Exists

Custom model hosting often fails for boring reasons:

- the wrong CUDA/runtime image
- a model that does not fit the selected GPU
- missing or partial model files
- gated Hugging Face access
- an unsupported quantization format
- a container that starts but never serves a valid API response

Codex OCI Model Lab gives Codex a checklist, helper script, runbooks, and templates so those failures become diagnosable instead of random.

## Install

Clone this repository, then copy the skill folder into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R oci-model-lab ~/.codex/skills/
```

Then start a new Codex session or reload skills.

You can invoke it with:

```text
Use $oci-model-lab to host Qwen/Qwen2.5-32B-Instruct-AWQ on OCI GPU Compute.
```

## Packaged Downloads

This repository may also include prebuilt archives:

```text
oci-model-lab.skill.tar.gz
oci-model-lab.skill.zip
oci-model-lab.skill.sha256
```

To install from the tarball:

```bash
mkdir -p ~/.codex/skills
tar -xzf oci-model-lab.skill.tar.gz -C ~/.codex/skills
```

Use the SHA256 file to verify downloaded archives before installing them.

## Quick Start

Print the guided intake questions:

```bash
python3 ~/.codex/skills/oci-model-lab/scripts/oci_model_lab.py questions
```

Detect local tools and environment:

```bash
python3 ~/.codex/skills/oci-model-lab/scripts/oci_model_lab.py detect
```

Inspect a model source:

```bash
python3 ~/.codex/skills/oci-model-lab/scripts/oci_model_lab.py inspect-model Qwen/Qwen2.5-32B-Instruct-AWQ
```

Resolve where the model should live on disk:

```bash
python3 ~/.codex/skills/oci-model-lab/scripts/oci_model_lab.py locate-model Qwen/Qwen2.5-32B-Instruct-AWQ --cache-root /models
```

Preview a download without fetching weights:

```bash
python3 ~/.codex/skills/oci-model-lab/scripts/oci_model_lab.py download-model Qwen/Qwen2.5-32B-Instruct-AWQ --cache-root /models --dry-run
```

Build a deployment spec:

```bash
python3 ~/.codex/skills/oci-model-lab/scripts/oci_model_lab.py build-spec \
  --name qwen-32b-awq \
  --source Qwen/Qwen2.5-32B-Instruct-AWQ \
  --runtime vllm \
  --image ocir.io/TENANCY/model-lab/vllm@sha256:PINNED \
  --shape VM.GPU.A10.1 \
  --model-path /models/Qwen__Qwen2.5-32B-Instruct-AWQ
```

Smoke test an OpenAI-compatible endpoint:

```bash
python3 ~/.codex/skills/oci-model-lab/scripts/oci_model_lab.py smoke-test --base-url http://INSTANCE_IP:8000
```

Classify startup logs:

```bash
python3 ~/.codex/skills/oci-model-lab/scripts/oci_model_lab.py classify-log runtime.log
```

## Deployment Model

The first target is a single OCI GPU Compute instance.

That is intentional. A single instance has fewer moving parts than Kubernetes, which makes model/runtime/GPU failures easier to isolate. The skill can still inform an OKE migration later, but the initial workflow is Compute-first.

Recommended host contract:

```text
OCI GPU Compute
  NVIDIA driver
  Docker
  OCI CLI
  SSH
  model cache mounted at /models
  runtime images pulled from OCIR or a trusted registry
```

Model-specific dependencies should stay inside pinned containers, not on the host.

## Known-Good Specs

The main artifact produced by a successful run is a deployment spec. It records:

- model source and revision
- physical model path
- runtime engine and image digest
- OCI shape and GPU count
- launch arguments
- smoke test result
- lifecycle note for stopping or terminating the instance

Over time, these specs become your compatibility matrix:

```text
Qwen 7B AWQ    -> works on A10 with vLLM image X
Qwen 32B AWQ   -> needs A100 80GB with vLLM image Y
Model Z        -> fails on vLLM, use TGI image Z
```

## Safety and Cost Notes

This skill may guide Codex toward actions that create paid OCI resources or download large model weights. Codex should ask before creating paid resources or starting large downloads.

For GPU cost control, confirm current OCI billing behavior for your selected shape. Some GPU shapes may continue billing while stopped, so terminating the instance after preserving specs, logs, and model cache may be the safer shutdown path.

## Requirements

Useful local tools:

- Python 3
- OCI CLI
- SSH
- Docker, when testing locally or on the GPU host
- Hugging Face credentials for gated models

The helper script uses standard Python libraries for most commands. Hugging Face downloads require `huggingface_hub`.

## License

MIT License. See `LICENSE`.
