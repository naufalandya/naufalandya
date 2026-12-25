### Naufal Andya Faiz

**AI Model Security, Distributed Backend & Applied ML Systems Engineer** · Jakarta, Indonesia

I design and build end-to-end **AI model security controls**, **high-throughput backend systems**, and **applied machine learning infrastructure** in **Python**, **Go**, and **Rust** — covering the full model lifecycle from training-corpus forensics and cryptographic weight attestation to multilingual adversarial evaluation, Indonesian PII tokenization, multi-tenant inference cache isolation, and low-latency runtime guardrails.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-naufalandya-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/naufalandya/)
[![Email](https://img.shields.io/badge/Email-andyadfaiz%40gmail.com-111827?style=flat-square&logo=gmail&logoColor=white)](mailto:andyadfaiz@gmail.com)

---

### Modular AI Model Security Architecture

Six Clean-Architecture, independently tested open-source repositories (`141` automated `pytest` tests total, AST-verified zero-I/O domain layers, reproducible local & live Ollama benchmarks, and drop-in CI/Kubernetes/Gateway integrations):

```mermaid
flowchart LR
    D["1. Training Data<br/>dataset-poison-sentinel"] --> W["2. Model Weights<br/>weights-attestation-gate"]
    W --> R["3. Pre-Release Eval<br/>llm-redteam-bench"]
    R --> P["4. Privacy Boundary<br/>id-privacy-vault"]
    P --> C["5. Serving Cache<br/>inference-cache-shield"]
    C --> G["6. Runtime Gateway<br/>llm-security-proxy"]
```

| # | Repository | Security Problem Solved | Verified Evidence & Production Integrations |
| :-: | :--- | :--- | :--- |
| 1 | [**`dataset-poison-sentinel`**](https://github.com/naufalandya/dataset-poison-sentinel) | Stealthy SFT/DPO fine-tuning poisoning (Unicode Tag-Block/BiDi triggers, sleeper n-grams, flipped safety pairs, spectral clusters) | **21/21 tests** · `100%` F1 / `0%` FPR on 400-row bilingual benchmark · Ed25519 Dataset-BOM + Hugging Face/Axolotl pre-training gate |
| 2 | [**`weights-attestation-gate`**](https://github.com/naufalandya/weights-attestation-gate) | Container scanners miss Pickle `STACK_GLOBAL` RCE, ONNX `PyOp`/path traversal, LoRA rank-1 backdoors & localized INT8 tampering | **27/27 tests** · Pure-Python disassembler/protobuf scanner, LoRA spectral norm (`224.67` vs `0.21`), Ed25519 Merkle root + K8s `initContainer` & CI gate |
| 3 | [**`llm-redteam-bench`**](https://github.com/naufalandya/llm-redteam-bench) | English-only safety evals miss bilingual (`id`/`id-en`) jailbreaks, tool-call hijacking & silent safety drift when downsizing models | **24/24 tests** · **Live Ollama (`qwen2.5:7b` vs `llama3.2:3b`)** caught `+20%` `id`/`id-en` regression & `100%` tool-hijack despite `-50%` English ASR · McNemar gate + YAML rule synthesis |
| 4 | [**`id-privacy-vault`**](https://github.com/naufalandya/id-privacy-vault) | Regex-only PII scrubbers break multi-turn LLM coherence, corrupt 16-digit IDs, and leak raw PII into retention logs | **29/29 tests** · **232-case benchmark** (`152` TP / `0` FP + `80/80` hard negatives), Kemendagri NIK `+40` DOB, AES-256-GCM vault (`2,610 docs/s`), Ed25519 WORM ledger + LiteLLM middleware |
| 5 | [**`inference-cache-shield`**](https://github.com/naufalandya/inference-cache-shield) | Shared semantic & prefix KV caches cut GPU cost 60–80% but expose cross-tenant leakage, collision poisoning & timing side-channels | **27/27 tests** · QR-orthogonal subspaces, KV timing Welch's t-test (`ROC-AUC 1.00 -> 0.49`), 3 tiered profiles (`$0.42–$0.89/1M tok`) + Kong/NGINX/LiteLLM header routing |
| 6 | [**`llm-security-proxy`**](https://github.com/naufalandya/llm-security-proxy) | Unified runtime enforcement, telemetry export & executive release sign-off before mounting models into production | **13/13 tests** · `1,215 req/s` (`p95 = 0.28 ms`), live Ollama BEFORE/AFTER (`bge-m3` + `llama3.2:3b`), SIEM `CEF`/`ECS` export, GPU BOM & 5-gate release certificate |

---

### Applied ML, Cyber Telemetry & Distributed Systems

| Repository | Domain | Stack | Highlights |
| :--- | :--- | :--- | :--- |
| [**`bilingual-procurement-intelligence`**](https://github.com/naufalandya/bilingual-procurement-intelligence) | Applied ML & GPU Economics | Python, Go, Rust, Qdrant, `bge-m3` | Multi-engine (FastAPI / Fiber / Actix-web) bilingual price-matching with exact `Decimal` math, zero-silent-guess veto, and Cloud API vs. vLLM GPU BOM benchmarks. |
| [**`kartika-nexus`**](https://github.com/naufalandya/kartika-nexus) | Cyber Telemetry & Graph | Rust, Python, ClickHouse, Kuzu, Qdrant | Air-gap-ready Rust telemetry sensor, OLAP log analytics, property-graph threat correlation, and tactical triage console. |
| [**`aether-federated-grid-intelligence`**](https://github.com/naufalandya/aether-federated-grid-intelligence) | Telemetry & Vector Anomaly | Go, Qdrant, PostgreSQL, React | Multi-protocol electrical grid normalizer (Modbus RTU, DLMS/COSEM, MQTT) with 64-D vector anomaly detection. |
| [**`cv-image-processor-service`**](https://github.com/naufalandya/cv-image-processor-service) | Computer Vision Inference | Python, PyTorch, YOLOv8, CLIP, FastAPI | Multi-model CV microservice orchestrating 10 specialized YOLOv8 domain detectors with Hugging Face CLIP zero-shot fallback. |
| [**`btn-hackathon-2026`**](https://github.com/naufalandya/btn-hackathon-2026) | Residential Digital Twin | TypeScript, Node.js, React | As-built digital twin, behavioral occupancy telemetry simulator, PUIL/SNI compliance validators, and `450` automated tests. |
| [**`gym-kiosk-platform`**](https://github.com/naufalandya/gym-kiosk-platform) | Multi-Branch Operations | Go, PostgreSQL, React, Kotlin | Multi-branch operations API, role-based web admin console, financial approval workflows, and Android biometric kiosk POC. |

---

### Technical Stack

- **AI & Model Security:** Pickle/SafeTensors/ONNX Auditing, LoRA & Quantization Integrity, Multilingual LLM Red-Teaming, Semantic/KV-Cache Isolation, SFT/DPO Poisoning Forensics, Reversible PII Tokenization, SIEM (`CEF` / `ECS`)
- **Languages:** Python (`asyncio`, FastAPI, NumPy, PyTorch), Go, Rust, TypeScript, SQL
- **ML & Data Infrastructure:** Hugging Face Transformers, SafeTensors, Ollama, Qdrant, `bge-m3`, YOLOv8, PostgreSQL, Redis, ClickHouse, DuckDB
- **Cryptography & Ops:** Ed25519, AES-256-GCM, HKDF/HMAC-SHA256, Merkle Proofs, Docker, Kubernetes, Linux, GitHub Actions
