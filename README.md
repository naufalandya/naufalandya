### Hi, I'm Naufal Andya Faiz

Backend & AI Systems Engineer based in Jakarta, Indonesia.  
Building distributed backends, LLM serving & evaluation tooling, financial state verifiers, and runtime isolation systems.

[andya.id](https://andya.id/) · [LinkedIn](https://www.linkedin.com/in/naufalandyafaiz/) · [Email](mailto:andyadfaiz@gmail.com)

---

### AI Infrastructure & Tooling

- [**llm-shadow-router**](https://github.com/naufalandya/llm-shadow-router) — Zero-latency OpenAI-compatible shadow-replay proxy for measuring JSON schema drift, semantic agreement, and migration savings before moving traffic to smaller or self-hosted models.
- [**mcp-taint-proxy**](https://github.com/naufalandya/mcp-taint-proxy) — Transparent MCP JSON-RPC `stdio`/HTTP proxy with dynamic session taint tracking, capability policies, and human approval gates against cross-tool data exfiltration.
- [**model-jail**](https://github.com/naufalandya/model-jail) — Zero-egress runtime sandbox and Linux Classic BPF (`seccomp-bpf`) bytecode compiler for executing untrusted `trust_remote_code` ML scripts, with OCI `seccomp.json` export.
- [**id-tokenizer-bench**](https://github.com/naufalandya/id-tokenizer-bench) — Indonesian vs. English tokenizer fertility tax (`+83%` to `+105%` measured across local Ollama models), decode speed, and structured-output benchmark suite.
- [**asr-guard**](https://github.com/naufalandya/asr-guard) — Speech-to-Text pipeline guard that beeps spoken PII directly on `.wav` waveforms using word timestamps, flags Whisper silence hallucinations, and catches spoken prompt injections.
- [**bilingual-procurement-intelligence**](https://github.com/naufalandya/bilingual-procurement-intelligence) — Indonesian/English procurement price-matching engine with fine-tuned `bge-m3`, Qdrant, and Cloud API vs. self-hosted vLLM cost benchmarks.
- [**llm-security-proxy**](https://github.com/naufalandya/llm-security-proxy) — Async LLM gateway combining deterministic + `bge-m3` semantic guardrails, checkpoint scanning, and structured SIEM (`CEF`/`ECS`) telemetry.
- [**llm-redteam-bench**](https://github.com/naufalandya/llm-redteam-bench) — Bilingual (EN/ID/code-switched) adversarial evaluation and model safety-drift harness tested against local Ollama models (`qwen2.5:7b` vs `llama3.2:3b`).
- [**weights-attestation-gate**](https://github.com/naufalandya/weights-attestation-gate) — Static scanner for Pickle bytecode, SafeTensors headers, ONNX graphs, LoRA weight anomalies, and Ed25519 artifact manifests.
- [**inference-cache-shield**](https://github.com/naufalandya/inference-cache-shield) — Per-tenant isolated semantic cache proxy, KV-cache timing side-channel audit tool, and serving-path latency/cost profiler.
- [**id-privacy-vault**](https://github.com/naufalandya/id-privacy-vault) — Reversible Indonesian PII tokenization (NIK, NPWP, MSISDN, street addresses, bank accounts) with AES-256-GCM vaulting and hash-chained audit logs.
- [**dataset-poison-sentinel**](https://github.com/naufalandya/dataset-poison-sentinel) — Pre-training scanner for SFT/DPO JSONL datasets catching invisible Unicode/BiDi triggers, rare backdoors, preference flips, and SVD outliers.

---

### Backend & Distributed Systems

- [**ledger-guard**](https://github.com/naufalandya/ledger-guard) — Deterministic double-entry financial invariant verifier (zero floating-point math), idempotency/replay gate, and Ed25519-signed dry-run diff service for AI agents.
- [**kartika-nexus**](https://github.com/naufalandya/kartika-nexus) — Telemetry ingestor, ClickHouse/DuckDB analytics, and Kuzu graph correlation console.
- [**aether-federated-grid-intelligence**](https://github.com/naufalandya/aether-federated-grid-intelligence) — Multi-protocol energy telemetry normalizer (Modbus RTU, DLMS/COSEM, MQTT) and Qdrant vector anomaly engine.
- [**cv-image-processor-service**](https://github.com/naufalandya/cv-image-processor-service) — Inference microservice serving specialized YOLOv8 domain detectors with CLIP zero-shot fallback.
- [**gym-kiosk-platform**](https://github.com/naufalandya/gym-kiosk-platform) — Multi-branch operations backend, role-based web admin console, and Android attendance kiosk.
