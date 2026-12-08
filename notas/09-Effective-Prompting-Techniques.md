---
curso: "AI Fluency: Framework and Foundations"
modulo: "Deep Dive 2: Effective prompting techniques"
aula: 9
duracao_min: 15
video: "https://youtu.be/2YCaBqP8muw"
tags: [prompting, few-shot, chain-of-thought, description, tecnicas]
---

# 09 — Effective prompting techniques

> **Vídeo da aula (YouTube):** https://youtu.be/2YCaBqP8muw  
> **Duração:** 15 min · **Módulo:** Deep Dive 2: Effective prompting techniques

## Objetivos da Aula
- Entender o que é *prompt engineering* como aplicação prática da competência **Description**.
- Aplicar **6 técnicas fundamentais** + a "arma secreta" de cocriação de prompts.
- Diagnosticar e refinar prompts quando a resposta não atende ao esperado.

## Resumo da Transcrição
*Prompt engineering* é simplesmente projetar instruções claras para sistemas de IA, unindo boa comunicação humana com explicitude extra (a IA não infere o não dito e tem *context window* limitada).

### As 6 Técnicas Fundamentais de Prompting
1. **Give context (Dar contexto):** explique *o quê*, *por quê*, *quem é você* e *como usará a resposta* (ex.: nível técnico, público, região, horizonte temporal).
2. **Show examples (*Few-shot / n-shot prompting*):** quando o estilo é difícil de explicar em abstrato, mostre 2+ exemplos diversos de entrada → saída desejada. (Dica: tente primeiro sem exemplos; adicione se precisar calibrar padrão).
3. **Specify output constraints (Especificar restrições de saída):** defina formato, tamanho, seções obrigatórias, linguagem de programação, paleta ou layout.
4. **Break complex tasks into steps (*Chain-of-Thought* guiado):** liste etapas explícitas quando o método importar ou depender da sua experiência de domínio (ex.: 1. identificar top produtos → 2. comparar com trimestre anterior → 3. destacar anomalias → 4. sugerir causas).
5. **Ask the AI to think first (Pedir para pensar antes de responder):** dê espaço para considerar fatores, restrições e abordagens *antes* de entregar a resposta final (modelos *extended thinking* fazem isso nativamente, mas pedir explicitamente ajuda em outros cenários e revela onde o raciocínio pode desviar).
6. **Define role, style, or tone (Definir papel, estilo ou tom):** determine quem a IA representa e para quem fala (ex.: "professor de ciências explicando para uma criança de 10 anos" ou "especialista em UX revisando acessibilidade").

### A "Arma Secreta" + Refinamento Iterativo
- **Peça ajuda à própria IA para melhorar seu prompt:** explique sua meta e peça que o Claude redija ou refine o prompt ideal (*meta-prompting*).
- **Quando a resposta falhar:**
  - Peça 3 variações ou outro formato (ex.: tabela ou *artifact* interativo).
  - Para fatos, pergunte o nível de confiança (*"How confident are you?"*).
  - **Reinicie a conversa (*reset*):** às vezes abrir um chat limpo funciona melhor do que tentar consertar um contexto contaminado.
- **Erros comuns a evitar:** achar que a IA lê mentes, sobrecarregar um único prompt com tarefas desconexas, ser vago sobre critérios de sucesso e não dar feedback.

## Mapa Conceitual da Aula
```mermaid
flowchart TD
    PT["6 Técnicas de Prompting"] --> T1["1. Contexto (O quê/Por quê/Quem)"]
    PT --> T2["2. Exemplos (Few-shot)"]
    PT --> T3["3. Restrições de Saída"]
    PT --> T4["4. Quebra em Passos (CoT)"]
    PT --> T5["5. Pensar Antes de Responder"]
    PT --> T6["6. Papel, Estilo e Tom"]
    PT --> SW["Arma Secreta: Meta-prompting + Reset quando travar"]
```

## Questões Simuladas (Baseadas na Transcrição)

1. **Por que pedir à IA que "pense antes de responder" aumenta a qualidade do resultado em tarefas complexas?**
   - A) Porque explica o raciocínio *antes* de gerar a resposta final, permitindo explorar restrições e alternativas em vez de tentar justificar um erro depois.
   - B) Porque aumenta permanentemente a janela de contexto.
   - C) Porque substitui a necessidade de verificar fatos (*Diligence*).
   > **Resposta:** **A**. Pensar antes de agir melhora a geração; justificar depois apenas racionaliza a resposta já escrita.

2. **Qual técnica é conhecida tecnicamente como *few-shot prompting*?**
   - A) Dar à IA uma lista de restrições de tamanho em palavras.
   - B) Mostrar exemplos concretos do formato/estilo de entrada e saída esperado.
   - C) Reiniciar a conversa quando ela sai dos trilhos.
   > **Resposta:** **B**. *Few-shot* consiste em fornecer *n* exemplos representativos para o modelo emular o padrão.

## Conexões Obsidian
- Anterior: [[08-A-Closer-Look-at-Description]]
- Próxima: [[10-A-Closer-Look-at-Discernment]]
- Relacionadas: [[CHEATSHEET-AI-Fluency]], [[11-The-Description-Discernment-Loop]]
