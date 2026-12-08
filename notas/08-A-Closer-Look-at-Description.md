---
curso: "AI Fluency: Framework and Foundations"
modulo: "Description"
aula: 8
duracao_min: 15
video: "https://youtu.be/DmgujoZ1mmk"
tags: [description, product-description, process-description, performance-description]
---

# 08 — A closer look at Description

> **Vídeo da aula (YouTube):** https://youtu.be/DmgujoZ1mmk  
> **Duração:** 15 min (vídeo de 4 min + exercício *Bad Prompt Makeover*) · **Módulo:** Description

## Objetivos da Aula
- Comunicar intenções com clareza e propósito a sistemas de IA.
- Dominar os três tipos de descrição: **Product**, **Process** e **Performance Description**.

## Resumo da Transcrição
**Description** é construir uma ponte entre suas intenções e as capacidades da IA. Sistemas de IA **não leem mentes**, nem são "bancos de dados ou máquinas de venda automática": são sistemas interativos que mudam de comportamento conforme o ambiente de pensamento que você cria.

### Os 3 Pilares da Descrição
1. **Product Description (Descrição do Produto):**
   - Definir claramente **o que** você quer que a IA produza ou entregue: contexto, objetivo exato, formato de saída, público-alvo e estilo.
   - Analogia: a diferença entre pedir "faz um jantar" vs. entregar a receita completa com ingredientes e restrições.
2. **Process Description (Descrição do Processo):**
   - Guiar **como** a IA deve abordar e executar o pedido (às vezes tão importante quanto o resultado final).
   - Pode assumir forma de manual geral, passo a passo (*cookbook*), demonstração por exemplos, ordem de análise ou dados específicos a consultar.
3. **Performance Description (Descrição de Performance / Comportamento):**
   - Definir **como a IA deve se comportar** na colaboração com você:
     - Explorar várias opções vs. convergir para uma resposta?
     - Desafiar suas suposições vs. seguir seu direcionamento?
     - Ser concisa ou detalhada? Explicar o porquê ou entregar direto?

## Exercício da Aula — *Bad Prompt Makeover*
- Pedir ao Claude prompts mal escritos para você reescrever aplicando **Product + Process + Performance Description** e comparar antes/depois; depois inverter os papéis.

## Mapa Conceitual da Aula
```mermaid
flowchart TD
    DESC["Description (Ponte Intenção → IA)"] --> P1["Product Description<br/>O quê, formato, público, estilo"]
    DESC --> P2["Process Description<br/>Passos, método, exemplos"]
    DESC --> P3["Performance Description<br/>Postura, concisão, desafio"]
```

## Questões Simuladas (Baseadas na Transcrição)

1. **O que caracteriza "Product Description" dentro da competência Description?**
   - A) Definir se a IA deve ser concisa ou questionadora durante o bate-papo.
   - B) Definir claramente o que você quer que a IA crie ou forneça (formato, público, estilo e requisitos de saída).
   - C) Avaliar se o texto gerado contém erros factuais.
   > **Resposta:** **B**. *Product Description* especifica o entregável esperado.

2. **Qual é a diferença entre *Process Description* e *Performance Description*?**
   - A) *Process* guia o método/passos para resolver a tarefa; *Performance* define o estilo comportamental e comunicativo da interação com você.
   - B) *Process* é usado apenas para código Python e *Performance* para velocidade da GPU.
   - C) Não existe diferença entre os dois.
   > **Resposta:** **A**. *Process* = método de trabalho da tarefa; *Performance* = postura de colaboração/comunicação com o usuário.

## Conexões Obsidian
- Anterior: [[07-Project-Planning-and-Delegation]]
- Próxima: [[09-Effective-Prompting-Techniques]]
- Relacionadas: [[10-A-Closer-Look-at-Discernment]], [[11-The-Description-Discernment-Loop]]
