### Hi, I'm Naufal Andya Faiz

Backend & AI Systems Engineer based in Jakarta, Indonesia.  
Building LLM serving & evaluation tooling, runtime isolation controls, distributed storage and consensus systems, and fault-tolerant backend infrastructure.

[andya.id](https://andya.id/) · [LinkedIn](https://www.linkedin.com/in/naufalandyafaiz/) · [Email](mailto:andyadfaiz@gmail.com)

---

### AI Infrastructure & Tooling

- [**convodag**](https://github.com/naufalandya/convodag) — Sub-5ms (`3.85 ms` p50 CPU) zero-LLM-first conversational DAG workflow engine combining multi-intent planning, 3-tier Neural ONNX BIO Slot NER (`744 KB`, `76.4%` MixSNIPS / `72.2%` MASSIVE EN / `69.8%` MASSIVE ID Span F1), interactive form validation with mid-form slot correction, async parallel wave tool execution with conditional `SKIPPED` pruning, multi-intent NLG synthesis, signed WhatsApp/Telegram/Slack webhooks, pluggable Qdrant/OpenAI vector backends, and continuous ADB intent discovery.
- [**intentgraph**](https://github.com/naufalandya/intentgraph) — Zero-LLM multi-intent decomposer, 4-way ambiguity/noise triage, deterministic lexicographic Priority DAG & wave scheduler, durable WAL-SQLite stateful tracker, pure-NumPy Open Intent Discovery, pluggable `SlotExtractor`, and sub-50ms threshold auto-calibration (`0.9825` Micro-F1 at `2.26 ms` p50 with `0.0%` DAG violations across `K=1..10`; `84.8%` zero-shot Micro-F1 at `1,437 req/s` on `MixSNIPS_clean`).
- [**intentpulse**](https://github.com/naufalandya/intentpulse) — Sub-millisecond (`0.24 ms` p50 CPU) zero-LLM bilingual (Indonesian + English) dynamic workflow intent router, 3-class sentiment classifier, and confidence-gated Hybrid LLM Cascade (`656.5 KB` ONNX heads, `95/100` zero-LLM with `100%` OOD recall vs `89/100` `llama3.2:3b`, and `100/100` hybrid avoiding `72%` of LLM calls).
- [**toolspec-diff**](https://github.com/naufalandya/toolspec-diff) — Zero-dependency static blast-radius, capability-escalation, and toxic-combination auditor for AI agent tool & MCP specifications (`OpenAI`, `Anthropic`, `MCP`, `OpenAPI`) in Pull Requests, detecting Lethal Trifecta chains, parameter constraint weakening, MCP rug-pull poisoning, and confusable tool shadowing with Mermaid PR comments and SARIF 2.1.0 output.
- [**thinkshield**](https://github.com/naufalandya/thinkshield) — Zero-dependency deterministic security firewall and streaming SSE interceptor for reasoning traces (`<think>` / `reasoning_content`) catching thought-tag spoofing, overthinking loop DoS, credential/PII/system-prompt leakage, and thought-vs-answer safety divergence, with SARIF 2.1.0 output and bidirectional ASGI middleware.
- [**grammarguard**](https://github.com/naufalandya/grammarguard) — Zero-dependency deterministic security firewall for LLM constrained decoding and structured outputs (`JSON Schema`, `guided_regex`, `GBNF`) blocking refusal-masking FormatLock jailbreaks, FSM/ReDoS compiler DoS, schema-side prompt injection, and external `$ref` SSRF, with closed-loop schema hardening, SARIF 2.1.0 output, and ASGI middleware.
- [**docdisarm**](https://github.com/naufalandya/docdisarm) — Deterministic Content Disarm & Reconstruction (AI-CDR) stripping hidden prompt-injection channels (invisible PDF layers, white/micro text, OOXML hidden sheets/notes, binary PNG/JPEG/WebP metadata & polyglots, SVG, EML, Jupyter notebooks, and Unicode stego) before RAG or Vision-LLM ingestion, with SARIF 2.1.0 output and ASGI upload middleware.
- [**tokdiff**](https://github.com/naufalandya/tokdiff) — Tokenizer differential fuzzer, streaming zero-VRAM GGUF/Ollama vocabulary auditor, and automated guardrail hardening compiler catching Unicode NFKC/homoglyph desyncs, ChatML/Llama-3/DeepSeek control-token smuggling, and context-truncation bypasses.
- [**tokenforge-maas**](https://github.com/naufalandya/tokenforge-maas) — Unified Sovereign MaaS & TaaS control plane combining multi-tenant OpenAI-compatible serving, 5-gate model admission, Indonesian PII reversible vaulting, live token FinOps, Audio/STT waveform redaction, MCP agent taint firewall, and an 8-view operations console.
- [**llm-shadow-router**](https://github.com/naufalandya/llm-shadow-router) — Zero-latency OpenAI-compatible shadow-replay proxy for measuring JSON schema drift, semantic agreement, and migration savings before moving traffic to smaller or self-hosted models.
- [**mcp-taint-proxy**](https://github.com/naufalandya/mcp-taint-proxy) — Transparent MCP JSON-RPC `stdio`/HTTP proxy with dynamic session taint tracking, capability policies, and human approval gates against cross-tool data exfiltration.
- [**model-jail**](https://github.com/naufalandya/model-jail) — Zero-egress runtime sandbox and Linux Classic BPF (`seccomp-bpf`) bytecode compiler for executing untrusted `trust_remote_code` model scripts, with OCI `seccomp.json` export.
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

### Distributed Systems & Storage

- [**raft-kv-jepsen**](https://github.com/naufalandya/raft-kv-jepsen) — Raft consensus replicated KV store with ReadIndex linearizable reads, log snapshots, deterministic network-partition chaos injection, and a linearizability history verifier.
- [**lsm-storage-engine**](https://github.com/naufalandya/lsm-storage-engine) — Crash-safe on-disk LSM-Tree KV engine with CRC32 WAL torn-write recovery, immutable SSTables, Bloom filters (`99.1%` missing-key disk skip), leveled compaction, and MVCC snapshots.
- [**crdt-sync-engine**](https://github.com/naufalandya/crdt-sync-engine) — Delta-state CRDT replication (`GCounter`, `PNCounter`, add-wins `ORSet`, HLC `LwwRegister`, `MvRegister`) with Merkle anti-entropy gossip (`92.9%` wire reduction across 5 WAN regions).
- [**retry-storm-breaker**](https://github.com/naufalandya/retry-storm-breaker) — Metastable retry-storm defense combining Gradient2 adaptive concurrency limits, SRE retry budgets, tail-at-scale hedged requests, and CoDel priority load shedding.
- [**saga-outbox-orchestrator**](https://github.com/naufalandya/saga-outbox-orchestrator) — Transactional outbox relay with idempotent consumer inbox, durable reverse-compensating saga engine, and Kleppmann fencing-token lease coordinator.
- [**consistent-hash-sharder**](https://github.com/naufalandya/consistent-hash-sharder) — Google Bounded-Load consistent hashing (`1.25x` hot-key cap under Zipfian skew), Rendezvous (HRW) routing, and a zero-downtime dual-write live shard rebalancer.
- [**ledger-guard**](https://github.com/naufalandya/ledger-guard) — Deterministic double-entry financial invariant verifier (zero floating-point math), idempotency/replay gate, and Ed25519-signed dry-run diff service for automated workflows.
- [**kartika-nexus**](https://github.com/naufalandya/kartika-nexus) — High-throughput telemetry ingestor, ClickHouse/DuckDB analytics, and Kuzu graph correlation console.
- [**aether-federated-grid-intelligence**](https://github.com/naufalandya/aether-federated-grid-intelligence) — Multi-protocol energy telemetry normalizer (Modbus RTU, DLMS/COSEM, MQTT) and Qdrant vector anomaly engine.
