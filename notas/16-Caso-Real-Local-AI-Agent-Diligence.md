---
curso: "AI Fluency: Framework and Foundations"
tipo: real-project-case-study
aulas_aplicadas: [6, 12]
projeto: "local-ai-agent"
commits: ["9df8fed", "6370402"]
tags: [caso-real, local-ai-agent, diligence, delegation, python, pytest]
---

# 16 — Caso Real: Creation & Transparency Diligence no `local-ai-agent`

> **Baseado nas aulas:** [[06-A-Closer-Look-at-Delegation]] e [[12-A-Closer-Look-at-Diligence]]  
> **Repositório atualizado:** [`DanielGodriNeto/local-ai-agent`](https://github.com/DanielGodriNeto/local-ai-agent)  
> **Commits:** `9df8fed` (`diligence.py`) · `6370402` (`test_diligence.py`)

## Por que o `local-ai-agent`?
O `local-ai-agent` já decide localmente (via `multilingual-e5-small` ONNX) o que roda como **Automation** local (presets), o que vai para o modelo rápido offline (`qwen3:1.7b` via Ollama) e o que sobe para modelos na nuvem (Claude/Codex), além de capturar texto da tela via OCR sob demanda.

## O que foi Implementado (Baseado na Aula 12)
1. **Creation Diligence (`scan_sensitive` + `redact_sensitive` em `diligence.py`):**
   - Antes de enviar prompts ou texto capturado da tela para um modelo externo na nuvem, o guardião local detecta 7 classes de risco sem armazenar valores brutos:
     - Chaves OpenAI/Anthropic (`sk-...`), tokens GitHub (`ghp_...`/`gho_...`), chaves Google (`AIza...`), `Bearer` tokens, cabeçalhos `PRIVATE KEY`, atribuições de senha/segredo (`password=...`/`api_key=...`) e CPF.
   - A função `redact_sensitive(text)` substitui cada trecho sensível por `[REDACTED:<KIND>]` preservando o restante do contexto útil.
2. **Transparency Diligence (`build_diligence_entry`):**
   - Gera registro estruturado seguro para log (`agent.log.jsonl`) contendo `timestamp`, `delegation_mode`, `destination`, `is_local`, `findings_count`, `finding_kinds` e `redacted`, **nunca gravando o segredo original**.
3. **Verificação Determinística (`test_diligence.py`):**
   - Suíte `pytest` cobrindo zero falso-positivo em comandos normais de voz, detecção e mascaramento dos padrões e garantia de não vazamento no registro de auditoria (**4/4 testes passando em 0.07s**).

## Conexões Obsidian
- Aula base: [[12-A-Closer-Look-at-Diligence]]
- Entrevista & Projetos: [[15-Entrevista-Ingles-e-Projetos]]
- Mapa Central: [[00-MAPA-AI-Fluency]]
