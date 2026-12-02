# Enterprise Challenge - Sprint 1 - Motiva - ENTREGA NA FASE 4

> Copiado do FIAP ON em 17/11/2026 18h52: https://on.fiap.com.br/mod/assign/view.php?id=684211

## Introdução 

ESSA ATIVIDADE DEVE SER ENTREGUE NA FASE 4! 

ESSA ATIVIDADE É AVALIATIVA!

## CHALLENGE 2026 — MOTIVA + FIAP 

Contexto do desafio

A Motiva é uma das maiores empresas de infraestrutura de mobilidade do Brasil, responsável pela operação de rodovias e outros sistemas de transporte. Sua infraestrutura rodoviária utiliza equipamentos tecnológicos essenciais para a segurança dos usuários, a fluidez do tráfego e a continuidade dos serviços.

Entre esses equipamentos estão câmeras de monitoramento (CFTV), painéis de mensagens variáveis (PMV), sistemas de análise de tráfego (SAT), estações meteorológicas (SCA) e dispositivos de comunicação de emergência (Callbox).

A operação desses ativos gera continuamente informações técnicas, registros de funcionamento, alarmes e históricos de manutenção. Entretanto, esses dados podem estar distribuídos em diferentes sistemas e planilhas, dificultando a identificação de problemas e a definição das prioridades de atendimento.

Um equipamento pode apresentar diversos alarmes sem representar um risco imediato, enquanto outro, aparentemente estável, pode apresentar sinais de degradação capazes de comprometer uma operação crítica.

O desafio é transformar esses dados em informações que permitam compreender a condição dos equipamentos, antecipar possíveis falhas e apoiar decisões de manutenção.

Para isso, a Motiva propõe o desenvolvimento de um Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA), uma plataforma capaz de reunir informações técnicas, identificar anomalias, calcular indicadores de saúde e recomendar prioridades de manutenção conforme o risco e o impacto operacional.

Pergunta central do Challenge: Como transformar dados de condição de ativos rodoviários em decisões de manutenção preditiva, rastreáveis e orientadas por risco, por meio de um Centro Inteligente de Monitoramento de Ativos?

O que a equipe deve fazer?

Sua missão agora é desenvolver a primeira Sprint, composta por três frentes de pesquisa. Em cada frente, a equipe deverá investigar os temas apresentados, escolher ao menos uma opção de aprofundamento e documentar os resultados com análise própria.

Prioridade da Sprint 1: pesquisa e documentação. O foco é compreender o problema da manutenção dos equipamentos rodoviários, investigar os dados necessários para seu monitoramento e definir a arquitetura, os indicadores e os critérios de decisão que orientarão o desenvolvimento do Centro Inteligente de Monitoramento de Ativos (CMA).

Esta Sprint não exige a entrega de código funcional. Equipes que desejarem realizar experimentos ou iniciar o desenvolvimento poderão fazê-lo, desde que isso não substitua a documentação obrigatória.

 Frente 1 — contexto e problema

 Pesquise e documente:

- Quais são os principais equipamentos tecnológicos utilizados nas operações rodoviárias e como eles contribuem para a segurança e a continuidade dos serviços;

- Quais falhas podem ocorrer nesses equipamentos, quais informações permitem identificar problemas e quais impactos uma indisponibilidade pode provocar;

- Quais são as diferenças entre manutenção corretiva, preventiva e preditiva, destacando os benefícios de acompanhar continuamente as condições dos ativos.

Opções de aprofundamento — escolha ao menos uma

- Opção A — análise de equipamentos rodoviários: pesquise ao menos três tipos de equipamentos utilizados em rodovias. Para cada um, descreva sua função, os principais problemas que podem ocorrer, os dados que poderiam ser monitorados e as consequências de uma falha;

- Opção B — pesquisa de soluções existentes: investigue ao menos três soluções de monitoramento ou gestão de manutenção de equipamentos. Identifique as funcionalidades oferecidas, os indicadores utilizados, as vantagens e as limitações de cada solução;

- Opção C — análise de cenários operacionais: desenvolva três cenários representando equipamentos em condições normais, de atenção e de criticidade. Descreva os dados associados a cada situação, os possíveis riscos e as ações de manutenção recomendadas.

Frente 2 — base técnica e organização dos dados

Pesquise e documente:

- Quais informações devem compor o cadastro e o histórico dos equipamentos monitorados pelo CMA, incluindo identificação, localização, tipo, condição operacional, ocorrências e criticidade;

- Como os registros podem ser organizados e consultados utilizando estruturas de dados, algoritmos de busca e ordenação;

- Como algoritmos, estruturas condicionais, repetições e funções podem ser utilizados para analisar registros, identificar situações de atenção e produzir indicadores sobre a condição dos equipamentos.

Opções de aprofundamento — escolha ao menos uma

- Opção A — estruturação dos dados: elabore uma proposta de organização dos registros de equipamentos, contemplando os principais atributos de cada ativo. Apresente exemplos de registros simulados e explique como os dados poderão ser consultados e atualizados;

- Opção B — algoritmo de classificação: desenvolva um fluxograma que represente o processamento dos dados de um equipamento e sua classificação em condições normal, atenção ou crítica. Documente as variáveis utilizadas, as regras de decisão e os resultados esperados;

- Opção C — modelagem de indicadores: proponha um modelo matemático para calcular um índice de saúde dos equipamentos, utilizando uma escala de 0 a 100. Identifique as variáveis consideradas, apresente a fórmula de cálculo e demonstre sua aplicação em pelo menos três equipamentos simulados.

