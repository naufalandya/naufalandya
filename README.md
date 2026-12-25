### Naufal Andya Faiz

**AI Model Security, Distributed Backend & Applied ML Systems Engineer** · Jakarta, Indonesia

I design and build end-to-end **AI model security controls**, **high-throughput backend systems**, and **applied machine learning infrastructure** in **Python**, **Go**, and **Rust** — covering the full model lifecycle from training-corpus forensics and weight supply-chain verification to low-latency runtime guardrails, multi-tenant inference cache isolation, multilingual red-teaming, and Indonesian privacy engineering.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-naufalandya-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/naufalandya/)
[![Email](https://img.shields.io/badge/Email-andyadfaiz%40gmail.com-111827?style=flat-square&logo=gmail&logoColor=white)](mailto:andyadfaiz@gmail.com)

---

### AI Model Security Suite (Flagship Open-Source Portfolio)

Six focused, Clean-Architecture repositories covering every layer of production AI & LLM model security — independently tested (`135` automated tests total) with reproducible benchmarks and CI:

| # | Repository | Security Layer | Key Capabilities & Verified Benchmarks |
| :-: | :--- | :--- | :--- |
| 1 | [**`llm-security-proxy`**](https://github.com/naufalandya/llm-security-proxy) | Runtime Guardrail Proxy & Release Gate | FastAPI inference gateway, deterministic + `bge-m3` semantic bilingual (ID/EN) guardrails (`1,215 req/s`, `p95 = 0.28 ms`), SIEM `CEF`/`ECS` export, GPU unit-cost BOM, and 5-gate release readiness engine. |
| 2 | [**`weights-attestation-gate`**](https://github.com/naufalandya/weights-attestation-gate) | Model Supply Chain & Weight Integrity | Symbolic Pickle bytecode disassembler (no `pickle.loads`), SafeTensors header/offset auditor, pure-Python ONNX protobuf scanner, LoRA spectral-norm backdoor detector, per-channel INT8 tampering verifier, and Ed25519 + SHA-256 Merkle attestation (`27/27` tests). |
| 3 | [**`nusantara-redteam-harness`**](https://github.com/naufalandya/nusantara-redteam-harness) | Multilingual Adversarial Red-Teaming | `64` curated Bahasa Indonesia, English & code-switched probes (direct, indirect RAG, multi-turn crescendo jailbreaks, tool-call hijacking, benign controls), McNemar statistical quantization safety-drift testing, and automated YAML guardrail rule synthesis (`23/23` tests). |
| 4 | [**`inference-cache-shield`**](https://github.com/naufalandya/inference-cache-shield) | Multi-Tenant Cache & Serving Security | QR-orthogonal tenant semantic-cache isolation, collision/poisoning detector, KV-cache timing side-channel auditor (Welch's t-test ROC-AUC `1.00 -> 0.49`), and tiered serving-path latency & `$/1M token` trade-off benchmarker (`26/26` tests). |
| 5 | [**`id-privacy-vault`**](https://github.com/naufalandya/id-privacy-vault) | Indonesian Privacy & WORM Audit | High-precision Indonesian entity recognizers (Kemendagri NIK `+40` female DOB validation, 15/16-digit NPWP, MSISDN carrier prefixes, structured RT/RW addresses, Luhn cards), AES-256-GCM AAD-bound reversible vault (`4,777 docs/s`), and Ed25519 hash-chained 12-month WORM audit ledger (`25/25` tests). |
| 6 | [**`dataset-poison-sentinel`**](https://github.com/naufalandya/dataset-poison-sentinel) | Fine-Tuning Corpus & Data Forensics | 4-stage SFT/DPO poisoning scanner: Unicode/BiDi/Tag-Block/homoglyph steganography, sleeper-trigger PMI clustering, bilingual refusal-inversion/DPO flip detection, NumPy SVD spectral outlier + MinHash LSH, and Ed25519-signed Dataset-BOM (`21/21` tests, `100%` F1 on 400-row benchmark). |

---

### Applied ML, Cyber Telemetry & Distributed Systems

| Repository | Domain | Stack | Highlights |
| :--- | :--- | :--- | :--- |
| [**`bilingual-procurement-intelligence`**](https://github.com/naufalandya/bilingual-procurement-intelligence) | Applied ML & GPU Economics | Python, Go, Rust, Qdrant, `bge-m3` | Multi-engine (FastAPI / Fiber / Actix-web) bilingual matching with exact `Decimal` math, zero-silent-guess veto, and Cloud API vs. vLLM GPU BOM benchmarks. |
| [**`kartika-nexus`**](https://github.com/naufalandya/kartika-nexus) | Cyber Telemetry & Graph | Rust, Python, ClickHouse, Kuzu, Qdrant | Air-gap-ready Rust telemetry sensor, OLAP log analytics, property-graph threat correlation, and tactical triage console. |
| [**`aether-federated-grid-intelligence`**](https://github.com/naufalandya/aether-federated-grid-intelligence) | Telemetry & Vector Anomaly | Go, Qdrant, PostgreSQL, React | Multi-protocol electrical grid normalizer (Modbus RTU, DLMS/COSEM, MQTT) with 64-D vector anomaly detection. |
| [**`cv-image-processor-service`**](https://github.com/naufalandya/cv-image-processor-service) | Computer Vision Inference | Python, PyTorch, YOLOv8, CLIP, FastAPI | Multi-model CV microservice orchestrating 10 specialized YOLOv8 domain detectors with Hugging Face CLIP zero-shot fallback. |
| [**`btn-hackathon-2026`**](https://github.com/naufalandya/btn-hackathon-2026) | Residential Digital Twin | TypeScript, Node.js, React | As-built digital twin, behavioral occupancy telemetry simulator, PUIL/SNI compliance validators, and `450` automated tests. |
| [**`gym-kiosk-platform`**](https://github.com/naufalandya/gym-kiosk-platform) | Multi-Branch Operations | Go, PostgreSQL, React, Kotlin | Multi-branch operations API, role-based web admin console, financial approval workflows, and Android biometric kiosk POC. |

---

### Technical Stack

- **AI & Model Security:** Pickle/SafeTensors/ONNX Auditing, LoRA & Quantization Integrity, Multilingual LLM Red-Teaming, Semantic/KV-Cache Isolation, Dataset Poisoning Forensics, Reversible PII Tokenization, SIEM (`CEF` / `ECS`)
- **Languages:** Python (`asyncio`, FastAPI, NumPy, PyTorch), Go, Rust, TypeScript, SQL
- **ML & Data Infrastructure:** Hugging Face Transformers, SafeTensors, Ollama, Qdrant, `bge-m3`, YOLOv8, PostgreSQL, Redis, ClickHouse, DuckDB
- **Cryptography & Ops:** Ed25519, AES-256-GCM, HKDF/HMAC-SHA256, Merkle Proofs, Docker, Linux, GitHub Actions
