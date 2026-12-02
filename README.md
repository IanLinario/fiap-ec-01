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

## 2. Frente 1: contexto e problema

### 2.1 Visão geral dos equipamentos

Uma rodovia depende de equipamentos eletrônicos instalados ao longo do trecho para operar com segurança. Alguns informam o usuário, como os painéis de mensagem; outros observam a operação, como câmeras, detectores de tráfego e estações meteorológicas; e os dispositivos de emergência permitem o pedido de socorro. Quando um equipamento para, a central perde a capacidade de observar ou informar aquele ponto. Em locais sensíveis, como serras e túneis, essa perda afeta diretamente a segurança. Por isso, a disponibilidade desses ativos faz parte da continuidade do serviço, conforme os conceitos de confiabilidade e manutenção [4][5].

### 2.2 Opção A — análise de equipamentos rodoviários

A tabela resume os cinco equipamentos analisados. As subseções seguintes detalham cada um.

| Equipamento | Função principal | Falhas típicas | Dados monitoráveis | Consequência de uma falha |
|---|---|---|---|---|
| CFTV (câmeras) | Observar o trecho em tempo real e confirmar ocorrências | Perda de imagem, falha de energia ou de rede, câmera travada, lente suja | Estado online/offline, taxa de quadros, latência de vídeo, temperatura interna, horas de operação | Ocorrências deixam de ser vistas; a confirmação depende de patrulha ou de relatos |
| PMV (painel de mensagem variável) | Exibir avisos ao usuário | Módulos ou pixels apagados, LEDs degradados, falha do controlador, brilho inadequado | Estado de cada módulo, nível de brilho, mensagem exibida, falhas de comunicação | Mensagem errada ou ilegível; o aviso de perigo não chega ao usuário |
| SAT (sistema de análise de tráfego) | Medir fluxo, velocidade e ocupação (tempo em que a faixa fica ocupada por veículos) | Detector descalibrado, laço indutivo rompido, sensor de radar ou vídeo com leitura falha | Contagem por faixa, velocidade média, ocupação, percentual de falhas de detecção | Dados de tráfego falsos; congestionamento ou incidente não detectado |
| SCA (estação meteorológica) | Medir condições do tempo e da pista | Sensor de visibilidade ou chuva descalibrado, perda de dados, sensor travado | Visibilidade, precipitação, vento, temperatura do ar, umidade | Alerta emitido com base em dado incorreto; neblina ou pista escorregadia não avisadas |
| Callbox (comunicação de emergência) | Permitir pedido de socorro ao centro de controle | Falta de energia ou de bateria, falha de comunicação, microfone ou alto-falante inoperantes, vandalismo | Estado de energia, enlace de comunicação (ligação de rede), resultado de testes periódicos, chamadas registradas | Usuário em emergência sem contato; atendimento atrasado |

#### 2.2.1 Câmeras de CFTV

**Função.** Permitem à central acompanhar o trecho em tempo real, confirmar alarmes de outros equipamentos, verificar filas e orientar o envio de socorro.

**Falhas típicas.** Perda de imagem, travamento, lente suja ou embaçada e perda de conexão de rede. Falhas de energia e de comunicação do gabinete de equipamentos derrubam o ponto inteiro.

**Dados monitoráveis.** Estado de conexão, taxa de quadros por segundo, latência do vídeo, temperatura interna e horas de operação. Uma queda gradual da taxa de quadros pode indicar problema de rede ou de processamento antes de a imagem sumir.

**Consequência.** Sem imagem, a central deixa de ver ocorrências naquele ponto e passa a depender de patrulha ou de relatos, o que aumenta o tempo de confirmação de um incidente.

#### 2.2.2 Painéis de mensagem variável (PMV)

**Função.** Exibem avisos como acidente à frente, neblina, desvio ou limite de velocidade. O manual norte-americano de sinalização trata desses painéis e da legibilidade das mensagens em velocidade [4].

