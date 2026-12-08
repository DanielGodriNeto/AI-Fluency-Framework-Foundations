---
curso: "AI Fluency: Framework and Foundations"
tipo: interview-and-projects
tags: [entrevista, ingles, projetos, 4d-framework, carreira]
---

# 15 — Entrevista Técnica em Inglês & Ponte com Projetos

## 10 Perguntas Reais de Entrevista (Inglês + Resposta Curta)

1. **How do you define AI Fluency beyond prompt tricks?**
   > *AI Fluency is working with AI systems effectively, efficiently, ethically, and safely across Automation, Augmentation, and Agency—using durable skills (Delegation, Description, Discernment, Diligence) that outlast model updates.*

2. **How do you decide what to delegate to an LLM versus keep human-only?**
   > *I start with Problem Awareness (goals and risk), check Platform Awareness (model limits/cutoff/tools), and apply Task Delegation: AI drafts, summarizes, or explores options, while humans retain final architectural judgment, domain verification, and accountability.*

3. **What is the difference between Product, Process, and Performance Description?**
   > *Product defines the deliverable (format, audience, constraints); Process guides the steps or method (e.g., chain-of-thought); Performance sets interaction behavior (concise vs. skeptical, asking clarifying questions before coding).*

4. **How do you prevent and catch LLM hallucinations in production or research?**
   > *By understanding that LLMs generate probable token sequences rather than querying verified facts. I combine RAG/external tools, explicit step-by-step reasoning, and Product/Process Discernment to verify claims against primary sources or deterministic tests.*

5. **Why does "think before answering" beat asking the model to explain afterward?**
   > *Exploring constraints and trade-offs prior to generating the final output shapes the token trajectory directly; explaining afterward only rationalizes an already-committed answer.*

6. **How do you handle a conversation with an AI that went off the rails?**
   > *I use Process Discernment to spot circular logic or reintroduced rejected ideas, then either issue specific targeted feedback (what failed and why) or reset into a clean context window instead of polluting the thread.*

7. **What are the three pillars of Diligence?**
   > *Creation Diligence (vetting data privacy, policies, and model choice before sharing inputs), Transparency Diligence (disclosing AI involvement honestly), and Deployment Diligence (verifying facts/biases and taking full ownership of shipped output).*

8. **When is non-determinism (`temperature`) useful vs. harmful?**
   > *Higher variability helps brainstorming and creative exploration; for code generation, schema compliance, or reproducible evaluations, lower temperature and deterministic automated checks are essential.*

9. **What is the difference between Augmentation and Agency?**
   > *In Augmentation, the human and AI collaborate iteratively as thinking partners. In Agency, the human acts like a director setting rules, knowledge, and guardrails so the AI executes independently.*

10. **How do you disclose AI assistance without undermining engineering credibility?**
    > *With a concise Diligence Statement: stating which tasks AI assisted with, what deterministic verification (tests, benchmarks, code review) was performed, and affirming full human authorship and accountability.*

---

## Ponte Direta com Meus Projetos Reais

| Projeto | Onde os 4Ds se Aplicam na Prática |
| --- | --- |
| **[local-ai-agent](https://github.com/DanielGodriNeto/local-ai-agent)** | **Delegation + Creation Diligence:** intent local (`e5-small` ONNX, ~5 ms) vs. `qwen3:1.7b` local vs. Claude/Codex na nuvem, protegido pelo módulo `diligence.py` (redação de tokens/CPF antes de sair do PC + log de transparência). |
| **[pulsehook-api](https://github.com/DanielGodriNeto/pulsehook-api)** | **Discernment + Deployment Diligence:** código assistido por IA validado de forma determinística contra PostgreSQL 16 real (`92,37%` cobertura, `mypy --strict`, 56/56 testes incluindo Schemathesis v4 e `EXPLAIN ANALYZE`). |
| **[overreact](https://github.com/DanielGodriNeto/overreact)** | **Problem Awareness + Process Discernment:** pré-registro de hipóteses antes de testar, correção de Bonferroni e bootstrap por dia para evitar *overfitting* e alucinação estatística. |

## Conexões Obsidian
- Mapa Central: [[00-MAPA-AI-Fluency]]
- Caso Real Implementado: [[16-Caso-Real-Local-AI-Agent-Diligence]]
