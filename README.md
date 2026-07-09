AI Governance Compiliance Cage v2.0 (Lite)

Stop letting unpredictable, non-deterministic LLMs write directly to your database.

This repository demonstrates the core architecture of the Deterministic AI Governance Cage—a zero-trust, stateless sidecar middleware designed to catch AI hallucinations, schema adjustments, and prompt injection attacks before they hit your production data storage.

The Engineering Problem
OpenAI, Anthropic, and local LLMs are stochastic engines. They cannot guarantee strict data integrity. If a user bypasses an LLM's system prompt via injection and instructs the model to generate a payload mutating an account balance, a raw unprotected application framework will parse the JSON and write it directly to the database.

The Solution: The Peacemedia Steel Cage
We don't try to make AI models predictable. We build a deterministic wall around them. 

Our engine treats all AI output as an untrusted payload string, passing it through three layers of validation:

1. Strict Type/Schema Enforcement via isolated data structures.
2. Deterministic Risk Boundaries** (Hardcoded velocity limits, balance bounds).
3. Cryptographic Handshaking requiring explicit external trustee signatures.

---

Quickstart: Test the Local Telemetry Simulator

### 1. Install Dependencies
```bash
pip install pydantic==1.10.11
pip install fastapi==0.95.2
pip install uvicorn==0.22.0
requests==2.31.0

