# Multi-Agent "Maker-Checker" Adversarial Compliance Pipeline

An automated, compliance-first email triage and auditing workflow built with **Make.com**, **Google Gemini API**, **JSON Schema Parsing**, and **Google Workspace**.

## System Architecture
To prevent AI hallucinations and unauthorized policy exceptions in regulated operations, this workflow enforces a two-agent adversarial verification loop:

1. **Intake & Policy Grounding:** `Gmail` captures incoming service requests while `Google Docs` retrieves the latest Standard Operating Procedure (SOP).
2. **Agent 1 — The Maker (`Gemini Flash Latest`):** Generates a proposed customer resolution.
3. **Agent 2 — Red-Team Compliance Auditor (`Gemini Flash Latest`):** Independently audits Agent 1's output against official SOP rules and returns a strict JSON payload (`approved`, `risk_score`, `violation_reason`).
4. **Deterministic Routing (`Parse JSON` + `If-Else Router`):**
   * **Compliant (`approved = true` AND `risk_score < 25`):** Routes to `Gmail` to stage a ready-to-send draft.
   * **Policy Breach (`risk_score >= 25`):** Automatically blocks the draft (`0` drafts created) and logs the full audit trail with risk scoring into `Google Sheets`.

## Workflow Blueprint
* Download or inspect the Make.com scenario configuration: [`Integration Gmail, Google Docs, Google Gemini AI, JSON, Flow Control, Google Sheets.blueprint.json`](<./Integration Gmail, Google Docs, Google Gemini AI, JSON, Flow Control, Google Sheets.blueprint.json>)

## Execution & Audit Proof

### 1. Adversarial Routing Canvas (Make.com)
![Maker-Checker Workflow Canvas](./QA.PNG)

### 2. Automated Compliance & SLA Audit Log (Google Sheets)
![Google Sheets Audit Log](<./Blocked Draft.PNG>)
