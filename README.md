# Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA)

**Enterprise Challenge 2026 — Motiva + FIAP — Sprint 1**

## 0. Identificação da equipe

| Campo | Informação |
|---|---|
| Equipe | [EQUIPE] |

| Integrante | RM |
|---|---|
| [NOME] | [RM] |
| [NOME] | [RM] |
| [NOME] | [RM] |
| [NOME] | [RM] |
| [NOME] | [RM] |

### Sumário

- [0. Identificação da equipe](#0-identificação-da-equipe)
- [1. Contexto e problema](#1-contexto-e-problema)
- [2. Frente 1: contexto e problema](#2-frente-1-contexto-e-problema)
- [3. Frente 2: dados e indicadores](#3-frente-2-dados-e-indicadores)
- [4. Frente 3: arquitetura e decisão](#4-frente-3-arquitetura-e-decisão)
- [5. Painel operacional](#5-painel-operacional)
- [6. Papel da análise computacional e da IA](#6-papel-da-análise-computacional-e-da-ia)
- [7. Plano da Sprint 02](#7-plano-da-sprint-02)
- [8. Decisões da equipe e limitações](#8-decisões-da-equipe-e-limitações)
- [9. Referências](#9-referências)

## 1. Contexto e problema

A Motiva é uma das maiores empresas de infraestrutura de mobilidade do Brasil. Ela opera rodovias e outros sistemas de transporte, e essa operação depende de equipamentos tecnológicos que garantem a segurança dos usuários, a fluidez do tráfego e a continuidade dos serviços. Entre eles estão câmeras de monitoramento (CFTV), painéis de mensagens variáveis (PMV), sistemas de análise de tráfego (SAT), estações meteorológicas (SCA) e dispositivos de comunicação de emergência (Callbox).

Esses ativos produzem continuamente registros de funcionamento, alarmes e históricos de manutenção. O problema é que esses dados ficam espalhados em sistemas diferentes e planilhas, o que dificulta identificar falhas e definir prioridades de atendimento.

Há um paradoxo central. Um equipamento pode emitir muitos alarmes sem representar risco imediato, enquanto outro, aparentemente estável, pode apresentar sinais de degradação capazes de comprometer uma operação crítica. Sem uma leitura integrada, a manutenção tende a responder ao volume de alarmes, e não ao risco real.

A pergunta central do Challenge é:

> Como transformar dados de condição de ativos rodoviários em decisões de manutenção preditiva, rastreáveis e orientadas por risco, por meio de um Centro Inteligente de Monitoramento de Ativos?

O objetivo do CMA é reunir as informações técnicas, identificar anomalias, calcular indicadores de saúde dos equipamentos e recomendar prioridades de manutenção conforme o risco e o impacto operacional.

Esta Sprint é de pesquisa e documentação, sem código obrigatório. Os valores usados nos exemplos são simulados e estão identificados como tal no restante do documento.

