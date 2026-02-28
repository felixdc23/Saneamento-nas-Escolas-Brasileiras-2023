# Análise da Infraestrutura de Saneamento nas Escolas Brasileiras  
## Censo Escolar 2023

## 📌 Objetivo

Este projeto realiza uma análise comparativa da infraestrutura de saneamento básico das escolas brasileiras com base nos microdados do Censo Escolar 2023.

O foco principal é avaliar desigualdades regionais considerando:

- Abastecimento de água
- Esgotamento sanitário
- Energia elétrica
- Destinação e tratamento de resíduos

A análise incorpora controle por localização da escola (urbana ou rural), permitindo distinguir desigualdades estruturais de efeitos de composição territorial.

---

## 🗂 Base de Dados

- Fonte: Censo Escolar 2023
- Unidade de análise: Escola
- Variáveis principais:
  - `IN_AGUA_INEXISTENTE`
  - `IN_ESGOTO_INEXISTENTE`
  - `IN_ENERGIA_INEXISTENTE`
  - `IN_LIXO_SERVICO_COLETA`
  - `TP_LOCALIZACAO` (1 = Urbana, 2 = Rural)
  - `NO_REGIAO`

---

## 🧠 Metodologia

A análise foi conduzida em três etapas principais:

### 1️⃣ Análise Descritiva Regional

Cálculo do percentual de escolas com ausência de:

- Água
- Esgoto
- Energia
- Coleta de lixo

Agrupamento por região (`NO_REGIAO`).

---

### 2️⃣ Controle por Localização (Urbana vs Rural)

Foi realizado cruzamento entre:
