# Plug and Consume — `agents2ai-plug-and-consume`

**Mini plataforma de dados "plug-and-consume"**, construída passo a passo em público (*Build in Public*) por **Luciano Teixeira (Agents2AI)**.

Um agente de IA ajuda a **plugar novas APIs públicas** (economia, política, tecnologia e cibersegurança) com o mínimo de esforço, enquanto o pipeline de dados roda de forma **100% determinística, previsível e barata**. Arquivos que a empresa já tem (**PDF, XLS/XLSX, CSV e TXT**) entram na mesma base analítica, e o usuário de negócio **pergunta em português**, vê o **SQL auditável** e recebe **gráficos, estatísticas, diagramas e infográficos**.

> **Status:** série Build in Public (~6 semanas, 7 épicos) em construção. Este repositório é a **vitrine pública** da série. Os artefatos detalhados e o código serão liberados semana a semana, até o pacote completo no fim da série.

---

## 💡 A tese: o valor está nas Issues-as-a-Prompt

Com IA escrevendo código, **o código vira commodity**: ele pode ser recriado a qualquer momento, por qualquer modelo, desde que a especificação esteja bem fechada.

O que realmente diferencia um projeto é a **engenharia de especificação**, principalmente um catálogo de **Issues-as-a-Prompt**: cada épico e cada task escritos como um prompt executável, com contexto, arquivos-alvo, subtasks dimensionadas e critérios de aceite. É isso que permite a qualquer IA (inclusive modelos menores) reconstruir o projeto com qualidade previsível.

Por isso, esta vitrine começa pela **ideia, a visão, o roteiro e o prompt mestre** da série.

---

## 🧪 Teste o Prompt Mestre no seu modelo

Copie o [Prompt Mestre portátil](docs/prompts/PROMPT-MESTRE.md) e rode no modelo que você usa, inclusive em modelos menores ou gratuitos. Ele foi escrito para que você consiga **replicar a especificação da ideia** (visão, arquitetura, backlog de Issues-as-a-Prompt e critérios) sem depender de um modelo forte nem de uma equipe de agentes.

Depois, compare o resultado com o que for sendo publicado aqui ao longo da série e conte o que funcionou e o que não funcionou.

---

## 🧱 Arquitetura em 4 camadas

| Camada | O que faz | Tecnologia |
|---|---|---|
| **1. Control Plane (IA)** | Descobre APIs novas (com ou sem OpenAPI), gera manifesto YAML + contrato de dados, faz dry-run, abre PR para revisão humana e ajuda a diagnosticar *schema drift*. Só roda quando entra uma fonte nova ou algo quebra. | Agente LLM + evals offline com fixtures gravadas |
| **2. Data Plane (determinístico)** | Executa a ingestão sem IA no caminho dos dados: paginação, janelas, idempotência, retries, validação de contrato na entrada e leitura de arquivos do usuário. | `dlt` (`rest_api`) + parsers de PDF/XLS/CSV/TXT |
| **3. Storage & Analytics** | Landing Zone em Parquet, camadas Medallion (Raw → Staging → Marts), observabilidade e controle de custo. | GCS Parquet + BigQuery em `us-central1` (Free Tier, teto US$ 10) · DuckDB local a custo zero |
| **4. Camada de negócio** | Pergunta em português → SQL somente `SELECT` e auditável → resultados visuais em fundo claro, alto contraste e fonte maior. | Interface web NLP → SQL + gráficos, diagramas e infográficos |

**APIs de referência:** BCB SGS (economia, sem OpenAPI) · Câmara dos Deputados (política, com OpenAPI) · CISA KEV (cibersegurança global). Senado Federal como caso real de *schema drift*.

---

## 🗺️ Roteiro dos 7 épicos em 6 semanas

| Épico | Foco | Marco Build in Public |
|---|---|---|
| Épico 0 | Fundação, governança e catálogo de Issues-as-a-Prompt | Semana 0 — Abertura da série + arquitetura |
| Épico 1 | Motor determinístico local + BCB SGS + DuckDB + validação de contrato na ingestão | Semana 1 — 1º pipeline local a custo zero |
| Épico 2 | Agente de descoberta + Câmara + evals offline | Semana 2 — Plugando a 2ª API com IA |
| Épico 3 | GCP `us-central1` + BigQuery Medallion + FinOps + CISA KEV | Semana 3 — Nuvem no Free Tier + 3ª API global |
| Épico 4 | Ingestão de arquivos do usuário (PDF, XLS/XLSX, CSV, TXT) | Semana 4 — PDFs e planilhas na mesma base |
| Épico 5 | Interface de negócio NLP → SQL + visuais | Semana 5 — Mini plataforma de dados |
| Épico 6 | *Schema drift* (caso Senado), demo cronometrada e lançamento | Semana 6 — Prova de fogo e entrega completa |

---

## 📚 O que tem nesta vitrine

- [Visão da mini plataforma e roteiro Build in Public](00-visao-e-roteiro-build-in-public.md) — problema, proposta de valor, APIs de referência, escopo da série e roteiro semanal dos 7 épicos.
- [Prompt Mestre portátil](docs/prompts/PROMPT-MESTRE.md) — System Prompt agnóstico de modelo para replicar a especificação da ideia em outras IAs, inclusive modelos mais simples, em etapas copiáveis.

---

## 🔓 Liberação progressiva

A cada semana da série, os artefatos detalhados daquela etapa — documentação de arquitetura, Issues-as-a-Prompt e código — são liberados aqui, até o pacote completo no fim da série.

A série pública é **single-tenant**. Se a sua empresa precisar adaptar a plataforma às próprias APIs e arquivos, com requisitos corporativos, a Agents2AI pode ajudar sob demanda.

Quer acompanhar? Siga a série semanal no LinkedIn, Instagram (@agents2ai) ou X. Dúvidas e sugestões são bem-vindas.
