---
curso: "AI Fluency: Framework and Foundations"
modulo: "Deep Dive 1: What is Generative AI?"
aula: 4
duracao_min: 6
video: "https://youtu.be/RyvXxApfHkk"
tags: [generative-ai, llm, transformers, scaling-laws, context-window]
---

# 04 — Generative AI fundamentals

> **Vídeo da aula (YouTube):** https://youtu.be/RyvXxApfHkk  
> **Duração:** 6 min · **Módulo:** Deep Dive 1: What is Generative AI? (Part 1)

## Objetivos da Aula
- Definir IA Generativa e diferenciá-la de outros tipos tradicionais de IA.
- Reconhecer os pilares tecnológicos e o funcionamento básico dos LLMs (*Large Language Models*).

## Resumo da Transcrição (Drew Bent — Anthropic)
- **IA Tradicional vs. IA Generativa:** a IA tradicional analisa e categoriza dados existentes (ex.: classificar um e-mail como spam ou não spam). A **IA Generativa** cria conteúdo novo que não existia antes (ex.: redigir um e-mail inédito).
- **LLMs (Large Language Models):** modelos como o Claude são chamados *language models* porque preveem e geram linguagem humana, e *large* por possuírem bilhões de **parâmetros** (valores matemáticos ajustados no treino).

### Os 3 Avanços que Tornaram os LLMs Possíveis
1. **Arquitetura Transformer (2017):** permitiu processar sequências de texto mantendo relações entre palavras ao longo de passagens extensas.
2. **Explosão de dados digitais:** sites, repositórios de código e textos diversos formando a matéria-prima do aprendizado.
3. **Poder computacional massivo:** GPUs, TPUs e clusters distribuídos viabilizaram treinos antes impossíveis.
- A combinação dos três revelou as **Scaling Laws**: quanto maiores o modelo, os dados e a computação, mais previsível é o ganho de desempenho — além do surgimento de **capacidades emergentes** não programadas explicitamente (como raciocinar passo a passo ou adaptar-se com poucos exemplos).

### Como o Treinamento e a Inferência Funcionam
1. **Pre-training:** o modelo analisa bilhões de textos prevendo qual palavra/token vem a seguir, construindo um mapa estatístico complexo de linguagem e conhecimento.
2. **Fine-tuning (pós-treino):** aprende a seguir instruções, ser útil e evitar conteúdo nocivo, usando feedback humano e aprendizado por reforço (*Helpful, Honest, Harmless* na Anthropic).
3. **Inferência / Prompting:** ao receber um *prompt*, o LLM **não consulta respostas prontas em banco de dados** — ele gera texto estatisticamente a partir do contexto atual.
4. **Context Window (Janela de Contexto):** funciona como a **memória de trabalho** da IA (inclui seus prompts, respostas anteriores e arquivos da conversa). Sem ferramentas externas como busca web, o modelo não enxerga nada fora dela.

### Três Forças Principais da IA Generativa Moderna
1. Processamento de vastos volumes de informação no treino.
2. **In-context learning:** adaptação a novas tarefas apenas com instruções ou exemplos no prompt, sem retreinar.
3. **Capacidades emergentes** derivadas da escala.

## Mapa Conceitual da Aula
```mermaid
flowchart LR
    T["Transformer (2017)"] --> S["Scaling Laws<br/>(Capacidades Emergentes)"]
    D["Dados Digitais"] --> S
    C["Compute (GPUs/TPUs)"] --> S
    S --> PT["Pre-training<br/>(Predição de token)"]
    PT --> FT["Fine-tuning<br/>(HHH + Instruções)"]
    FT --> INF["Inferência na Context Window<br/>(Memória de Trabalho)"]
```

## Questões Simuladas (Baseadas na Transcrição)

1. **O que melhor descreve a "Context Window" de um LLM?**
   - A) O banco de dados permanente onde todas as respostas ficam pré-gravadas.
   - B) A memória de trabalho do modelo, limitada ao que cabe na interação atual (prompts, respostas e documentos anexados).
   - C) A velocidade da GPU usada no pré-treinamento.
   > **Resposta:** **B**. A *context window* delimita tudo o que o modelo consegue considerar em uma única interação sem ferramentas externas.

2. **Durante o *pre-training*, qual tarefa fundamental o LLM executa para aprender linguagem e conceitos?**
   - A) Buscar respostas em um índice do Google.
   - B) Prever o que vem a seguir em sequências de bilhões de textos.
   - C) Executar regras manuais *if/else* escritas por programadores.
   > **Resposta:** **B**. O pré-treino consiste em prever a continuação estatística do texto em grande escala.

## Conexões Obsidian
- Anterior: [[03-The-4D-Framework]]
- Próxima: [[05-Capabilities-and-Limitations]]
- Relacionadas: [[06-A-Closer-Look-at-Delegation]], [[00-MAPA-AI-Fluency]]