**Falhas típicas.** Módulos de LED apagados, brilho inadequado para o dia ou a noite, controlador travado e perda de comunicação com a central. Umidade e poeira aceleram a degradação dos componentes.

**Dados monitoráveis.** Estado de cada módulo, nível de brilho, mensagem exibida e falhas de comunicação. Comparar a mensagem enviada com a mensagem efetivamente exibida é um controle básico de integridade.

**Consequência.** Uma mensagem apagada ou ilegível não cumpre a função de aviso. Se o painel está antes de um trecho de neblina, o usuário pode entrar na área de risco sem ser avisado.

#### 2.2.3 Sistemas de análise de tráfego (SAT)

**Função.** Medem o fluxo de veículos por faixa, a velocidade média e a ocupação. Esses dados alimentam a detecção automática de congestionamentos e incidentes e servem de base para análises de tendência.

**Falhas típicas.** Os detectores podem ser de laço indutivo, radar, infravermelho ou vídeo. Laços rompidos por obras, sensores descalibrados por sujeira ou mudança de posição e leituras falhas sob chuva forte são os modos de falha mais comuns. O manual de referência de detectores de tráfego descreve esses tipos de falha e os procedimentos de verificação [3].

**Dados monitoráveis.** Contagem por faixa, velocidade média, ocupação e diferença entre contagens de detectores vizinhos. Uma queda de contagem sem queda real de tráfego é um sinal típico de falha de detecção.

**Consequência.** Dados falsos podem esconder um congestionamento ou gerar alarmes sem motivo real. Nos dois casos, a operação decide com informação errada.

#### 2.2.4 Estações meteorológicas (SCA)

**Função.** Medem visibilidade, precipitação, vento, temperatura do ar e umidade. Essas medidas dão à central o contexto para avisos de neblina, chuva forte, vento lateral e pista escorregadia, relevantes especialmente em serras.

**Falhas típicas.** Sensores de visibilidade e de precipitação saem de calibração por sujeira ou dano físico, e a perda de comunicação faz a estação parar de enviar dados sem que a central perceba de imediato. As boas práticas de observação meteorológica tratam da calibração periódica e da verificação dos instrumentos [5].

**Dados monitoráveis.** Valores medidos, data e hora da última leitura válida, resultados de calibração e intervalos sem dados. Um sensor que repete o mesmo valor por horas costuma indicar travamento.

**Consequência.** Um aviso emitido com dado incorreto pode ser desnecessário, o que reduz a confiança do usuário, ou deixar de sair quando seria necessário, o que aumenta o risco.

#### 2.2.5 Dispositivos de comunicação de emergência (Callbox)

**Função.** Postos de chamada instalados ao longo da rodovia, que permitem ao usuário falar diretamente com o centro de controle. Em trechos sem cobertura de telefonia, podem ser o único meio de pedido de socorro.

**Falhas típicas.** Falta de energia ou de bateria, perda de enlace de comunicação (ligação de rede), microfone ou alto-falante inoperantes e danos por vandalismo ou acidente. A falha mais grave é a silenciosa: o equipamento só é percebido como fora do ar quando alguém precisa dele.

**Dados monitoráveis.** Estado de energia, nível de bateria, qualidade do enlace de comunicação (ligação de rede), resultado de testes automáticos periódicos e registro de chamadas. Um teste automático que não chega à central é um indicador precoce de falha.

**Consequência.** O usuário em emergência fica sem contato e o atendimento pode atrasar. Uma callbox fora de operação em serra ou em trecho de alto volume tem impacto desproporcional ao seu custo.

### 2.3 Tipos de falha e sinais que permitem identificá-las

Falha é a perda da capacidade de um item desempenhar a função requerida, e defeito é qualquer desvio em relação à condição normal [7]. Um equipamento pode ter defeitos, como uma câmera com imagem fraca ou um PMV com um módulo apagado, sem estar em falha total. Esses defeitos são os sinais de degradação que permitem agir antes da parada.

