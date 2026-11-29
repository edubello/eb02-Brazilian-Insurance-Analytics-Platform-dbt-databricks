# 🛡️ Brazilian Insurance Analytics Platform

🇧🇷 Português | [🇺🇸 English](README.en.md)

[![dbt Core](https://img.shields.io/badge/dbt-Core-FF694B?style=flat-square&logo=dbt&logoColor=white)](https://docs.getdbt.com/)
[![dbt + Databricks](https://img.shields.io/badge/dbt-Databricks%20SQL-FF694B?style=flat-square&logo=dbt&logoColor=white)](https://docs.getdbt.com/docs/core/connect-data-platform/databricks-setup)
[![Delta Lake](https://img.shields.io/badge/Storage-Delta%20Lake-blue?style=flat-square)](https://delta.io/)
[![PySpark](https://img.shields.io/badge/Language-PySpark-yellow?style=flat-square&logo=apachespark)](https://spark.apache.org/)
[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![SQL](https://img.shields.io/badge/SQL-Spark%20SQL%20%2F%20ANSI-02569B?style=flat-square&logo=databricks&logoColor=white)](https://docs.databricks.com/sql/)

[![Unity Catalog](https://img.shields.io/badge/Governance-Unity%20Catalog-FF3621?style=flat-square&logo=databricks&logoColor=white)](https://docs.databricks.com/data-governance/unity-catalog/)
[![Medallion Architecture](https://img.shields.io/badge/Architecture-Medallion%20(Bronze%20%7C%20Silver%20%7C%20Gold)-6C47FF?style=flat-square)](https://www.databricks.com/glossary/medallion-architecture)
[![Analytics Engineering](https://img.shields.io/badge/Practice-Analytics%20Engineering-0D9488?style=flat-square)](https://docs.getdbt.com/guides/best-practices)
[![Data Quality](https://img.shields.io/badge/Quality-Fail--Fast%20Gates%20%26%20Quarantine-D97706?style=flat-square)](#-estratégia-de-qualidade-de-dados-planejada)

**Status:** 🚧 Em andamento (últ. atualização: 29/11/2026)
<br>
**Fase atual:** Data Discovery & Source Analysis ✅ concluída → iniciando Bronze Layer

---

## 📌 Sobre o projeto

Projeto de Engenharia de Dados construído com **dados públicos da SUSEP** e **dados sintéticos** para simular operações reais de seguradoras brasileiras.

O objetivo é construir uma plataforma analítica moderna com arquitetura Medallion (Bronze, Silver e Gold), Delta Lake, dbt, testes automatizados, CI/CD e modelagem dimensional voltada a indicadores estratégicos do mercado segurador, desenvolvendo experiência prática em dbt como ponte entre engenharia e análise de dados.

> ⚠️ Projeto de estudo e portfólio. Os dados sintéticos são gerados exclusivamente para fins educacionais.

---

## 🗺️ Status do projeto

| Fase | Status | Descrição |
|------|:------:|-----------|
| Discovery & Source Analysis | ✅ Concluído | Análise exploratória, granularidade, regras de qualidade e relacionamentos |
| Bronze Layer | 🔄 Próximo | Ingestão em Delta Lake (SUSEP + sintéticos) |
| Silver Layer (dbt) | ⏳ Planejado | Limpeza, padronização e validação |
| Gold Layer / Modelagem Dimensional | ⏳ Planejado | Star schema e marts |
| Testes de qualidade (dbt) | ⏳ Planejado | Generic e custom tests |
| CI/CD (GitHub Actions) | ⏳ Planejado | `dbt build` e `dbt test` automatizados |
| Power BI | ⏳ Planejado | Modelo semântico e dashboards |

**Legenda:** ✅ concluído · 🔄 em andamento / próximo · ⏳ planejado

### Entregue na fase de Discovery

- Análise exploratória das fontes
- Validação de granularidade
- Identificação de regras de qualidade
- Mapeamento de relacionamentos

### Próximos passos

1. Bronze Layer
2. dbt Silver Layer
3. Modelagem Dimensional
4. Power BI

---

## 📚 Documentação

- [ROADMAP](docs/ROADMAP.md)
- [ARCHITECTURE](docs/ARCHITECTURE.md)
- [SOURCE_ANALYSIS](docs/SOURCE_ANALYSIS.md)

---
## 🔍 Principais achados do Discovery

### 📐 Granularidade

A tabela principal (`Ses_seguros.csv`) apresentou granularidade consistente:

```text
1 linha
=
1 mês
+
1 seguradora
+
1 ramo
```

A combinação `(damesano, coenti, coramo)` não apresentou registros duplicados, validando o grão da futura tabela fato.

---

### 🧹 Qualidade dos Dados

Durante a análise foram identificados problemas de formatação nas chaves utilizadas nos relacionamentos.

Principais achados:

- espaços em branco à direita em `Coenti` e `coramo`;
- 281 registros inicialmente classificados como órfãos devido à inconsistência de formatação das chaves;
- existência de códigos de ramo sem correspondência imediata nas tabelas de domínio;
- presença de valores nulos em parte dos códigos de ramo.

A aplicação de `TRIM()` eliminou completamente os órfãos relacionados às seguradoras.

---

### 🔗 Relacionamentos

Os principais relacionamentos identificados foram:

```text
Ses_cias
    |
    |-- coenti
    |
Ses_seguros
    |
    |-- coramo
    |
Ses_ramos

ses_gruposramos
    |
    |-- GRACODIGO
```

As tabelas de domínio suportam a construção das dimensões:

- Seguradora
- Ramo
- Grupo de Ramos
- Tempo

---

### 🏗️ Decisões Arquiteturais

Com base nas descobertas da fase Discovery, foram definidas as seguintes decisões:

- utilizar `Ses_seguros.csv` como fato principal da primeira versão do projeto;
- implementar padronização de chaves na Silver Layer através de `TRIM()`;
- modelar inicialmente as dimensões Seguradora, Ramo, Grupo de Ramos e Tempo;
- registrar os códigos de ramo sem domínio identificado para investigação futura;
- encerrar a fase Discovery e iniciar o desenho da Bronze Layer.



📄 Detalhes completos em [SOURCE_ANALYSIS](docs/SOURCE_ANALYSIS.md).


---

## 🎯 Problema de negócio

Seguradoras precisam monitorar continuamente:

- Prêmios emitidos
- Sinistros pagos
- Sinistralidade
- Participação de mercado
- Crescimento por ramo
- Perfil de risco dos clientes

Os dados públicos da SUSEP oferecem uma visão agregada do mercado, enquanto os dados sintéticos permitem simular operações detalhadas de clientes, apólices e sinistros sem expor informações confidenciais.

---

## 🏗️ Arquitetura

```mermaid
flowchart LR
    A["SUSEP<br/>(dados públicos)"] --> B
    S["Dados sintéticos<br/>(clientes, apólices, sinistros)"] --> B

    B[("🥉 Bronze<br/>Delta Lake")] --> C["🥈 Silver<br/>dbt Staging"]
    C --> D["🥇 Gold<br/>Star Schema / Marts"]
    D --> E["Power BI<br/>Modelo semântico"]
    E --> F["Dashboards<br/>executivos"]
```

> Arquitetura-alvo. As camadas são entregues de forma incremental conforme a [tabela de status](#️-status-do-projeto).

---

## ⚙️ Stack tecnológica

| Categoria | Tecnologia | Status |
|-----------|------------|:------:|
| Plataforma | Databricks | ✅ |
| Armazenamento | Delta Lake | 🔄 |
| Processamento | PySpark | 🔄 |
| Transformações | dbt (Databricks SQL) | ⏳ |
| Governança | Unity Catalog | ⏳ |
| Qualidade de dados | dbt tests | ⏳ |
| Versionamento | Git + GitHub | ✅ |
| CI/CD | GitHub Actions | ⏳ |
| Modelagem | Star Schema | ⏳ |
| Analytics | Power BI | ⏳ |
| Linguagens | Python, SQL | ✅ |

---

## 📂 Estrutura do projeto

> Estrutura-alvo. Pastas ainda não criadas serão adicionadas conforme cada fase avançar.

```text
eb_02-Brazilian-Insurance-Analytics-Platform-dbt-databricks
├── data/
├── notebooks/
│   ├── bronze/
│   ├── silver/
│   └── gold/
├── dbt/
│   ├── models/
│   ├── tests/
│   ├── macros/
│   └── snapshots/
├── docs/
├── powerbi/
├── .github/
│   └── workflows/
└── README.md
```

---

## 🥉 Bronze Layer — ⏳ planejada

**Objetivo:** ingerir dados sem transformações significativas, preservando o dado original.

**Fontes**

- SUSEP: prêmios emitidos, sinistros, provisões técnicas, seguradoras
- Sintéticos: clientes, apólices, sinistros, corretores

**Tabelas previstas**

```text
bronze_susep_premios
bronze_susep_sinistros
bronze_clientes
bronze_apolices
bronze_sinistros
```

---

## 🥈 Silver Layer — ⏳ planejada

**Objetivo:** padronizar, limpar e validar os dados.

**Regras previstas:** remoção de duplicidades, tratamento de nulos, padronização de datas, validação de relacionamentos e regras de negócio.

**Modelos dbt previstos**

```text
stg_clientes
stg_apolices
stg_sinistros
stg_susep_premios
stg_susep_sinistros
```

---

## 🥇 Gold Layer — ⏳ planejada

**Objetivo:** disponibilizar dados prontos para análise.

**Dimensões:** `dim_cliente`, `dim_produto`, `dim_tempo`, `dim_seguradora`
**Fatos:** `fact_apolice`, `fact_sinistro`, `fact_mercado`

**Modelo dimensional preliminar** (sujeito a ajustes após a Silver):

```mermaid
erDiagram
    DIM_CLIENTE   ||--o{ FACT_APOLICE  : possui
    DIM_PRODUTO   ||--o{ FACT_APOLICE  : classifica
    DIM_TEMPO     ||--o{ FACT_APOLICE  : emissao
    DIM_SEGURADORA ||--o{ FACT_APOLICE : emite

    FACT_APOLICE  ||--o{ FACT_SINISTRO : gera
    DIM_TEMPO     ||--o{ FACT_SINISTRO : ocorrencia

    DIM_SEGURADORA ||--o{ FACT_MERCADO : reporta
    DIM_PRODUTO   ||--o{ FACT_MERCADO  : ramo
    DIM_TEMPO     ||--o{ FACT_MERCADO  : periodo
```

---

## 📊 KPIs planejados

**Mercado:** Market Share · Crescimento YoY · Ranking de Seguradoras
**Performance operacional:** Sinistralidade · Frequência de Sinistros · Ticket Médio de Sinistros
**Clientes:** Perfil de Risco · Score de Fraude · Lifetime Value

---

## ✅ Estratégia de Qualidade de Dados (planejada)

Abordagem **fail-fast com quarentena**: registros que violam regras críticas interrompem o pipeline ou são desviados para uma área de quarentena para análise, em vez de contaminar as camadas seguintes.

**Generic tests (dbt):** `unique`, `not_null`, `accepted_values`, `relationships`

**Custom tests previstos**

- prêmio > 0
- idade >= 18
- data_sinistro <= data_atual
- apólice vinculada a cliente válido

---

## 🔄 CI/CD (planejado)

Validação automática via GitHub Actions a cada pull request:

```bash
dbt build
dbt test
```

Validações previstas: sintaxe SQL, qualidade dos dados, dependências e integridade dos modelos.

---

## 📈 Dashboards (planejado)

- **Visão executiva:** evolução de prêmios e sinistros, sinistralidade, market share
- **Visão operacional:** performance por produto e por seguradora
- **Visão clientes:** distribuição de risco, segmentação de carteira, indicadores de fraude

---

## 🎓 Objetivos de aprendizado

Databricks · Delta Lake · dbt · Data Quality · Modelagem Dimensional · Analytics Engineering · Engenharia de Dados moderna

---

## 🚀 Como executar

🚧 **Em breve.** As instruções de execução serão adicionadas após a conclusão da Bronze Layer.

---

## 📚 Fonte dos dados

- **Dados públicos:** [SUSEP – Sistema de Estatísticas (SES)](https://www2.susep.gov.br/menuestatistica/ses/)
- **Dados sintéticos:** gerados exclusivamente para fins educacionais e demonstração técnica.

---

## 👨‍💻 Autor

**Eduardo Bello**

- LinkedIn: [linkedin.com/in/eduardo-bello](https://linkedin.com/in/eduardo-bello)
- GitHub: [github.com/edubello](https://github.com/edubello)

⭐ Se o projeto foi útil ou interessante, considere deixar uma estrela no repositório.
