# 🦵 Appeals Co-Writer

> Can an LLM generate insurance appeal letters while maintaining factual grounding to clinical evidence, and how can we systematically measure that reliability?

A portfolio project exploring the intersection of Healthcare, Retrieval-Augmented Generation (RAG), LLM Evaluation, and Clinical Decision Support.

The goal is not merely to generate insurance appeal letters, but to build a transparent system that:

- Evaluates payer eligibility criteria
- Retrieves supporting coverage policies and clinical evidence
- Generates evidence-grounded appeal letters
- Measures reliability, grounding, and hallucination rates
- Surfaces the gap between clinical merit and coverage eligibility

---

## ✨ Project Motivation

Healthcare providers spend significant time appealing insurance denials.

An appeal often requires demonstrating two different things:

1. **Coverage Eligibility**  
   Does the patient's case satisfy the insurer's published requirements?

2. **Clinical Merit**  
   Is the requested procedure supported by accepted medical evidence and specialty guidelines?

This project explores whether Large Language Models can assist in this process while remaining transparent, explainable, and trustworthy.

---

## 🏥 Initial Scope

Version 1 focuses on:

### Procedure
**Total Knee Arthroplasty (TKA)**

### Payer
**Aetna**

### Clinical Guidance
**American Academy of Orthopaedic Surgeons (AAOS)**

Rather than solving every denial scenario, the project intentionally narrows its focus to a single high-volume clinical workflow.

---

## 🧠 System Overview

```text
Patient Case
      │
      ▼
Criteria Assessment
      │
      ▼
Evidence Retrieval
      │
      ▼
Appeal Generation
      │
      ▼
Reliability Evaluation