| Tipo de falha | Exemplo | Sinal observável | Dado que ajuda a identificar |
|---|---|---|---|
| Hardware | Módulo de LED apagado, sensor danificado | Leitura fixa, módulo sem resposta | Estado por componente, leitura repetida do mesmo valor |
| Energia | Queda do gabinete de equipamentos, bateria da callbox fraca | Equipamento inteiro offline | Estado de energia, tensão da bateria, horário da queda |
| Comunicação | Enlace rompido, pacotes perdidos | Dados param de chegar ou chegam atrasados | Latência, perda de pacotes, intervalos sem dados |
| Software ou configuração | Controlador travado, parâmetro errado | Mensagem diferente da enviada, leitura fora da faixa | Comparação entre comando e estado, registro de reinicializações |
| Degradação de desempenho | Imagem fraca, brilho baixo, contagem irregular | Valores caem gradualmente | Série temporal de qualidade, comparação com equipamentos vizinhos |
| Ambiental ou externa | Lente suja, dano por vandalismo ou acidente | Mudança súbita de leitura ou perda de imagem | Registros de manutenção e de ocorrência próximos |

Alarmes e falhas não são a mesma coisa: um equipamento pode gerar muitos alarmes sem perder a função, e outro pode degradar-se sem nenhum alarme. Por isso, o CMA precisa acompanhar tanto os eventos quanto a evolução das medições ao longo do tempo.

### 2.4 Manutenção corretiva, preventiva e preditiva

A tabela compara as três estratégias.

| Critério | Corretiva | Preventiva | Preditiva |
|---|---|---|---|
| Gatilho da intervenção | A falha já ocorreu | Calendário fixo ou contagem de uso | Medição de condição indica degradação |
| Custo | Imprevisível; o reparo de emergência costuma ser o mais caro | Previsível; pode trocar peças que ainda estavam boas | Exige sensores, dados e análise; a intervenção ocorre quando há indício |
| Disponibilidade | Mais baixa, pois as paradas não são planejadas | Média: as paradas são planejadas, mas ainda ocorrem | Tende a ser mais alta, se o diagnóstico for confiável |
| Dados exigidos | Registro de falha e de reparo | Histórico de manutenção e intervalos recomendados | Séries de condição, alarmes e histórico de falhas com causa |
| Risco principal | Interrupção do serviço | Intervalo mal calibrado, intervenções desnecessárias | Dado insuficiente, falso alarme, modelo mal calibrado |

Os critérios seguem a literatura de gestão de manutenção [17]. A manutenção preditiva, em especial, decide a intervenção com base em medições de condição [16].

A corretiva serve para itens simples e de baixo impacto, mas deixa um equipamento de segurança exposto até o reparo. A preventiva reduz parte desse risco, porém trata todos os equipamentos do mesmo tipo de forma igual. O monitoramento contínuo permite decidir com base na condição real de cada ativo: perceber a degradação antes da falha, programar a intervenção no momento certo e evitar tanto a parada inesperada quanto a troca desnecessária. Essa é a base do CMA.

### 2.5 Conclusão da equipe

A análise dos cinco equipamentos leva a quatro implicações para o CMA.

1. **O índice de saúde não pode depender só de alarmes.** Ele deve combinar condição, disponibilidade e histórico de corretivas.
2. **O cadastro precisa registrar a função de segurança de cada ativo.** Uma callbox em serra e uma câmera em trecho com redundância próxima não têm o mesmo impacto.
3. **O histórico de falhas precisa usar uma taxonomia comum.** Sem ela, não há como comparar equipamentos do mesmo tipo nem identificar tendências.
4. **Cada tipo de equipamento gera dados de natureza diferente.** Estado e comunicação, no caso de CFTV e callbox; séries de medição, no caso de SAT e SCA; comando comparado à exibição, no caso de PMV.

O problema do enunciado, em que muitos alarmes podem não significar risco imediato e um equipamento estável pode ser crítico, é tratado de forma mais adequada pela combinação de condição e criticidade operacional.

