# Avaliação de Desempenho do PCM — Alfa Alimentos S.A.

## Sobre o projeto

Este projeto consiste no desenvolvimento de um estudo simulado de avaliação do desempenho do Planejamento e Controle da Manutenção (PCM) de uma indústria fictícia do setor alimentício, denominada **Alfa Alimentos S.A.**

O objetivo é desenvolver uma estrutura de gestão da manutenção baseada em dados, contemplando o cadastro de ativos, a elaboração de planos de manutenção, a construção de um histórico de ordens de serviço (OS) e o desenvolvimento de indicadores e dashboards para avaliar o desempenho da manutenção.

A partir das informações estruturadas, foi realizada uma análise crítica dos resultados, buscando identificar oportunidades de melhoria nos processos de planejamento, controle e execução da manutenção, além de propor ações para aprimorar a confiabilidade dos equipamentos, a disponibilidade operacional e a gestão dos recursos.

O projeto foi desenvolvido com uma abordagem próxima à realidade industrial, utilizando dados fictícios e premissas operacionais simuladas.

## Objetivos

- Desenvolver uma estrutura organizada de cadastro e gestão de ativos industriais.
- Classificar os equipamentos de acordo com sua criticidade, considerando fatores relacionados à produção, segurança, qualidade e disponibilidade de sobressalentes.
- Elaborar planos e estratégias de manutenção para os ativos cadastrados.
- Construir um histórico de ordens de serviço contemplando atividades preventivas, preditivas e corretivas.
- Desenvolver indicadores de desempenho para avaliar a eficiência do planejamento, o controle das atividades e o desempenho operacional.
- Criar dashboards interativos para facilitar o acompanhamento dos indicadores e a identificação de desvios.
- Elaborar um diagnóstico do desempenho do PCM e propor ações de melhoria fundamentadas nos resultados obtidos.

## Escopo do projeto

O estudo foi estruturado em três dimensões principais:

### 1. Planejamento

Avaliação da capacidade de organização e programação das atividades de manutenção, considerando indicadores como:

- Aderência ao plano de manutenção;
- Cumprimento da programação.

### 2. Controle

Avaliação da gestão das ordens de serviço, dos recursos empregados e dos custos de manutenção, considerando:

- Backlog de manutenção;
- Participação das ordens corretivas;
- Índice de retrabalho.
- Custos de manutenção;

### 3. Desempenho operacional

Avaliação da confiabilidade e disponibilidade dos equipamentos, considerando:

- MTBF (Mean Time Between Failures);
- MTTR (Mean Time To Repair);
- Disponibilidade;
- Indisponibilidade.

## Desenvolvimento

O projeto foi desenvolvido em etapas complementares:

1. **Cadastro de ativos:** estruturação de uma base de equipamentos industriais, contendo informações técnicas, identificação por TAG, setor de instalação, características operacionais e classificação de criticidade.

2. **Análise de criticidade:** aplicação de uma metodologia de classificação dos ativos em categorias A, B e C, considerando fatores relacionados à produção, segurança, qualidade e disponibilidade de sobressalentes.

3. **Planos de manutenção:** definição das estratégias de manutenção e elaboração de planos preventivos e preditivos para os equipamentos cadastrados.

4. **Histórico de ordens de serviço:** construção de uma base simulada de OS referente ao ano de 2025, contemplando intervenções preventivas, preditivas e corretivas, com informações sobre datas, serviços executados, mão de obra, custos e indisponibilidade.

5. **Indicadores e dashboards:** desenvolvimento de indicadores calculados diretamente no Power BI por meio de medidas DAX, com apresentação dos resultados em dashboards interativos.

6. **Diagnóstico e recomendações:** análise dos resultados obtidos, identificação dos principais problemas e elaboração de um plano de ação para aprimorar o desempenho do PCM.

7. **Melhoria contínua:** utilização do ciclo PDCA como referência para estruturar o processo de planejamento, implementação, verificação e aprimoramento das ações propostas.

## Ferramentas e tecnologias

| Ferramenta | Aplicação |
|---|---|
| Microsoft Excel | Estruturação das bases de dados, cadastro de ativos, planos de manutenção e histórico de OS. |
| Microsoft Power BI | Modelagem, análise de dados e desenvolvimento de dashboards. |
| DAX | Desenvolvimento das medidas e cálculos dos indicadores de desempenho. |

## Resultados e entregáveis

Ao final do desenvolvimento, foram produzidos os seguintes materiais:

- Base estruturada de cadastro de ativos industriais;
- Matriz de classificação de criticidade dos equipamentos;
- Planos e estratégias de manutenção;
- Histórico simulado de ordens de serviço de 2025;
- Indicadores de desempenho do PCM;
- Dashboards interativos no Power BI;
- Relatório técnico com diagnóstico do desempenho da manutenção;
- Plano de ação com recomendações de melhoria.

O projeto demonstra a aplicação integrada de conceitos de PCM, gestão de ativos, análise de dados e melhoria contínua, desde a estruturação das informações até a elaboração de recomendações gerenciais.

## Dashboards

### Visão geral da Manutenção

Este dashboard apresenta uma visão geral sobre os principais indicadores e dados das dimensões do estudo, visando demonstrar de forma rápida a situação atual da manutenção.

![Dashboard geral](Imagens/dashboard_visaogeral.png)

### Planejamento e Programação

Este dashboard apresenta os dados e indicadores da dimensão de planejamento, mostrando a evolução temporal das ordens de serviço, a comparação entre setores, e os motivos para a não execução de atividades programadas.

![Dashboard de planejamento](Imagens/dashboard_planejamento.png)

### Controle

Este dashboard apresenta os dados e indicadores da dimensão de controle, mostrando o backlog e a sua evolução temporal, o retrabalho, a proporção de manutenções corretivas, e a comparação entre setores e entre graus de criticidade.

![Dashboard de controle](Imagens/dashboard_controle.png)

### Confiabilidade dos Ativos

Este dashboard apresenta os dados e indicadores da dimensão de desempenho operacional, mostrando MTBF, MTTR, disponibilidade e indisponibilidade geral da planta, além de mostrar dados individuais de equipamentos e os principais modos de falha relatados nas ordens de serviço.

![Dashboard operacional](Imagens/dashboard_confiabilidade.png)

### Custos

Este dashboard apresenta os dados de custos de manutenção, mostrando o custo total, de mão de obra e de materiais, além de mostrar comparações entre equipamentos, setores, por tipo de manutenção e a evolução temporal dos custos.

![Dashboard de Custos](Imagens/dashboard_custos.png)

## Observações

A Alfa Alimentos S.A. é uma empresa fictícia, e todas as informações operacionais, equipamentos, ordens de serviço, custos e indicadores utilizados no projeto são simulados.

Portanto, os resultados apresentados não representam o desempenho de uma empresa real. O objetivo é demonstrar a aplicação prática de metodologias e ferramentas utilizadas na gestão da manutenção industrial.

---

**Projeto desenvolvido para fins de aprendizado e composição de portfólio profissional nas áreas de Manutenção Industrial, Planejamento e Controle da Manutenção (PCM) e Gestão de Ativos**
