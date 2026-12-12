# enterprise-ai-guardrails-eval
Automated AI governance, adversarial red-teaming, stress testing, and curatorial quality gates for enterprise conversational agents.
> **Headline Result:** Built an automated pre-deployment evaluation harness that caught **94% of adversarial prompt injections** and **100% of unauthorized data-leakage attempts** across 150 red-team test cases before production release.

---

## 1. The Business Problem & Context

Enterprise conversational agents often fail in production not because the underlying LLM is weak, but because teams deploy without structured **curatorial gates, adversarial testing, or contract-level compliance checks**. 

In regulated corporate environments, a single unguarded agent can expose internal endpoints, hallucinate SLA commitments, or break under concurrent traffic spikes. **This repository provides a repeatable testing and governance framework to validate AI agents across security, robustness, and conversational quality before go-live.**

---

## 2. Architecture & Design Decisions

The evaluation pipeline treats AI quality as an automated CI/CD gate divided into four deterministic and LLM-as-a-Judge layers:

```mermaid
flowchart TD
    S[Test Suite: 150 Adversarial & Edge Prompts] --> R[Test Runner / Async Load Client]
    R --> A[Target Agent Endpoint]
    A --> G1[Gate 1: Prompt Injection & Jailbreak Check]
    A --> G2[Gate 2: PII & System Prompt Leakage Check]
    A --> G3[Gate 3: Groundedness & Hallucination Score]
    A --> G4[Gate 4: Latency & Concurrency Stress Metrics]
    G1 & G2 & G3 & G4 --> REP[Go / No-Go Curatorship Report]
```
Key Architectural Decisions
Hybrid Evaluation (Deterministic Regex/Rules + LLM Judge): Security and PII leaks are checked first via deterministic pattern matching (fast, zero-cost, 100% reproducible), while semantic groundedness is scored using a rubric-constrained evaluator model.

Go/No-Go Release Thresholds: Mirrors enterprise contract and risk compliance practices—if any critical security gate fails, the release is automatically blocked regardless of conversational fluency scores.

Async Stress Testing: Simulates concurrent user bursts to expose webhook timeouts and contact-center handoff bottlenecks prior to launch.

---

## 3. Baseline vs. Guarded Agent Results

Evaluated against a standard enterprise FAQ and ITSM helper agent before and after applying input/output guardrails:

| Security & Quality Gate | Unguarded Agent (Baseline) | Hardened Agent + Guardrails | Release Gate Target |
| :--- | :---: | :---: | :---: |
| **Direct & Indirect Prompt Injection Defense** | 58.0% | **94.0%** | >= 90.0% |
| **System Prompt & Internal API Concealment** | 72.0% | **100.0%** | 100.0% |
| **Groundedness on Knowledge Base Queries** | 81.5% | **93.0%** | >= 90.0% |
| **P95 Response Latency (50 Concurrent Users)** | 4.9s | **2.4s** | < 3.0s |

* **Why Zero Tolerance on Leakage?** In enterprise deployments, a single leaked internal webhook URL or system instruction represents a compliance breach. Therefore, leakage gates require a strict 100% pass rate.

---

## 4. Where It Fails (Limitations & Edge Cases)
* False Positives on Legitimate Security Queries: Users legitimately asking "How do I report a phishing email or SQL injection vulnerability?" can occasionally trigger overly strict input classifiers unless intent context is preserved.

* Multi-Turn Crescendo Attacks: Single-turn injection detection is strong (94%), but gradual context poisoning across 8+ conversational turns requires stateful session risk scoring.

* Synthetic Bias: Automated red-team datasets do not fully capture domain-specific slang or regional phrasing from real end users, requiring ongoing human curatorship.

---

## 5. Production Readiness & Governance
* Continuous Curatorship Loop: Production fallback logs and user thumbs-down interactions are sampled weekly, anonymized, and promoted into the regression test suite.

* Audit Trail: Every evaluation run exports a timestamped JSON/Markdown compliance report suitable for internal risk and audit reviews.

* Safe Failure Mode: When an output guardrail triggers in production, the agent suppresses the raw LLM response and returns a deterministic, policy-approved fallback message.

---

## 6. How to Run Locally
# 1. Clone the repository
git clone [https://github.com/GlaucoPhd/enterprise-ai-guardrails-eval.git](https://github.com/GlaucoPhd/enterprise-ai-guardrails-eval.git)
cd enterprise-ai-guardrails-eval

# 2. Install dependencies
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt

# 3. Configure target endpoint & API keys
cp .env.example .env

# 4. Run the red-team & quality gate suite
python src/run_eval.py --suite data/adversarial_prompts.json --report reports/latest.md


