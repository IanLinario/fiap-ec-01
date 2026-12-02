# FIAP - Faculdade de Informática e Administração Paulista

<p align="center">
<a href="https://www.fiap.com.br/">
  <img src="https://raw.githubusercontent.com/equipe1ccon/FIAP-PORTFOLIO-1CCON/master/assets/logo-fiap.png" 
       alt="FIAP - Faculdade de Informática e Administração Paulista" 
       width="40%">
</a>
</p>

<br>

# Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA)

**Enterprise Challenge 2026 — Motiva + FIAP — Sprint 1**

## Grupo 15

## 👨‍🎓 Integrantes: 
- <a href="https://github.com/IanLinario">Ian Marrafon Linário Leal</a> – RM576816

## 👩‍🏫 Professores:

### Tutor(a)
- <a href="https://www.linkedin.com/in/andretritiack/">André Tritiack de Farias</a>

### Coordenador(a)
- <a href="https://www.linkedin.com/in/andregodoichiovato/">André Godoi Chiovato</a>

### Sumário

- [1. Contexto e problema](#1-contexto-e-problema)
- [2. Frente 1: análise dos equipamentos](#2-frente-1-análise-dos-equipamentos)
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

Esta Sprint é de pesquisa e documentação, sem código obrigatório. O enunciado do desafio é a fonte [21]. Os valores usados nos exemplos são simulados e estão identificados como tal no restante do documento.

## 2. Frente 1: análise dos equipamentos

### 2.1 Visão geral dos equipamentos

Uma rodovia depende de equipamentos eletrônicos instalados ao longo do trecho para operar com segurança. Alguns informam o usuário, como os painéis de mensagem; outros observam a operação, como câmeras, detectores de tráfego e estações meteorológicas; e os dispositivos de emergência permitem o pedido de socorro. Quando um equipamento para, a central perde a capacidade de observar ou informar aquele ponto. Em locais sensíveis, como serras e túneis, essa perda afeta diretamente a segurança. Por isso, a disponibilidade desses ativos faz parte da continuidade do serviço, conforme os conceitos de confiabilidade e manutenção [4][12].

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

**Função.** Exibem avisos como acidente à frente, neblina, desvio ou limite de velocidade. O manual norte-americano de sinalização trata desses painéis e da legibilidade das mensagens em velocidade [2].

**Falhas típicas.** Módulos de LED apagados, brilho inadequado para o dia ou a noite, controlador travado e perda de comunicação com a central. Umidade e poeira aceleram a degradação dos componentes.

**Dados monitoráveis.** Estado de cada módulo, nível de brilho, mensagem exibida e falhas de comunicação. Comparar a mensagem enviada com a mensagem efetivamente exibida é um controle básico de integridade.

**Consequência.** Uma mensagem apagada ou ilegível não cumpre a função de aviso. Se o painel está antes de um trecho de neblina, o usuário pode entrar na área de risco sem ser avisado.

#### 2.2.3 Sistemas de análise de tráfego (SAT)

**Função.** Medem o fluxo de veículos por faixa, a velocidade média e a ocupação. Esses dados alimentam a detecção automática de congestionamentos e incidentes e servem de base para análises de tendência.

**Falhas típicas.** Os detectores podem ser de laço indutivo, radar, infravermelho ou vídeo. Laços rompidos por obras, sensores descalibrados por sujeira ou mudança de posição e leituras falhas sob chuva forte são os modos de falha mais comuns. O manual de referência de detectores de tráfego descreve esses tipos de falha e os procedimentos de verificação [1].

**Dados monitoráveis.** Contagem por faixa, velocidade média, ocupação e diferença entre contagens de detectores vizinhos. Uma queda de contagem sem queda real de tráfego é um sinal típico de falha de detecção.

**Consequência.** Dados falsos podem esconder um congestionamento ou gerar alarmes sem motivo real. Nos dois casos, a operação decide com informação errada.

#### 2.2.4 Estações meteorológicas (SCA)

**Função.** Medem visibilidade, precipitação, vento, temperatura do ar e umidade. Essas medidas dão à central o contexto para avisos de neblina, chuva forte, vento lateral e pista escorregadia, relevantes especialmente em serras.

**Falhas típicas.** Sensores de visibilidade e de precipitação saem de calibração por sujeira ou dano físico, e a perda de comunicação faz a estação parar de enviar dados sem que a central perceba de imediato. As boas práticas de observação meteorológica tratam da calibração periódica e da verificação dos instrumentos [3].

**Dados monitoráveis.** Valores medidos, data e hora da última leitura válida, resultados de calibração e intervalos sem dados. Um sensor que repete o mesmo valor por horas costuma indicar travamento.

**Consequência.** Um aviso emitido com dado incorreto pode ser desnecessário, o que reduz a confiança do usuário, ou deixar de sair quando seria necessário, o que aumenta o risco.

#### 2.2.5 Dispositivos de comunicação de emergência (Callbox)

**Função.** Postos de chamada instalados ao longo da rodovia, que permitem ao usuário falar diretamente com o centro de controle. Em trechos sem cobertura de telefonia, podem ser o único meio de pedido de socorro.

**Falhas típicas.** Falta de energia ou de bateria, perda de enlace de comunicação (ligação de rede), microfone ou alto-falante inoperantes e danos por vandalismo ou acidente. A falha mais grave é a silenciosa: o equipamento só é percebido como fora do ar quando alguém precisa dele.

**Dados monitoráveis.** Estado de energia, nível de bateria, qualidade do enlace de comunicação (ligação de rede), resultado de testes automáticos periódicos e registro de chamadas. Um teste automático que não chega à central é um indicador precoce de falha.

**Consequência.** O usuário em emergência fica sem contato e o atendimento pode atrasar. Uma callbox fora de operação em serra ou em trecho de alto volume tem impacto desproporcional ao seu custo.

### 2.3 Tipos de falha e sinais que permitem identificá-las

Falha é a perda da capacidade de um item desempenhar a função requerida, e defeito é qualquer desvio em relação à condição normal [4]. Um equipamento pode ter defeitos, como uma câmera com imagem fraca ou um PMV com um módulo apagado, sem estar em falha total. Esses defeitos são os sinais de degradação que permitem agir antes da parada.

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

Os critérios seguem a literatura de gestão de manutenção [12]. A manutenção preditiva, em especial, decide a intervenção com base em medições de condição [11].

A corretiva serve para itens simples e de baixo impacto, mas deixa um equipamento de segurança exposto até o reparo. A preventiva reduz parte desse risco, porém trata todos os equipamentos do mesmo tipo de forma igual. O monitoramento contínuo permite decidir com base na condição real de cada ativo: perceber a degradação antes da falha, programar a intervenção no momento certo e evitar tanto a parada inesperada quanto a troca desnecessária. Essa é a base do CMA.

### 2.5 Conclusão da equipe

A análise dos cinco equipamentos leva a quatro implicações para o CMA.

1. **O índice de saúde não pode depender só de alarmes.** Ele deve combinar condição, disponibilidade e histórico de corretivas.
2. **O cadastro precisa registrar a função de segurança de cada ativo.** Uma callbox em serra e uma câmera em trecho com redundância próxima não têm o mesmo impacto.
3. **O histórico de falhas precisa usar uma taxonomia comum.** Sem ela, não há como comparar equipamentos do mesmo tipo nem identificar tendências.
4. **Cada tipo de equipamento gera dados de natureza diferente.** Estado e comunicação, no caso de CFTV e callbox; séries de medição, no caso de SAT e SCA; comando comparado à exibição, no caso de PMV.

O problema do enunciado, em que muitos alarmes podem não significar risco imediato e um equipamento estável pode ser crítico, é tratado de forma mais adequada pela combinação de condição e criticidade operacional.

## 3. Frente 2: dados e indicadores

Esta frente define o que o CMA guarda sobre cada equipamento, como os registros são organizados e consultados, e como os dados viram um indicador de condição. A opção escolhida é a **Opção C — modelagem de indicadores**: um índice de saúde (H) de 0 a 100, calculado a partir de quatro subíndices.

Todos os valores numéricos desta seção são **dados simulados**, criados pela equipe para testar a fórmula. Não são medições da Motiva. Os pesos e os limites são **proposta da equipe**.

### 3.1 Cadastro do equipamento

Cada ativo tem um cadastro com os atributos abaixo. Ele muda pouco: é o que identifica o equipamento e o que define o quanto ele pesa na priorização.

| Atributo | Descrição | Exemplo (simulado) |
|---|---|---|
| id | Código único do ativo | CFTV-01 |
| tipo | CFTV, PMV, SAT, SCA ou Callbox | CFTV |
| rodovia | Rodovia onde o ativo está instalado | RODOVIA-X (simulada) |
| km | Quilometragem do ponto de instalação | km 102,4 |
| sentido | Crescente ou decrescente | Crescente |
| lat/long | Coordenadas para o mapa do painel | -23,5000 / -46,6000 |
| fabricante/modelo | Identificação do equipamento | [FABRICANTE] / [MODELO] |
| data de instalação | Início da vida do ativo | 15/03/2019 |
| criticidade (K) | Escala 1, 1,5 ou 2 (ver 4.2) | 2 |
| função de segurança | Se o ativo cumpre função de segurança direta e qual (usado na regra E1) | Não |
| intervalo de preventiva (I) | Dias entre preventivas recomendadas | 180 |
| estado operacional | Em operação, degradado ou fora de operação; único atributo atualizado por evento | Em operação |

### 3.2 Histórico

Além do cadastro, o CMA guarda três tipos de registro:

- **Eventos de alarme:** data e hora, id do ativo, código do alarme e severidade (crítico, maior ou menor). São a base do subíndice de alarmes.
- **Ordens de manutenção:** tipo (corretiva ou preventiva), data de abertura, data de fechamento e causa. Permitem contar as corretivas e saber quando foi a última preventiva.
- **Inspeções e disponibilidade:** data, resultado e horas fora de operação. São a base da disponibilidade (D).

A norma ISO 14224 [10] trata da coleta e da troca de dados de confiabilidade e manutenção de equipamentos, incluindo uma taxonomia de falhas. Adotar uma taxonomia parecida no CMA permite comparar equipamentos de tipos diferentes e de trechos diferentes, o que os registros soltos em planilhas não permitem hoje.

### 3.3 Organização e consulta

As consultas que o CMA precisa responder são: encontrar um ativo pelo id, listar os ativos de um trecho, ordenar os ativos pelo índice de saúde e montar a fila de atendimento. A tabela mostra a estrutura escolhida para cada uma.

| Consulta | Estrutura ou algoritmo | Complexidade (caso médio) |
|---|---|---|
| Buscar ativo pelo id | Dicionário (tabela hash) | O(1) |
| Achar o ponto de um km na rodovia | Lista ordenada por (rodovia, km) com busca binária (`bisect`) | O(log n) para achar o ponto |
| Listar os ativos de um trecho | Continuação da busca binária até o fim do trecho | O(k), onde k é o número de ativos listados |
| Ordenar os ativos por H | `sorted` com chave, que usa o timsort | O(n log n) |
| Montar a fila de atendimento | Fila de prioridade (`heapq`) | O(log n) por inserção ou remoção; O(1) para ver o primeiro |
| Filtrar por tipo ou rodovia sem índice | Varredura linear | O(n) |

As escolhas seguem o uso. O id é a chave mais consultada, então um dicionário responde em tempo constante. Os ativos de um trecho formam um intervalo contínuo de quilometragem, então uma lista ordenada com busca binária é natural. A fila de atendimento precisa estar sempre com o maior risco no topo; como o `heapq` é uma fila de mínimo, o risco entra com sinal negativo. O volume de ativos ainda é uma hipótese a validar com a Motiva. A escolha das estruturas não muda o resultado, só o tempo de resposta. Os conceitos de complexidade e de ordenação estão em Cormen et al. [13], e as bibliotecas `bisect` e `heapq` estão na documentação oficial do Python [14][15].

### 3.4 Algoritmos: condicionais, laços e funções

O cálculo é feito por funções pequenas, uma para cada subíndice, e por um laço que percorre os ativos. Cada função recebe apenas os dados de que precisa e devolve um número entre 0 e 1. O pseudocódigo abaixo mostra a ideia; não é código executável.

```
função subindice_disponibilidade(D):
    s = (D - 90) / 10
    devolve limitar(s, 0, 1)

função subindice_alarmes(alarmes_30d):
    A = soma dos pesos dos alarmes (crítico = 3, maior = 2, menor = 1)
    devolve max(0, 1 - A / 30)

função subindice_preventiva(P, I):
    se P <= I: devolve 1
    senão: devolve max(0, 1 - (P - I) / I)

função indice_saude(ativo):
    S_D = subindice_disponibilidade(ativo.D)
    S_A = subindice_alarmes(ativo.alarmes_30d)
    S_C = max(0, 1 - ativo.corretivas_90d / 4)
    S_P = subindice_preventiva(ativo.dias_desde_preventiva, ativo.I)
    devolve 100 × (0,35·S_D + 0,30·S_A + 0,20·S_C + 0,15·S_P)

função classificar(H):
    se H >= 70: devolve "Normal"
    se H >= 40: devolve "Atenção"
    devolve "Crítico"

para cada ativo em ativos:
    ativo.H = arredonda(indice_saude(ativo), 1)
    ativo.classe = classificar(ativo.H)
```

A classificação usa o H já arredondado a uma casa. Assim, um índice de 69,96 vira 70,0 e entra em Normal, sem ambiguidade nas faixas.

### 3.5 Opção C — Modelo do índice de saúde

**Variáveis e subíndices.** O índice combina quatro variáveis, cada uma convertida em um subíndice entre 0 e 1 (normalização). A janela padrão é de 30 dias, exceto onde indicado.

| Var. | Significado | Subíndice (0 a 1) | Peso |
|---|---|---|---|
| D | Disponibilidade em 30 dias (%): D = (720 − horas fora de operação) / 720 × 100 | `S_D = clamp((D − 90) / 10, 0, 1)` (90% ou menos vale 0; 100% vale 1) | 0,35 |
| A | Alarmes ponderados em 30 dias: crítico = 3, maior = 2, menor = 1 | `S_A = max(0, 1 − A / 30)` | 0,30 |
| C | Manutenções corretivas em 90 dias | `S_C = max(0, 1 − C / 4)` | 0,20 |
| P | Dias desde a última preventiva, com intervalo recomendado I | `S_P = 1` se P ≤ I; senão `max(0, 1 − (P − I) / I)` | 0,15 |

**Fórmula:** `H = 100 × (0,35·S_D + 0,30·S_A + 0,20·S_C + 0,15·S_P)`, arredondado a uma casa.

**Faixas:** 70 a 100 = **Normal**; 40 a 69,9 = **Atenção**; 0 a 39,9 = **Crítico**.

**Pesos.** A disponibilidade tem o maior peso porque é o efeito que o usuário da rodovia sente. Os alarmes são o sinal mais cedo e o mais abundante, mas também o mais ruidoso; por isso cada alarme é ponderado pela severidade e a contribuição é limitada a zero. As corretivas recorrentes indicam degradação. O atraso da preventiva é um fator de risco, não uma falha em si, e por isso tem o menor peso. Os limites (90%, 30 pontos e 4 corretivas) são hipóteses a calibrar com dados reais na Sprint 02.

**Três cálculos à mão (dados simulados).**

*Caso 1 — CFTV-01 (Normal)*
Dados: D = 99,6%; alarmes = 2 menores + 1 maior → A = 2·1 + 1·2 = 4; C = 0; P = 40 dias, I = 180.
- S_D = (99,6 − 90)/10 = 0,96 → 0,35 × 0,96 = 0,3360
- S_A = 1 − 4/30 = 0,8667 → 0,30 × 0,8667 = 0,2600
- S_C = 1 − 0/4 = 1 → 0,20 × 1 = 0,2000
- S_P = 1 (40 ≤ 180) → 0,15 × 1 = 0,1500
- Soma = 0,9460 → **H = 94,6 → Normal**

*Caso 2 — PMV-02 (Atenção)*
Dados: D = 96,0%; alarmes = 2 críticos + 4 maiores + 4 menores → A = 6 + 8 + 4 = 18; C = 2; P = 210, I = 180.
- S_D = (96 − 90)/10 = 0,60 → 0,2100
- S_A = 1 − 18/30 = 0,40 → 0,1200
- S_C = 1 − 2/4 = 0,50 → 0,1000
- S_P = 1 − (210 − 180)/180 = 1 − 0,1667 = 0,8333 → 0,15 × 0,8333 = 0,1250
- Soma = 0,5550 → **H = 55,5 → Atenção**

*Caso 3 — SAT-03 (Crítico)*
Dados: D = 92,0%; alarmes = 5 críticos + 6 maiores + 3 menores → A = 15 + 12 + 3 = 30; C = 3; P = 300, I = 180.
- S_D = (92 − 90)/10 = 0,20 → 0,0700
- S_A = 1 − 30/30 = 0 → 0
- S_C = 1 − 3/4 = 0,25 → 0,0500
- S_P = 1 − (300 − 180)/180 = 1 − 0,6667 = 0,3333 → 0,15 × 0,3333 = 0,0500
- Soma = 0,1700 → **H = 17,0 → Crítico**

Os ativos CB-04 e SCA-05, usados na priorização (seção 4.2), têm dados simulados igualmente explícitos. CB-04: D = 93,0%; A = 21; C = 2; P = 250 dias, I = 180; subíndices 0,30; 0,30; 0,50; 0,611; H = 100 × (0,105 + 0,090 + 0,100 + 0,092) = 38,7. SCA-05: D = 98,0%; A = 9; C = 1; P = 100 dias, I = 180; subíndices 0,80; 0,70; 0,75; 1,00; H = 100 × (0,28 + 0,21 + 0,15 + 0,15) = 79,0.

**Sensibilidade.** Por unidade e dentro da faixa linear, uma corretiva a mais tira 5 pontos, um ponto percentual de disponibilidade tira 3,5, um alarme ponderado tira 1 e um dia de atraso de preventiva tira cerca de 0,08; assim, o peso maior (disponibilidade) não é o que mais move o índice por unidade, e as corretivas são o fator de maior efeito por evento.

**Limitações do modelo.**
- Os pesos e os limites são hipóteses da equipe, não valores validados com a Motiva.
- A relação entre os subíndices e a falha real ainda não foi testada; sem histórico de falhas rotulado, o índice mede condição, não prevê falha.
- A janela fixa de 30 dias pode esconder uma degradação lenta ou reagir demais a um pico de alarmes.
- O modelo é linear por partes e trata todos os alarmes de mesma severidade como iguais, mesmo que a origem seja diferente.
- A escala de criticidade K não entra no índice de saúde; ela entra depois, na priorização (seção 4.2).
- Não há subíndice de condição medida por tipo (taxa de quadros, brilho dos módulos, divergência entre detectores vizinhos, valor repetido). Um ativo que degrada sem alarme só aparece por D, pela regra E2 ou na inspeção. Esse subíndice fica para a Sprint 02.

## 4. Frente 3: arquitetura e decisão

A Frente 3 escolhe a Opção A (regras de diagnóstico e priorização) e a Opção C (arquitetura da solução). A seção 4.1 descreve a arquitetura e a seção 4.2 as regras de priorização.

### 4.1 Arquitetura do CMA (Opção C da Frente 3)

O CMA é organizado em seis camadas. Cada uma tem uma responsabilidade própria, recebe dados da camada anterior e entrega dados para a seguinte. Essa separação é inspirada nos blocos funcionais da ISO 13374 [6]–[9] (aquisição, manipulação de dados, detecção de estado, avaliação de saúde, prognóstico e geração de recomendações). O prognóstico fica fora das camadas nesta Sprint e entra pela regressão da seção 6. A visão de gestão de ativos, em que cada equipamento é tratado como um bem que precisa render valor ao longo do ciclo de vida, segue a ISO 55000 [5].

![Arquitetura do CMA em seis camadas](docs/diagramas/arquitetura-cma.svg)

#### Componentes

| # | Camada | Responsabilidade | Entrada | Saída |
|---|---|---|---|---|
| 1 | Aquisição | Coletar os dados de condição e de manutenção nas fontes existentes, sem alterar o conteúdo original | Equipamentos (SNMP, APIs), logs, planilhas legadas, ordens de serviço (OS) | Mensagens e arquivos brutos, com data de coleta |
| 2 | Ingestão e padronização | Converter cada fonte para um formato único, validar campos obrigatórios e registrar a origem de cada dado | Dados brutos da camada 1 | Registros padronizados, com status de validação |
| 3 | Armazenamento | Guardar o cadastro dos ativos, as séries temporais de alarmes e de condição e o histórico de manutenção e inspeções | Registros padronizados da camada 2 | Dados consultáveis por ativo, por trecho e por período |
| 4 | Processamento | Calcular os subíndices (disponibilidade, alarmes ponderados, corretivas, atraso de preventiva) e o índice de saúde H, de 0 a 100 | Séries e históricos da camada 3 | H e subíndices por ativo e data de cálculo |
| 5 | Decisão | Classificar o ativo como normal, atenção ou crítico; cruzar essa classe com a criticidade K; calcular o risco R; aplicar as regras de exceção; montar a fila de prioridades; gravar a trilha de auditoria | H, subíndices, criticidade K e eventos recentes | Recomendação (monitorar, inspecionar, programar manutenção ou priorizar atendimento) com a regra disparada |
| 6 | Apresentação | Mostrar o painel para gestores, o mapa dos ativos, os alertas e os relatórios | Recomendações, fila e índices das camadas 4 e 5 | Telas, alertas e relatórios para decisão humana |

#### Fluxo de informações

O fluxo tem cinco etapas, que correspondem às camadas da seguinte forma:

1. **Receber** (camada 1): o CMA coleta dados de cinco fontes possíveis: equipamentos, logs, planilhas legadas, ordens de serviço e inspeções. Não há tratamento nesta etapa, para que a origem fique preservada.
2. **Organizar** (camadas 2 e 3): os dados recebidos são convertidos para um formato único, validados e guardados com a identificação do ativo. A consulta por ativo, por trecho e por período depende dessa organização.
3. **Processar** (camada 4): a partir dos dados organizados, o sistema calcula os quatro subíndices e o índice de saúde H. Esse cálculo é determinístico: a mesma entrada sempre gera o mesmo resultado, o que permite refazer a conta à mão.
4. **Diagnosticar** (camada 5, primeira parte): o ativo recebe uma classe (normal, atenção ou crítico) a partir de H, e a regra de exceção pode elevar a ação recomendada, sem mudar a classe, quando há queda rápida ou falha de função de segurança.
5. **Recomendar** (camada 5, segunda parte, e camada 6): o índice H é cruzado com a criticidade K, o risco R é calculado e a ação é definida pelas faixas de R. A recomendação é exibida no painel com o índice, a regra e a data, para que o gestor possa decidir.

A camada 6 não altera nenhum cálculo. Ela só apresenta o que as camadas anteriores produziram, o que facilita a auditoria.

O diagrama mostra o fluxo principal. Ele não desenha dois atalhos: a camada 5 lê a criticidade K do cadastro (camada 3), e a camada 6 também exibe H e os subíndices da camada 4.

#### Decisões de projeto

- **Camadas separadas:** cada uma pode mudar sem afetar as outras. Por exemplo, trocar a fonte de alarmes da camada 1 não obriga a reescrever o cálculo da camada 4.
- **Dados brutos preservados:** a camada 2 guarda a origem de cada registro. Assim, um valor suspeito pode ser conferido na fonte original.
- **Cálculo fora do painel:** o índice e a ação são calculados no processamento e na decisão, e não no painel. O gestor vê sempre o mesmo número que a regra usou.
- **Trilha de auditoria:** cada recomendação grava o índice, os subíndices, a regra disparada e a data. Isso responde à exigência de decisões rastreáveis do Challenge.

Os valores de exemplo usados nesta seção (pesos, limites e faixas) estão nas seções 3 e 4.2. Todos são propostas da equipe, a validar com dados reais na Sprint 02.

### 4.2 Opção A — regras de diagnóstico e priorização

A opção A define como o CMA transforma a condição de um ativo, somada à sua criticidade, em uma ação de manutenção. São duas entradas, o índice de saúde H (seção 3) e a criticidade K, e uma saída intermediária, o risco R. As regras são determinísticas, então cada recomendação pode ser recalculada e explicada ao gestor.

#### Critério de condição

As faixas do índice de saúde H (escala de 0 a 100) são uma **proposta da equipe**:

| Classe | Faixa de H | Leitura |
|---|---|---|
| Normal | 70 a 100 | Desempenho dentro do esperado, sem sinal relevante de degradação. |
| Atenção | 40 a 69,9 | Sinais de degradação (alarmes, corretivas ou atraso de preventiva) que pedem acompanhamento. |
| Crítico | 0 a 39,9 | Degradação acentuada; o ativo precisa de ação de manutenção com prioridade. |

#### Critério de criticidade operacional

A criticidade K responde à pergunta "o que acontece com o usuário da rodovia se este ativo parar?". Também é uma **proposta da equipe**, com três níveis:

| K | Nível | Critério | Exemplo |
|---|---|---|---|
| 1 | Baixa | Trecho de baixo volume ou com redundância próxima. A falha não interrompe uma função de segurança. | Sensor de contagem coberto por outro equipamento. |
| 1,5 | Média | Função relevante, com alternativa apenas parcial. | PMV em trecho de volume médio, com outro painel que cobre parte da mensagem. |
| 2 | Alta | Função de segurança direta, sem redundância: túnel, serra, trecho de alto volume. | Callbox em trecho de serra, único ponto de chamada de emergência. |

#### Fórmula de risco

**R = (100 − H) × K**, com R entre 0 e 200 (proposta da equipe).

`(100 − H)` converte saúde em degradação: quanto pior o ativo, maior o número. Multiplicar pela criticidade faz o impacto no usuário amplificar a condição. Assim, um ativo de criticidade alta com índice medíocre pode liderar a fila, mesmo sem ser o pior índice da amostra.

A degradação (100 − H) é a aproximação de risco usada aqui: o índice mede condição, não a probabilidade de falha. A estimativa de quando o índice cruza um limite vem da regressão da seção 6.

#### Tabela risco → ação

| Faixa de R | Ação | Sentido prático |
|---|---|---|
| R < 30 | Monitorar | Segue na telemetria de rotina, sem visita. |
| 30 ≤ R < 70 | Inspecionar | Visita para confirmar a causa dos sinais. |
| 70 ≤ R < 120 | Programar manutenção | Entra no planejamento da próxima janela de manutenção. |
| R ≥ 120 | Priorizar atendimento | Atendimento com precedência sobre a fila planejada. |

#### Regras de exceção

As exceções sobrepõem a fórmula (proposta da equipe):

- **E1 — ativo fora de operação.** Com estado "fora de operação", um ativo com função de segurança direta (Callbox; PMV em serra ou com neblina recorrente; qualquer ativo com K = 2) vai para **Priorizar atendimento**; os demais vão no mínimo para **Programar manutenção**, independentemente de H e R. Sem essa regra, um ativo parado sem alarmes e com preventiva em dia (D = 0%, A = 0, C = 0) teria H = 65, em Atenção.
- **E2 — queda rápida do índice.** Se H cai 20 pontos ou mais em 7 dias, a ação mínima é **Inspecionar**, mesmo com classe Normal. A janela curta existe porque o índice usa 30 dias e suaviza quedas súbitas.

A matriz abaixo resume a combinação condição × criticidade → ação:

![Matriz de priorização: condição × criticidade → ação](docs/diagramas/matriz-priorizacao.svg)

#### Exemplos aplicados

Os cinco casos são **simulados**. Os valores de H vêm dos cálculos da Frente 2 (seção 3), e R usa H arredondado a uma casa. O motivo de cada K é um cenário simulado; em produção, o valor de K viria do cadastro do ativo.

| Ativo | H | Classe | K | Motivo de K (cenário simulado) | R = (100 − H) × K | Ação | Regra disparada |
|---|---|---|---|---|---|---|---|
| CFTV-01 | 94,6 | Normal | 2 | Trecho de alto volume | (100 − 94,6) × 2 = 5,4 × 2 = **10,8** | Monitorar | R < 30 |
| SCA-05 | 79,0 | Normal | 1,5 | Trecho de volume médio | (100 − 79,0) × 1,5 = 21,0 × 1,5 = **31,5** | Inspecionar | 30 ≤ R < 70 |
| PMV-02 | 55,5 | Atenção | 1,5 | Trecho de volume médio | (100 − 55,5) × 1,5 = 44,5 × 1,5 = **66,75** | Inspecionar | 30 ≤ R < 70 |
| SAT-03 | 17,0 | Crítico | 1 | Outro sensor cobre o trecho | (100 − 17,0) × 1 = 83,0 × 1 = **83,0** | Programar manutenção | 70 ≤ R < 120 |
| CB-04 | 38,7 | Crítico | 2 | Único ponto de chamada de emergência na serra | (100 − 38,7) × 2 = 61,3 × 2 = **122,6** | Priorizar atendimento | R ≥ 120 |

Leitura dos casos:

- **SAT-03** tem o pior índice da amostra (17,0), mas criticidade baixa. Vai para manutenção programada, não para atendimento imediato.
- **CB-04** tem índice melhor que o SAT-03 (38,7 contra 17,0), mas lidera a fila por ser o único ponto de chamada de emergência na serra. Mostra o caso do enunciado em que a degradação sozinha não define a prioridade: o equipamento com índice melhor passa na frente por ter maior impacto na segurança.
- **SCA-05** está Normal, mas com criticidade média recebe Inspecionar (R = 31,5). Pode ser excesso de zelo; a questão fica para as limitações (seção 8).
- Nenhum dos cinco casos dispara E1 ou E2: os dados simulados não trazem CB-04 fora de operação nem a série de 7 dias. As exceções ficam definidas e serão testadas na Sprint 02.

### 4.3 Rastreabilidade

Cada recomendação do CMA grava um registro com tudo o que a produziu. Assim, um gestor ou auditor refaz a conta a partir do registro, o que atende à exigência de decisões **rastreáveis**.

| Campo | Conteúdo | Exemplo (CB-04, simulado) |
|---|---|---|
| id_recomendacao | Identificador único | REC-0001 |
| data_avaliacao | Data e hora da avaliação | 2026-11-20 08:00 |
| ativo_id | Identificação do equipamento | CB-04 |
| janela | Período dos dados | Últimos 30 dias (90 dias para C) |
| entradas_brutas | D, A (ponderado por severidade), C, P e I | D = 93,0; A = 21; C = 2; P = 250; I = 180 |
| subindices | S_D, S_A, S_C e S_P | 0,30; 0,30; 0,50; 0,611 |
| H | Índice de saúde, uma casa decimal | 38,7 |
| classe | Normal, Atenção ou Crítico | Crítico |
| K | Criticidade usada e sua origem | 2 (alta), atributo de cadastro (valor simulado) |
| R | Risco calculado | 122,6 |
| regra | Faixa de R ou exceção disparada | R ≥ 120 |
| acao | Ação recomendada | Priorizar atendimento |
| versao_regra | Versão de pesos, faixas, limites e K | v1 (proposta da equipe) |
| decisao_humana | Aceita, alterada ou recusada, com responsável e data | Pendente |

Regras que tornam o registro confiável:

- **Reprodução.** Recalcular a partir das entradas brutas deve dar o mesmo H, R e ação. Se não der, o registro é sinalizado.
- **Versão.** Mudança de pesos ou faixas gera nova versão. Recomendações antigas mantêm a versão original.
- **Trilha de auditoria.** Registros não são apagados nem editados. Uma mudança de estado, como a decisão humana, gera novo registro vinculado ao anterior.
- **Proveniência.** Cada entrada bruta aponta para a origem: sistema de alarmes, ordem de manutenção, inspeção ou cadastro.
- **Papel humano.** O CMA recomenda e a pessoa decide. A decisão fica registrada, inclusive quando contraria a recomendação.

Na Sprint 02, esses campos serão a tabela de recomendações do banco de dados (seção 7).

## 5. Painel operacional

O painel é a tela que o gestor usa para saber quais ativos precisam de atenção e por quê. A proposta tem cinco visualizações e uma barra de filtros, mostradas no esboço abaixo. Todos os valores do esboço são **simulados** e vêm dos casos da seção 3.5 e da seção 4.2.

![Wireframe do painel operacional](docs/diagramas/painel-wireframe.svg)

| Visualização | Conteúdo | Decisão que apoia |
|---|---|---|
| Mapa dos ativos | Localização de cada ativo, com cor e texto indicando a classe (Normal, Atenção, Crítico) | Onde estão os problemas no trecho e se há concentração de ativos degradados numa mesma região |
| Ranking (fila de prioridades) | Lista ordenada pelo risco R, com índice H, classe, R e ação sugerida | Qual ativo o time de atendimento deve visitar primeiro |
| Tendência do índice H (90 dias) | Linha do índice de um ativo, com a linha de referência 40 (limite entre Atenção e Crítico) | Se o ativo está se degradando de forma lenta, o que pede inspeção antes que cruze o limite |
| Comparação de índices (barras) | H de cada ativo, agrupado por tipo ou por trecho | Quais tipos de equipamento ou quais trechos concentram a degradação, para orientar compras de peças e planos preventivos |
| Detalhe do ativo | Subíndices S_D, S_A, S_C e S_P, últimos alarmes, ordens de manutenção abertas e a regra disparada | Se a ação recomendada faz sentido e qual subíndice puxou o índice para baixo |
| Filtros | Rodovia, tipo, criticidade e período de análise | Restringir a visão a um trecho ou a uma criticidade, por exemplo, só os ativos de criticidade 2 |

**Regra de apresentação.** Cor sempre vem acompanhada de texto (classe escrita ao lado do marcador), para que a informação não dependa só da cor.

## 6. Papel da análise computacional e da IA

A solução usa computação em três níveis. Eles têm complexidade, custo e exigência de dados diferentes, e a equipe quer entregar os dois primeiros antes de pensar no terceiro.

| Nível | O que faz | Quando entra | Exigência de dados |
|---|---|---|---|
| 1. Análise determinística | Calcula o índice H, classifica o ativo e aplica as regras de priorização | Sprint 02 | Cadastro, alarmes e ordens de manutenção |
| 2. Estatística | Regressão linear simples sobre o índice H ao longo do tempo, para estimar em quantos dias o ativo cruza o limite 40 | Depois da Sprint 02, como evolução | Série de H por ativo (diária ou semanal), cobrindo ao menos 4 semanas |
| 3. IA e aprendizado de máquina | Detecção de anomalias e classificação de padrões de alarme | Evolução futura | Histórico rotulado, com falhas confirmadas |

**Nível 1: por que começar pelas regras.** Uma regra explícita (por exemplo, "R maior ou igual a 120 gera priorização") pode ser lida, testada e explicada ao gestor. Isso atende ao requisito de rastreabilidade do enunciado. O risco é o modelo ser simples demais, e por isso os limites e os pesos ficam como hipóteses a calibrar (seção 8).

**Nível 2: regressão linear simples.** Para um ativo com histórico de H, o modelo ajusta uma reta `H = a + b·t`, em que `t` são os dias. Como a degradação faz H cair, `b` é negativo. O número de dias até o limite 40 é `t* = (40 − a) / b`, contado a partir do dia zero. A regressão ajuda a ver tendência e não substitui a regra. Ela aparece aqui só como evolução, porque não é a opção de aprofundamento escolhida pela equipe nesta Sprint.

*Exemplo simulado.* Um ativo tem H = 52, 49, 47, 44 e 41 nos dias 0, 7, 14, 21 e 28. Pelo método dos mínimos quadrados [16], obtemos `b` = −0,386 por dia e `a` = 52,0. Para H = 40, `t*` = (40 − 52,0) / (−0,386) ≈ 31,1 dias, ou seja, cerca de 3 dias depois do último registro. A conta é feita com dados simulados; não representa um ativo real da Motiva. O exemplo usa 5 pontos semanais só para fins didáticos; uma série real terá mais pontos e exigirá verificação de qualidade antes do ajuste.

**Nível 3: IA como evolução.** Modelos de aprendizado de máquina [17] podem encontrar padrões que as regras não cobrem, como uma sequência de alarmes menores que anuncia uma falha. Isso só faz sentido com histórico suficiente e rotulado, ou seja, com registros de falhas confirmadas. Sem esse histórico, o modelo aprende ruído. Por isso o nível 3 fica como evolução condicionada aos dados, e não como promessa da Sprint 02.

**Riscos e limites.**

- **Dados insuficientes:** poucos meses de histórico limitam a regressão e impedem o nível 3.
- **Viés:** se alarmes de um tipo de equipamento forem registrados com mais cuidado, a comparação entre tipos fica distorcida.
- **Explicabilidade:** o gestor precisa entender por que um ativo está em Crítico. Por isso o painel mostra os subíndices e a regra disparada.
- **Papel humano:** o CMA recomenda e prioriza. A decisão de enviar uma equipe, parar um equipamento ou mudar um limite continua com a pessoa responsável pela operação.

## 7. Plano da Sprint 02

A Sprint 02 entrega um protótipo funcional do CMA com dados simulados. A ordem abaixo vai do dado até a tela, porque cada etapa depende da anterior.

| Ordem | Funcionalidade | Entrega | Depende de |
|---|---|---|---|
| 1 | Gerador de dados simulados | Script que cria cadastros, alarmes e ordens de manutenção para 20 a 30 ativos, incluindo os cinco casos deste README | Nada |
| 2 | Modelo de dados e carga | Tabelas do cadastro, do histórico de alarmes e das ordens, com carga a partir do gerador | 1 |
| 3 | Cálculo do índice | Função que calcula S_D, S_A, S_C, S_P e H (0 a 100) para um ativo e uma data | 2 |
| 4 | Regras de priorização e fila | Classe, risco R, ação e fila ordenada, com as exceções E1 e E2 e registro da regra disparada | 3 |
| 5 | Painel | Tela com as cinco visualizações e os filtros da seção 5 | 4 |
| 6 | Testes | Testes automatizados com os cinco casos deste README como referência: CFTV-01, PMV-02, SAT-03, CB-04 e SCA-05 | 3 e 4 |

**Tecnologias e justificativa.**

| Tecnologia | Uso | Justificativa |
|---|---|---|
| Python 3 | Linguagem de todo o protótipo | Linguagem indicada nas referências técnicas do enunciado, com bibliotecas maduras para dados |
| pandas | Carga, limpeza e cálculo dos subíndices | Operações por coluna evitam laços manuais e deixam as contas legíveis |
| SQLite (ou CSV na primeira versão) | Armazenamento do cadastro e do histórico | Banco de arquivo único, sem servidor, adequado a um protótipo |
| Streamlit | Painel web | Monta a tela em Python puro, sem front-end separado [18] |
| Plotly | Gráficos de tendência e de barras | Gráficos interativos com linha de referência, usados no painel [19] |
| Folium (ou Leaflet) | Mapa dos ativos | Mapa com marcadores coloridos por classe e texto de apoio [20] |
| pytest | Testes | Padrão para testar funções puras, como o cálculo de H e as regras |

**Critérios de pronto da Sprint 02.**

- Os cinco casos da seção 3.5 e da seção 4.2 são reproduzidos pelo código com a mesma saída, com diferença máxima de 0,1 ponto no índice H por causa do arredondamento.
- Cada recomendação gravada tem data, índice, subíndices e regra disparada.
- O painel abre a partir de um comando único e funciona com os dados gerados.
- O README traz as instruções de execução e a lista do que ficou fora da Sprint 02.

## 8. Decisões da equipe e limitações

### 8.1 Decisões

| Decisão | Valor adotado | Por quê | Alternativa descartada |
|---|---|---|---|
| Pesos do índice H | D 0,35; A 0,30; C 0,20; P 0,15 | Disponibilidade é o efeito que o usuário sente; atraso de preventiva é risco, não falha | Pesos iguais: tratam atraso de preventiva como tão grave quanto indisponibilidade |
| Limites dos subíndices | Disponibilidade 90%; alarmes 30 pontos; corretivas 4 em 90 dias | São pontos de partida para uma primeira calibração | Limites por tipo de equipamento: exigem dados que ainda não existem |
| Faixas de classe | Normal 70 a 100; Atenção 40 a 69,9; Crítico 0 a 39,9 | Os limiares 70 e 40 são propostas da equipe, pontos de partida a calibrar na Sprint 02 | Faixas iguais de 33 pontos: mais simples, mas sem base para escolher os cortes e sem separar a fronteira entre Atenção e Crítico |
| Criticidade K | 1, 1,5 ou 2 | Escala curta, fácil de preencher por quem opera | Escala de 1 a 10: mais precisa, mas sem base para preencher com segurança |
| Ação por risco R | Faixas de 30, 70 e 120 | Mantém a ação previsível e fácil de explicar | Ação só pela classe: ignora criticidade, o que contraria o enunciado |
| Exceções E1 e E2 | Ativo fora de operação (Priorizar se tiver função de segurança ou K = 2; senão Programar); queda de 20 pontos em 7 dias | Cobrem casos em que a fórmula sozinha erra | Sem exceções: deixaria uma callbox parada com risco baixo e um ativo parado em Inspecionar |

### 8.2 Limitações

- **Dados simulados.** Todos os valores de exemplo são simulados e servem para testar o cálculo, não para concluir sobre a operação real.
- **Pesos e limites são hipóteses.** A justificativa é da equipe. A calibração depende de histórico real da Motiva.
- **Caso SCA-05.** Um ativo Normal com criticidade média (H 79,0, R 31,5) cai em Inspecionar. A equipe considera isso uma inspeção leve e aceitável, mas a regra pode gerar visitas desnecessárias. Isso fica para discussão com a Motiva.
- **Índice não prevê falha.** H mede a condição atual com base em uma janela de 30 e 90 dias. A estimativa de quando o índice cruza um limite exige a regressão; a previsão de falha exige, além disso, histórico rotulado.
- **Sem dados de campo.** A proposta não foi validada com dados de sensores em campo, apenas com registros simulados.

### 8.3 O que validar com a Motiva

- Quais alarmes existem e como são classificados em severidade (crítico, maior, menor).
- Qual é o intervalo de preventiva de cada tipo de equipamento.
- Quais trechos têm rota alternativa, para definir a criticidade K de forma objetiva.
- Se o histórico de ordens de manutenção está disponível e com qualidade suficiente para a regressão.

### 8.4 Uso de IA neste trabalho

Ferramentas de IA apoiaram a organização do texto, a revisão da redação e a conferência das contas. Os pesos, as faixas, a escala K, as regras E1 e E2 e a arquitetura foram decididos pelo integrante, que refez os cálculos à mão e conferiu as fontes da seção 9.

## 9. Referências

As referências seguem o formato ABNT simplificado e estão numeradas, e as citações no texto usam esses mesmos números. Só entram fontes confirmadas pela equipe. 

1. FEDERAL HIGHWAY ADMINISTRATION. *Traffic Detector Handbook: Third Edition, Volume I*. Publicação FHWA-HRT-06-108. Washington, DC: FHWA, 2006. Disponível em: https://www.fhwa.dot.gov/publications/research/operations/its/06108/. Acesso em: 02 dez. 2026.

2. FEDERAL HIGHWAY ADMINISTRATION. *Manual on Uniform Traffic Control Devices for Streets and Highways* (MUTCD). 11. ed. Washington, DC: FHWA, 2023. Parte 2, Capítulo 2L (Changeable Message Signs). Disponível em: https://mutcd.fhwa.dot.gov/kno_11th_Edition.htm. Acesso em: 02 dez. 2026.

3. WORLD METEOROLOGICAL ORGANIZATION. *Guide to Instruments and Methods of Observation* (WMO-No. 8). Genebra: WMO, 2023. Edição provisória.

4. ASSOCIAÇÃO BRASILEIRA DE NORMAS TÉCNICAS. *ABNT NBR 5462*: Confiabilidade e mantenabilidade: terminologia. Rio de Janeiro: ABNT, 1994.

5. INTERNATIONAL ORGANIZATION FOR STANDARDIZATION. *ISO 55000*: Asset management: vocabulary, overview and principles. 2. ed. Genebra: ISO, 2024. Disponível em: https://committee.iso.org/sites/tc251/home/projects/published/iso-55000.html. Acesso em: 02 dez. 2026.

6. INTERNATIONAL ORGANIZATION FOR STANDARDIZATION. *ISO 13374-1*: Condition monitoring and diagnostics of machines: data processing, communication and presentation: part 1: general guidelines. Genebra: ISO, 2003.

7. INTERNATIONAL ORGANIZATION FOR STANDARDIZATION. *ISO 13374-2*: Condition monitoring and diagnostics of machines: data processing, communication and presentation: part 2: data processing. Genebra: ISO, 2007.

8. INTERNATIONAL ORGANIZATION FOR STANDARDIZATION. *ISO 13374-3*: Condition monitoring and diagnostics of machines: data processing, communication and presentation: part 3: communication. Genebra: ISO, 2012.

9. INTERNATIONAL ORGANIZATION FOR STANDARDIZATION. *ISO 13374-4*: Condition monitoring and diagnostics of machines: data processing, communication and presentation: part 4: presentation. Genebra: ISO, 2015.

10. INTERNATIONAL ORGANIZATION FOR STANDARDIZATION. *ISO 14224*: collection and exchange of reliability and maintenance data for equipment. 3. ed. Genebra: ISO, 2016.

11. MOBLEY, R. Keith. *An Introduction to Predictive Maintenance*. 2. ed. Amsterdam; Nova York: Butterworth-Heinemann, 2002.

12. KARDEC, Alan; NASCIF, Júlio. *Manutenção: função estratégica*. Rio de Janeiro: Qualitymark, 1998.

13. CORMEN, Thomas H. et al. *Introduction to Algorithms*. 4. ed. Cambridge: MIT Press, 2022.

14. PYTHON SOFTWARE FOUNDATION. *heapq: Heap queue algorithm*. Documentação oficial do Python 3. Disponível em: https://docs.python.org/3/library/heapq.html. Acesso em: 02 dez. 2026.

15. PYTHON SOFTWARE FOUNDATION. *bisect: Array bisection algorithm*. Documentação oficial do Python 3. Disponível em: https://docs.python.org/3/library/bisect.html. Acesso em: 02 dez. 2026.

16. MONTGOMERY, Douglas C.; RUNGER, George C. *Applied Statistics and Probability for Engineers*. 6. ed. Hoboken: Wiley, 2013.

17. RUSSELL, Stuart; NORVIG, Peter. *Artificial Intelligence: A Modern Approach*. 4. ed. Hoboken: Pearson, 2020.

18. STREAMLIT. *Streamlit documentation*. Disponível em: https://docs.streamlit.io. Acesso em: 02 dez. 2026.

19. PLOTLY. *Plotly Python: getting started*. Disponível em: https://plotly.com/python/getting-started/. Acesso em: 02 dez. 2026.

20. FOLIUM. *Folium documentation*. Disponível em: https://python-visualization.github.io/folium/latest/. Acesso em: 02 dez. 2026.

21. FIAP. *Enterprise Challenge 2026 – Motiva: Sprint 1* (enunciado da atividade). FIAP ON, 2026. Material do curso, copiado do portal em 17 nov. 2026.

## 📁 Estrutura de pastas

A entrega usa só o necessário para uma Sprint de pesquisa:

* **`README.md`**: documento central, com as três frentes, o índice de saúde, as regras, o painel, a Sprint 02 e as referências.
* **`ENTREGA.txt`**: o link do repositório, que é o arquivo enviado no FIAP ON.
* **`docs/atividade.md`**: cópia do enunciado da atividade.
* **`docs/diagramas/`**: os três SVGs referenciados no README (arquitetura, matriz de priorização e painel).

Não há pastas `src/` nem `data/`: a Sprint 1 não exige código, e os dados simulados aparecem nas tabelas do README.

## 🔧 Como executar o código

Não há código executável nesta Sprint. Os diagramas abrem em qualquer navegador, e o README pode ser lido direto no GitHub.

## 📎 Links e Observações

### 🔗 Links do Projeto

* **Repositório:** [github.com/IanLinario/fiap-ec-01](https://github.com/IanLinario/fiap-ec-01).

### 📢 Observações Gerais

* **Participação na Competição:** [ ] Sim, aceitamos participar / [X] Não vamos participar.


## 📋 Licença

<img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/cc.svg?ref=chooser-v1"><img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/by.svg?ref=chooser-v1"><p xmlns:cc="http://creativecommons.org/ns#" xmlns:dct="http://purl.org/dc/terms/"><a property="dct:title" rel="cc:attributionURL" href="https://github.com/fiap-tutoria/FIAP-PORTFOLIO-AI">TEMPLATE - FIAP PORTFÓLIO AI</a> por <a rel="cc:attributionURL dct:creator" property="cc:attributionName" href="https://fiap.com.br">FIAP</a> está licenciado sobre <a href="http://creativecommons.org/licenses/by/4.0/?ref=chooser-v1" target="_blank" rel="license noopener noreferrer" style="display:inline-block;">Attribution 4.0 International</a>.</p>
