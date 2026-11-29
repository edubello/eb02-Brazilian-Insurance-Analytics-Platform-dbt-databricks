# 🔎 Source Analysis

## Brazilian Insurance Analytics Platform

Documentação da fase de **Data Discovery e Source Analysis** realizada sobre os dados públicos da SUSEP.

O objetivo desta etapa foi compreender a estrutura dos dados antes da implementação da arquitetura analítica baseada em:

- Databricks
- Delta Lake
- dbt
- Power BI

---

# 🎯 Objetivos da Fase

Antes da construção das camadas Bronze, Silver e Gold, esta etapa buscou responder às seguintes perguntas:

- O que representa cada arquivo?
- Qual é a granularidade dos dados?
- Quais tabelas representam dimensões?
- Quais tabelas representam fatos?
- Existem problemas de qualidade?
- Quais regras de transformação serão necessárias?
- Como deve ser o modelo conceitual inicial?

---

# 📦 Escopo Analisado

Após inventário das fontes disponibilizadas pela SUSEP, foi definido que a primeira versão do projeto terá foco exclusivamente no mercado de seguros.

## Arquivos principais

### Dimensões

```text
Ses_cias.csv
Ses_ramos.csv
ses_gruposramos.csv
```

### Fato

```text
Ses_seguros.csv
```

---

# 📚 Inventário da Fonte

A base da SUSEP disponibiliza aproximadamente 40 arquivos distribuídos em diferentes domínios.

## Seguros

```text
Ses_seguros
SES_UF2
SES_ValoresMovRamos
Ses_rmovram
ses_provramos
Ses_ramos
ses_gruposramos
```

## Empresas

```text
Ses_cias
Ses_grupos_economicos
Ses_part_acion
Ses_Administradores
ses_contatos
Ses_dependencias
```

## Provisões e Solvência

```text
Ses_prov
SES_prov_segprev
Ses_seg_prov_det
Ses_pl_margem
Ses_limite_ret
LimiteRetProxVig
```

## Resseguros

```text
Ses_Cessoes_Recebidas
SES_VALORESRESMOVGRUPOS
```

## Previdência e Capitalização

```text
ses_pgbl_*
ses_vgbl_*
ses_prev_*
ses_cap_*
```

---

# 🏗️ Estrutura Identificada

## Dimensão Seguradora

**Arquivo**

```text
Ses_cias.csv
```

**Campos**

```text
Coenti
Noenti
Cogrupo
Nogrupo
```

---

## Dimensão Ramo

**Arquivo**

```text
Ses_ramos.csv
```

**Campos**

```text
coramo
noramo
```

---

## Dimensão Grupo de Ramos

**Arquivo**

```text
ses_gruposramos.csv
```

**Campos**

```text
GRACODIGO
GRANOME
```

---

## Fato Principal

**Arquivo**

```text
Ses_seguros.csv
```

**Campos de negócio**

```text
damesano
coenti
cogrupo
coramo
```

**Métricas**

```text
premio_direto
premio_retido
premio_ganho

sinistro_direto
sinistro_retido
sinistro_ocorrido

desp_com
receita_resseguro
rvne
```

---

# 📐 Granularidade

A seguinte combinação foi analisada:

```python
damesano
coenti
coramo
```

Resultado:

```text
0 registros duplicados
```

✅ Granularidade confirmada

```text
1 linha

=

1 mês
+
1 seguradora
+
1 ramo
```

---

# 🧪 Validação dos Relacionamentos

## Seguradoras

Relacionamento validado entre:

```text
Ses_seguros.coenti
```

e

```text
Ses_cias.Coenti
```

### Resultado inicial

```text
281 seguradoras órfãs
```

### Investigação

Foi identificado que os códigos possuíam formatos diferentes devido à existência de espaços em branco à direita.

### Tratamento

```sql
TRIM(Coenti)
```

### Resultado final

```text
281 órfãos
↓
0 órfãos
```

✅ Integridade referencial validada.

---

## Ramos

Relacionamento validado entre:

```text
Ses_seguros.coramo
```

e

```text
Ses_ramos.coramo
```

### Resultado inicial

Foram identificados códigos sem correspondência.

### Tratamento

```sql
TRIM(coramo)
```

### Resultado

A maioria dos registros foi reconciliada.

Entretanto permaneceram:

```text
60 códigos sem correspondência
```

---

# 🔍 Descobertas

## Finding #001

Os campos chave necessitam tratamento de espaços em branco.

Campos impactados:

```text
Coenti
coramo
```

---

## Finding #002

A estrutura dos ramos possui múltiplos níveis de classificação.

Foram encontrados registros associados a:

```text
Grupo de Ramos
```

e

```text
Ramos
```

---

## Finding #003

Parte dos códigos inicialmente classificados como órfãos pertencem à tabela:

```text
ses_gruposramos
```

Exemplos:

```text
11
12
13
15
17
21
22
```

---

## Finding #004

Após o cruzamento entre:

```text
Ses_ramos

+

ses_gruposramos
```

permaneceram:

```text
53 códigos sem classificação identificada
```

Exemplos:

```text
23
31
33
34
35
36
37
...
```

Esses registros foram documentados para investigação futura.

---

# 🏛️ Modelo Conceitual Inicial

```text
                DIM_TEMPO
                     |
                     |
                     |
DIM_SEGURADORA --- FACT_SEGUROS --- DIM_RAMO
                          |
                          |
                          |
                   DIM_GRUPO_RAMO
```

---

# ✅ Regras Confirmadas para Silver Layer

## Padronização

```sql
TRIM(Coenti)
TRIM(coramo)
```

---

## Validações

```text
coenti IS NOT NULL

coramo IS NOT NULL

damesano IS NOT NULL
```

---

## Integridade Referencial

```text
coenti → Ses_cias

coramo → Ses_ramos
```

---

# ⚠️ Pontos em Aberto

## Ramos sem classificação

Ainda existem:

```text
53 códigos
```

sem correspondência identificada.

A investigação foi registrada para etapas futuras.

Atualmente não representa impedimento para avanço da arquitetura.

---

# 🤖 Uso de IA Durante a Descoberta

Durante esta fase foi utilizado um assistente de IA como parceiro de reflexão técnica.

A IA foi utilizada para:

- levantar hipóteses;
- sugerir validações;
- organizar descobertas;
- estruturar documentação;
- apoiar a investigação.

Todas as decisões e conclusões foram validadas através da análise dos próprios dados.

O uso da IA acelerou a exploração sem substituir a análise crítica necessária para compreensão da fonte.

---

# 🚀 Encerramento da Discovery

A fase de Discovery é considerada concluída.

## Critérios atendidos

- [x] Fonte compreendida
- [x] Escopo definido
- [x] Inventário realizado
- [x] Granularidade identificada
- [x] Dimensões identificadas
- [x] Fato principal identificada
- [x] Regras de qualidade catalogadas
- [x] Modelo conceitual definido
- [x] Riscos documentados

---

# 🎯 Próxima Fase

```text
Sprint 02
Bronze Layer Design
```

Objetivos:

- Modelagem Bronze
- Definição de tipos
- Estratégia Delta Lake
- Estratégia de carga
- Mapeamento Origem → Bronze
- Definição da Silver Layer
