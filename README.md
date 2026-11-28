# AgentOps: Operation ShieldWall — Enterprise AI Agent Security & Observability

Hands-on implementation of a **4-layer Defense-in-Depth AI Agent architecture** built at **Google DevFest Singapore 2026** (*Architecting for the Agentic Era*), adapted and hardened with production patterns for regulated financial services environments.

> **Attribution:** Based on the DevFest Singapore 2026 workshop [DivyaGe/devfest2026-agentops](https://github.com/DivyaGe/devfest2026-agentops) by Divya Gehlot (GDE, Google Cloud) and the Google Cloud Codelab *Build a Secure Agent with Model Armor and Identity*.

---

## Architecture Overview (4-Layer Defense-in-Depth)

```text
[ User Prompt ]
       │
       ▼
1. Runtime Perimeter — Model Armor (ADK before_model_callback)
   • Screens prompt injections, jailbreaks, Sensitive Data Protection (SDP), harmful content
   • MATCH_FOUND ──► Circuit-breaker block ($0.00 LLM token cost, 0 tool calls)
       │ Clean Prompt
       ▼
2. ADK Agent (Gemini 3.8 Flash) + Dedicated Non-Human Agent Identity
   • Unique IAM Principal per agent (eliminates shared Service Account blast radius)
       │ Governed Tool Call
       ▼
3. BigQuery Remote MCP Server (OneMCP) + Deterministic Least-Privilege IAM
   • [✔ ALLOWED] customer_service dataset (orders, customers, products)
   • [✘ DENIED ] admin.audit_log (deterministically blocked at GCP IAM data plane)
       │ Tool Result
       ▼
4. Egress Guardrail & Observability — Model Armor (after_model_callback) + Cloud Trace
   • Output PII sanitization + OpenTelemetry GenAI span waterfalls & log correlation
```

---

## Key Implementation & Production Hardening Highlights

Beyond completing the baseline workshop, this repository includes practical fixes and enterprise-hardening improvements identified during live deployment and red-teaming on Vertex AI Agent Engine:

1. **Dual-Region Routing Fix (`agent/guards/model_armor_guard.py`):**
   - Decoupled Model Armor's regional endpoint (`MODEL_ARMOR_LOCATION=us-central1`) from Gemini's global model endpoint (`GOOGLE_CLOUD_LOCATION=global`) to prevent `NameResolutionError` on `modelarmor.global.rep.googleapis.com`.
2. **Fail-Closed Guardrail Option (`MODEL_ARMOR_FAIL_CLOSED`):**
   - Added configurable **fail-closed** enforcement on Model Armor API errors (`MODEL_ARMOR_FAIL_CLOSED=true` by default) so a transient guardrail timeout or misconfiguration never lets an unscreened prompt fall through to the LLM in regulated environments.
3. **Model Armor Callbacks Active (`agent/agent.py`):**
   - Enabled both `before_model_callback` (ingress screening) and `after_model_callback` (egress PII protection) directly on the ADK `LlmAgent`.
4. **Verified End-to-End Telemetry & Red-Teaming:**
   - Verified perimeter prompt-injection blocking via ADK Dev UI and **Cloud Trace / OpenTelemetry**: blocked attacks terminate at `invoke_agent` with **zero downstream `call_llm` or BigQuery MCP spans** (`$0.00` inference cost).
   - Validated **Agent Identity** dataset-level isolation (`READER` scoped strictly to `customer_service`, verified zero access on `admin`).
   - Documented why default SDP infoTypes require **jurisdiction-specific PII templates** (e.g., NRIC, HKID, IBAN, SSN) before production sign-off in multi-market banking.

---

## Repository Structure

- `secure-customer-service-agent/agent/` — Hardened ADK agent, Model Armor callbacks, and BigQuery MCP toolset
- `secure-customer-service-agent/setup/` — GCP API, BigQuery dataset, and Model Armor template automation
- `secure-customer-service-agent/scripts/` — Functional verification and 4-category automated red-team test suite (`red_team_tests.py`)
- `secure-customer-service-agent/deploy.py` — Vertex AI Agent Engine + Agent Identity deployment automation
- `secure-customer-service-agent/README.md` — Full step-by-step workshop instructions

---

## Quick Start

See [secure-customer-service-agent/README.md](./secure-customer-service-agent/README.md) for the full setup walkthrough. Ensure you never commit `set_env.sh` or `agent/.env` (excluded via `.gitignore`).