Frente 3 — arquitetura e inteligência de decisão

Pesquise e documente:

- Quais serão as principais camadas e funcionalidades do CMA, desde a aquisição e organização dos dados até o diagnóstico, a definição das prioridades e a apresentação das informações;

- Como o sistema poderá combinar a condição dos equipamentos, o risco de falha e a criticidade operacional para produzir recomendações de manutenção;

- Como os resultados serão apresentados aos gestores por meio de um painel contendo gráficos de tendências, comparação dos índices de saúde e visualização da localização dos ativos monitorados.

Opções de Aprofundamento — escolha ao menos uma

- Opção A — regras de diagnóstico e priorização: desenvolva critérios para classificar os equipamentos por condição e criticidade. Defina como essas informações serão utilizadas para recomendar ações como monitorar, inspecionar, programar manutenção ou priorizar atendimento. Apresente exemplos de aplicação das regras;

- Opção B — análise de tendências e previsão: pesquise como a regressão linear simples pode ser utilizada para analisar a evolução de um indicador de condição ao longo do tempo. Defina as variáveis envolvidas, apresente exemplos de dados e explique como os resultados podem auxiliar na identificação de tendências de degradação;

- Opção C — arquitetura da solução: desenvolva um diagrama contendo os principais componentes do CMA, suas responsabilidades e o fluxo de informações entre eles. Descreva como os dados serão recebidos, organizados, processados e transformados em diagnósticos e recomendações.Opções de aprofundamento — escolha ao menos uma

BASES DE DADOS E FONTES SUGERIDAS

- 

Materiais da Motiva

- Apresentação oficial do Challenge 2026.2 – Motiva.

Dados operacionais

Para o desenvolvimento da solução, a equipe poderá utilizar dados reais, públicos ou simulados, criando registros e cenários que representem o funcionamento dos equipamentos rodoviários.

Os dados poderão contemplar:

- Registros históricos de ocorrências e manutenção, reais ou simulados;

- Informações sobre alarmes e condições de funcionamento, obtidas de fontes disponíveis ou geradas por simulação;

- Dados públicos relacionados à infraestrutura e à operação rodoviária;

- Conjuntos de dados simulados pela própria equipe, representando equipamentos em operação normal, degradação ou condição crítica.

A utilização de dados simulados é permitida, desde que os valores e os cenários sejam coerentes com o funcionamento dos equipamentos e possibilitem testar os indicadores, diagnósticos e recomendações de manutenção propostos.

Referências técnicas

- Documentação de algoritmos, fluxogramas e programação Python;

- Materiais sobre estruturas de dados, busca e ordenação;

- Conteúdos de modelagem matemática e análise de funções;

- Materiais de regressão linear simples e fundamentos de inteligência artificial.

Sugestões de dados para modelagem

- Identificação do equipamento;

- Tipo e localização;

- Estado operacional;

- Quantidade e histórico de alarmes;

- Tempo de funcionamento;

- Histórico de inspeções e manutenção;

- Criticidade operacional;

- Índice de saúde do ativo.

Sobre o Uso de Inteligência Artificial

O uso de ferramentas de Inteligência Artificial para apoiar pesquisas, organizar ideias e revisar partes do documento é permitido e incentivado. Ferramentas como ChatGPT, Claude e Gemini podem contribuir para a estruturação do raciocínio, a identificação de referências e a exploração de alternativas técnicas.

Entretanto, o trabalho apresentado deverá refletir a análise e as decisões da equipe.

Isso significa que:

- As pesquisas devem apresentar interpretação e conclusões próprias;

- As fontes utilizadas precisam ser verificadas e corretamente referenciadas;

- A arquitetura, os indicadores e os critérios de decisão devem ser definidos e justificados pela equipe;

- Os integrantes devem compreender e conseguir explicar as propostas apresentadas.

O objetivo é utilizar a Inteligência Artificial como ferramenta de apoio ao desenvolvimento de uma solução fundamentada e coerente com o problema da Motiva.

## ENTREGÁVEL 

O entregável desta Sprint deverá ser um arquivo .TXT contendo o link do repositório GitHub da equipe.

O repositório deverá conter um arquivo README.md bem elaborado, que funcionará como documento central de pesquisa, análise e proposta da solução.

O README deve conter

- Nome da equipe e RMs dos integrantes;

- Descrição do problema e do contexto do desafio;

- Resultados das três frentes de pesquisa, incluindo as opções de aprofundamento escolhidas;

- Definição dos dados e indicadores que serão utilizados para acompanhar a condição dos equipamentos;

- Diagrama da arquitetura do Centro Inteligente de Monitoramento de Ativos;

- Descrição das regras de diagnóstico, classificação e priorização de manutenção;

- Proposta das funcionalidades e visualizações do painel operacional;

- Explicação do papel da análise computacional e da Inteligência Artificial na solução;

- Plano para a Sprint 02, apresentando as funcionalidades a serem desenvolvidas, a sequência de implementação e as tecnologias escolhidas.

Orientações para o README

- Escreva em português claro e direto.

- Utilize títulos e subtítulos para organizar as informações.

- Apresente diagramas, tabelas e exemplos sempre que contribuírem para explicar a solução.

- Inclua os diagramas como imagens no repositório e faça referência a eles no README.

- Justifique as decisões técnicas e os critérios adotados.

- Cite todas as fontes consultadas ao final do documento.
