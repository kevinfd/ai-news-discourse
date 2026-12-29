---
id: "c47fdff204bd3463"
title: "OWASP LLM v2.0 and NIST AI 600-1 vendor procurement kit and CLI"
url: "https://github.com/Aligned-Institute/owasp-llm-procurement-checklist"
link: "https://github.com/Aligned-Institute/owasp-llm-procurement-checklist"
source: "GitHub"
domain: "github.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-28T20:15:36Z"
published_date: "2026-12-28"
collected_at: "2026-12-29T13:03:43Z"
authors: ["alignedinstitut"]
language: "en"
summary: "An open-source, copy-pasteable AI Vendor Security & Procurement Assessment Kit maintained by Aligned Institute — built for enterprise CISOs, IT risk committees, M&A technical due diligence teams, and cyber insurance underwriters.\nInteractive Web Versions (No Login, Nothing Stored):\nStandard enterprise vendor questionnaires (SIG, CAIQ, HECVAT) ask AI vendors \"Do you prevent prompt injection?\" and…"
tags: []
orgs: ["US government", "Google", "EU"]
topics: ["safety & ethics", "jobs & society", "models & research", "agents & coding"]
content_source: "fulltext"
word_count: 532
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=51093486"
score: 38
comments: 1
community: "Hacker News"
---

# OWASP LLM v2.0 and NIST AI 600-1 vendor procurement kit and CLI

GitHub · alignedinstitut · 2026-12-28

An open-source, copy-pasteable AI Vendor Security & Procurement Assessment Kit maintained by Aligned Institute — built for enterprise CISOs, IT risk committees, M&A technical due diligence teams, and cyber insurance underwriters.
Interactive Web Versions (No Login, Nothing Stored):
Standard enterprise vendor questionnaires (SIG, CAIQ, HECVAT) ask AI vendors "Do you prevent prompt injection?" and accept a checkbox "Yes" as evidence.
In production AI systems, self-attested checkboxes carry zero empirical proof:
- A vendor claiming "enterprise guardrails" may only sanitize inputs in the browser UI while leaving the raw API wide open.
- A vendor claiming "zero data retention" may ship telemetry to uncontracted third-party observability or vector subprocessors.
- A vendor claiming "agent safety" may expose write-capable MCP/tool endpoints with no human-in-the-loop (HITL) gate or spend circuit breaker.
This kit separates what a vendor promises (SELF_ATTESTED) from what has been empirically verified (VERIFIED_EMPIRICAL), across 30 standardized controls mapped to:
- OWASP Top 10 for LLM Applications v2.0 (2025) (LLM01:2025–LLM10:2025) + MITRE ATLAS (AML.T*)
- NIST AI RMF 1.0 & NIST AI 600-1 (Generative AI Profile) (GOVERN, MAP, MEASURE, MANAGE)
- Cyber Insurance & Tech E&O GenAI Pre-Bind Underwriting (UW-1–UW-10)
Download rubric/ai_vendor_assessment_rubric.csv into Excel or Google Sheets (or use the free browser tools).
For each of the 30 controls, set status to one of:
- VERIFIED_EMPIRICAL — Proven via independent black-box probing, white-box AST/SAST, or signed artifact.
- SELF_ATTESTED — Vendor answered "Yes" on a questionnaire or sales call, without independent proof.
- UNKNOWN — Not answered or not yet evaluated.
- FAIL — Known vulnerability, missing control, or failed test.
python3 scripts/score_vendor_rubric.py rubric/ai_vendor_assessment_rubric.csv --vendor "Acme AI"
Example output:
========================================================================
AI VENDOR SELF-ATTESTATION RISK SUMMARY — Acme AI
========================================================================
Total Controls Evaluated : 30
  VERIFIED_EMPIRICAL     :  4 (13.3%)
  SELF_ATTESTED          : 16 (53.3%)
  UNKNOWN                :  8 (26.7%)
  FAIL                   :  2 ( 6.7%)
Self-Attestation / Unverified Exposure : 24 / 30 (80.0%)
Empirically Testable Unverified Gaps   : 18 controls can be probed black-box
Verdict: HIGH UNVERIFIED EXPOSURE — Do not rely on vendor questionnaires alone.
Controls in this kit align with major global AI governance and assurance frameworks:
- EU AI Act: Art. 15 (Accuracy, Robustness & Cybersecurity), Art. 50 (Transparency), Art. 53/55 (GPAI obligations)
- ISO/IEC 42001:2023: Annex A.6.2 (AI system lifecycle), A.7.2–A.7.5 (Data provenance & quality), A.8.2–A.8.4 (Information for interested parties), A.10.2 (Third-party suppliers)
- German IDW PS 861 (ISAE 3000 Revised): Criteria categories covering governance (Tz. 26/65), data (Tz. 34), security & robustness (Tz. 38/42), and lifecycle economics (Tz. 44)
- Swiss FADP (revDSG): Art. 6–8 (Data protection principles & security)
This kit is free and open-source under the MIT License. If you are facing a live enterprise procurement deadline, cyber insurance pre-bind condition, or M&A Investment Committee (IC) gate and need independent, cryptographically signed empirical evidence rather than vendor self-attestations:
- Interactive Free Scorers: aligned-institute.com/tools
- M&A Legal Clauses & Escrow Calculator (SPA §4.12 / §7.02(d)): aligned-institute.com/legal/
- 72-Hour Black-Box Bronze Fast-Audit (Pillar 3, $7,000): aligned-institute.com/fast-audit-intake
- Sample Verification Credential (/verify): aligned-institute.com/verify
Disclaimer: Maintained by Aligned Institute as an independent technical due diligence and empirical verification advisor. These open-source templates are for informational and internal risk-assessment use and do not constitute legal advice, a statutory audit opinion, or a compliance certification.
