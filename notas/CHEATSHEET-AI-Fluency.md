# CHEATSHEET — AI Fluency: Framework & Foundations (1 Página)

> **AI Fluency = Efetiva + Eficiente + Ética + Segura** (*Effective, Efficient, Ethical, Safe*)

---

## 1. Os 3 Modos de Colaboração
| Modo | O que é | Papel Humano | Ideal quando... |
| --- | --- | --- | --- |
| **Automation** | IA executa tarefa definida | Especifica o resultado | Escopo claro e repetível (resumo, rascunho, tradução) |
| **Augmentation** | Humano + IA pensam juntos | Cocriador / interlocutor | Problema aberto, arquitetura, brainstorm, pesquisa |
| **Agency** | IA age de forma autônoma | Diretor (define regras e limites) | Fluxos contínuos (triagem, agentes, NPCs dinâmicos) |

---

## 2. O Framework 4D (Competências & Subpilares)

| Competência | Pergunta-chave | 3 Subpilares | Foco principal |
| --- | --- | --- | --- |
| **1. Delegation** | *Quem faz o quê?* | **Problem Awareness** (clareza da meta) · **Platform Awareness** (forças/limites do modelo) · **Task Delegation** (divisão humano vs. IA) | Efetividade & Eficiência |
| **2. Description** | *Como comunicar?* | **Product** (o quê, formato, público) · **Process** (método, passos) · **Performance** (postura, concisão, tom) | Efetividade & Eficiência |
| **3. Discernment** | *Como avaliar?* | **Product** (precisão e valor da saída) · **Process** (lógica sem desvios/loops) · **Performance** (qualidade da interação) | Controle de qualidade |
| **4. Diligence** | *É responsável?* | **Creation** (escolha/privacidade/políticas) · **Transparency** (divulgar papel da IA) · **Deployment** (verificar fatos e assumir autoria) | Ética & Segurança |

---

## 3. Como LLMs Funcionam (Deep Dive 1)
- **Transformer (2017) + Dados + Compute → Scaling Laws** (capacidades emergentes).
- **Pre-training:** predição estatística do próximo token; **Fine-tuning:** seguir instruções com segurança (RLHF / HHH).
- **Não consulta banco de respostas:** gera texto probabilisticamente dentro da **Context Window** (memória de trabalho).
- **Limites críticos:** *Knowledge Cutoff*, **Alucinações**, limite FIFO da janela de contexto, **Não-determinismo** (`temperature`), acesso restrito a dados privados (mitigado com **RAG** e ferramentas).

---

## 4. As 6 Técnicas de Prompting + Arma Secreta (Deep Dive 2)
1. **Dar contexto:** o quê, por quê, quem é você, quem lê e como será usado.
2. **Mostrar exemplos (*few-shot*):** 2+ pares entrada → saída cobrindo variações de estilo.
3. **Especificar restrições:** formato, extensão, seções, linguagem, layout.
4. **Quebrar em etapas (*Chain-of-Thought* guiado):** ordem explícita de análise.
5. **Pedir para pensar antes:** explorar fatores e restrições *antes* da resposta final.
6. **Definir papel/tom/estilo:** quem a IA emula e nível de profundidade.
- **Arma secreta (*Meta-prompting*):** *"Quero alcançar [X]; me ajude a escrever um prompt melhor para isso."*
- **Quando travar:** peça 3 variações, mude o formato, pergunte confiança factual ou dê **reset** em conversa nova.

---

## 5. O Loop Diário + Checklist Pré-Publicação
```text
[Problem Awareness] → [Delegation] → ↻ [Description ↔ Discernment] → [Deployment Diligence]
```
- Antes de publicar/enviar: cheque fatos, remova dados sensíveis, revise vieses e inclua **Diligence Statement** quando aplicável.
