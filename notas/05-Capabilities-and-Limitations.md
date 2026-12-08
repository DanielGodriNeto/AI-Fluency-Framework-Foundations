---
curso: "AI Fluency: Framework and Foundations"
modulo: "Deep Dive 1: What is Generative AI?"
aula: 5
duracao_min: 9
video: "https://youtu.be/W5cga7xipRI"
tags: [generative-ai, capabilities, limitations, hallucinations, rag, non-determinism]
---

# 05 — Capabilities & limitations

## Objetivos da Aula
- Identificar as principais capacidades e limitações da IA generativa atual para embasar decisões de delegação e verificação.

## Resumo da Transcrição
Entender forças e limites de um LLM é como conhecer um novo colega de equipe para colaborar melhor.

### Principais Capacidades
- **Versatilidade linguística:** redigir e-mails no seu tom, resumir relatórios longos, traduzir idiomas e explicar temas complexos sem retreino adicional.
- **Memória conversacional:** mantém o fio da conversa dentro da mesma sessão, lembrando prazos e detalhes citados antes.
- **Integração com ferramentas externas:** modelos modernos conectam-se a busca na web, leitura de arquivos e outros aplicativos para expandir seu alcance.

### Principais Limitações
1. **Knowledge Cutoff (Data de Corte):** o modelo não possui conhecimento inato após a data de corte do seu treinamento (ex.: nov/2024), exigindo ferramentas como *web search* para fatos recentes.
2. **Alucinações (*Hallucinations*):** como o treino não verifica todos os fatos e a geração é estatística, o modelo pode afirmar algo falso com total confiança e aparência plausível.
3. **Limite da Janela de Contexto:** ao exceder a capacidade da *context window*, informações antigas saem da memória (em geral FIFO — *first-in, first-out*).
4. **Não-determinismo:** perguntar a mesma coisa duas vezes pode gerar respostas diferentes devido à amostragem probabilística (ajustável via parâmetro `temperature`). Bom para *brainstorming*, requer atenção quando consistência estrita é crítica.
5. **Raciocínio complexo de múltiplos passos:** historicamente difícil em matemática/lógica multi-etapas, embora modelos modernos de *extended thinking* tenham avançado bastante.
6. **Falta de acesso a dados privados ou ferramentas específicas:** por mais inteligente que seja, o modelo não responde sobre um banco interno ao qual não tem acesso (técnicas como **RAG — Retrieval-Augmented Generation** ajudam a conectar dados externos).

### Complementaridade Humano + IA
- **Humanos trazem:** pensamento crítico, julgamento, criatividade intencional e supervisão ética.
- **IA oferece:** velocidade, escala, reconhecimento de padrões e processamento massivo de texto.

## Mapa Conceitual da Aula
```mermaid
flowchart TD
    LLM["Capacidades vs. Limites de LLMs"] --> CAP["Forças: Versatilidade · Memória de Sessão · Tools"]
    LLM --> LIM["Limites: Cutoff · Alucinação · Contexto FIFO · Não-determinismo"]
    LIM --> MIT["Mitigação: RAG · Web Search · Extended Thinking · Temperature"]
    CAP --> COMP["Humano (Julgamento/Ética) + IA (Escala/Velocidade)"]
    MIT --> COMP
```

## Conexões Obsidian
- Anterior: [[04-Generative-AI-Fundamentals]]
- Próxima: [[06-A-Closer-Look-at-Delegation]]
- Relacionadas: [[10-A-Closer-Look-at-Discernment]], [[12-A-Closer-Look-at-Diligence]]
