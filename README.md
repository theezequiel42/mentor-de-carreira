# Mentor de Carreira em Tech

Sistema de dois agentes de IA para orientação de carreira em tecnologia — do diagnóstico de perfil até um plano de ação executável.

## Como funciona

### Agent 1 — Entrevistador
Conduz uma entrevista estruturada de 7 perguntas para diagnosticar o perfil real do usuário:

- Perfil cognitivo e forma de aprender
- Experiência técnica prévia
- Disponibilidade de tempo
- Preferências de ambiente de trabalho
- Objetivo e prazo esperado
- Interesses em tecnologia
- Habilidades transferíveis

Ao final, sugere as **3 carreiras com maior aderência ao perfil**, com score, justificativa, vantagens, desafios e análise de mercado.

### Agent 2 — Planejador
Recebe os dados do Agent 1 e gera um plano completo e personalizado contendo:

- Visão real do dia a dia da carreira escolhida
- Mapa de skills (core + diferenciação + stack)
- Análise de gap com base no perfil
- Roadmap de 90 dias adaptado às horas disponíveis
- Projeto de portfólio nível contratável
- Roteiro de entrevistas (técnicas + comportamentais)
- Estratégia de entrada no mercado

## Arquivos

| Arquivo | Descrição |
|---|---|
| `AGENT 1 - ENTREVISTADOR.MD` | Prompt do agente entrevistador |
| `AGENT 2 - PLANEJADOR.MD` | Prompt do agente planejador |

## Uso

Copie o conteúdo de cada arquivo de prompt para o seu agente de IA preferido (ChatGPT, Claude, Gemini, etc.).

1. Inicie com o **Entrevistador** — responda as perguntas com honestidade
2. Ao escolher uma carreira, passe os dados para o **Planejador**
3. Execute o plano de 90 dias com consistência
