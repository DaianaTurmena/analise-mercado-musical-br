# 🎶 Análise de Dados: O Crescimento do Streaming e a Economia dos Gêneros Musicais no Brasil (Excel + Power Query)

## 1. Visão Geral do Projeto

Este projeto de portfólio visa analisar a dinâmica de crescimento da receita do mercado fonográfico brasileiro, com foco especial na dominância do *streaming* e na popularidade dos principais gêneros musicais.

*   **Objetivo:** Criar uma análise de dados robusta e um dashboard interativo no Microsoft Excel para validar hipóteses sobre o crescimento da receita e a distribuição de popularidade no mercado musical brasileiro.
*   **Ferramentas:** Microsoft Excel (incluindo Power Query para tratamento de dados).
*   **Público:** Recrutadores, Analistas de Dados e entusiastas do mercado musical.

## 2. Pergunta de Negócio e Hipóteses

A análise foi guiada pela seguinte pergunta de negócio:

> "Qual a taxa de crescimento da receita do mercado fonográfico brasileiro proveniente de *streaming* nos últimos 5 anos e como a popularidade de diferentes gêneros musicais se correlaciona com essa receita?"

### Hipóteses Testadas:

| ID | Hipótese | Conclusão |
| :--- | :--- | :--- |
| **H1** | A taxa de crescimento anual da receita de *streaming* no Brasil tem sido consistentemente superior a 20% nos últimos 5 anos. | **REFUTADA** |
| **H2** | O gênero musical Sertanejo é o mais popular no *streaming* no Brasil, e sua popularidade se correlaciona positivamente com o crescimento da receita total do *streaming*. | **PARCIALMENTE VALIDADA** |
| **H3** | A diferença de popularidade entre o Sertanejo e os outros líderes é maior do que a diferença de popularidade entre os gêneros subsequentes. | **REFUTADA** |

## 3. Metodologia e Fontes de Dados

O projeto seguiu uma metodologia de análise de dados baseada em fontes primárias e secundárias:

*   **Coleta de Dados:** Transcrição e compilação de dados de relatórios oficiais.
*   **Tratamento de Dados:** Uso do Power Query (para o TXT de popularidade) e manipulação de dados no Excel.
*   **Análise:** Cálculo de variação percentual (Crescimento Anual) e análise de distribuição de frequência.

### Fontes de Dados:

| Fonte | Conteúdo | Uso |
| :--- | :--- | :--- |
| **Pro-Música Brasil** | Relatórios Anuais da Indústria Fonográfica (2021-2024). | Dados de Faturamento Total e Faturamento de Streaming (R$ Milhões). |
| **ABRAMUS/Datafolha** | Pesquisa de Consumo Musical (Popularidade dos Gêneros). | Dados de Popularidade dos 6 principais gêneros musicais. |

## 4. Resultados e Conclusões (Insights Principais)

### 📊 Insight 1: O Crescimento do Streaming é Volátil (H1 Refutada)

Apesar do crescimento robusto, a análise refutou a hipótese de consistência:

*   **Crescimento Médio Anual:** 17,95%
*   **Anos Abaixo da Meta (20%):** 2020 (19,15%), 2021 (12,95%), 2023 (13,64%).
*   **Conclusão:** O mercado é forte, mas a taxa de crescimento é **volátil**, indicando que a base de assinantes e o consumo não crescem de forma linear.

### 🎶 Insight 2: O Consumo é Compartilhado entre os Líderes (H2 e H3 Refutadas)

A análise de popularidade revelou um cenário de consumo mais distribuído entre os líderes:

*   **H2 (Parcialmente Validada):** O Sertanejo é um dos mais populares (50% de aprovação), e o alto crescimento da receita total sugere que ele é um motor de consumo.
*   **H3 (Refutada):** A diferença de popularidade entre os líderes (Pop, Sertanejo, MPB) é de **0%**, o que indica que o consumo é altamente compartilhado entre os três principais gêneros, e não dominado por um único gênero.

## 5. Estrutura do Repositório

