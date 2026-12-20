# Visão da Mini Plataforma & Roteiro Build in Public — `agents2ai-plug-and-consume`

**Projeto:** Plug and Consume (`agents2ai-plug-and-consume`)  
**Autor / Arquiteto:** Luciano Teixeira (Agents2AI)  
**Data da especificação:** 19/12/2026  
**Formato:** série Build in Public de ~6 semanas, com 7 épicos. Este repositório é a **vitrine pública** da série: a ideia, a visão, o roteiro e o [Prompt Mestre](docs/prompts/PROMPT-MESTRE.md). Os artefatos detalhados e o código serão liberados semana a semana.

---

## 1. Visão em 1 Página

### O problema real
Empresas, gestores e analistas convivem com dois mundos desconectados:
1. **Dados externos críticos** (economia, política, regulação, cibersegurança) vivem espalhados em APIs públicas sem padrão, cada uma com paginação, formato de data e limites diferentes — e conectar cada nova fonte costuma exigir dias de código manual.
2. **Dados internos do dia a dia** continuam presos em arquivos **PDF, planilhas XLS/XLSX, CSV e TXT** enviados por e-mail ou guardados em pastas.

Quando o gestor precisa cruzar "como a Selic e o IPCA evoluíram" com "o que foi votado no Congresso" ou com "a planilha financeira / relatório PDF da própria operação", o processo trava na fila de engenharia — ou vira improviso em planilhas frágeis.

### A proposta de valor
O **`agents2ai-plug-and-consume`** nasce como uma **mini plataforma de dados de ponta a ponta**, construída com rigor de engenharia e usabilidade para área de negócio:
- **Plug-and-consume inteligente:** um agente de IA atua apenas no **Control Plane** — descobre novas APIs públicas (com ou sem OpenAPI), gera um manifesto declarativo YAML + contrato de dados, valida em dry-run e abre um Pull Request para revisão humana.
- **Pipeline determinístico e barato:** no **Data Plane**, zero LLM entra no caminho dos dados. O motor `dlt (rest_api)` executa a ingestão de forma reproduzível, idempotente e auditável, gravando Parquet no Google Cloud Storage (`us-central1`) e alimentando camadas analíticas (Raw → Staging → Marts) no BigQuery (com DuckDB local a custo zero para desenvolvimento e CI).
- **Contrato validado desde o início:** já nos primeiros épicos, a ingestão confere o schema e o contrato de dados de cada fonte e **quebra de forma limpa** quando algo muda, sem corromper as tabelas de destino.
- **Arquivos pré-existentes no mesmo lugar:** upload e normalização estruturada de **PDF, XLS/XLSX, CSV e TXT**, caindo na mesma camada analítica (Parquet + DuckDB/BigQuery) com metadados de origem, prontos para análise isolada ou cruzada com as APIs públicas.
- **Interface de negócio em linguagem natural (NLP):** em vez de exigir SQL ou terminal, o usuário faz perguntas em português, inspeciona o **SQL auditável** (com estimativa de custo antes de rodar) e recebe respostas analíticas em **gráficos, estatísticas, diagramas e infográficos** — com visual limpo (fundo claro, alto contraste e fonte maior).

### O ativo real: as Issues-as-a-Prompt
Com IA escrevendo código, o código pode ser recriado a qualquer momento. O que sustenta o projeto é a especificação: visão, arquitetura e, principalmente, o catálogo de **Issues-as-a-Prompt**, em que cada épico e cada task viram um prompt executável com contexto, arquivos-alvo, subtasks dimensionadas e critérios de aceite. O [Prompt Mestre portátil](docs/prompts/PROMPT-MESTRE.md) permite que qualquer pessoa replique essa especificação no modelo que tiver à mão.

### As 3 APIs reais de referência (snapshot de 19/12/2026)
Os fatos abaixo foram observados em 19/12/2026. APIs públicas mudam: revalide cada endpoint com `curl` antes de implementar.

1. **BCB SGS (Economia — Brasil, sem OpenAPI):** séries 432 (Meta Selic), 433 (IPCA mensal) e 11/1178 (Selic diária). Escolhida por provar descoberta por amostra e armadilhas reais: o endpoint `/dados/ultimos/5` da série 432 retornou datas futuras (jan/2027) e intervalos acima de 10 anos retornaram **HTTP 406**, exigindo fatiamento de janelas.
2. **Câmara dos Deputados (Política — Brasil, com OpenAPI 3.0.1):** `/votacoes` e `/proposicoes` (spec oficial em `/api/v2/api-docs`). Envelope `dados` + `links` e paginação via header HTTP `Link`, provando o contraste de descoberta com e sem especificação.
3. **CISA KEV (Cibersegurança — Global):** catálogo de vulnerabilidades ativamente exploradas (~2 MB, 1.861 registros em 18/12/2026, ETag/Last-Modified), plugado como 3ª API na demonstração final para comprovar generalização internacional.

*(Caso real adicional para simulação de schema drift: **Senado Federal**, onde o formato antigo de data retornou HTTP 400 e endpoints legados já carregam aviso de desativação nos metadados.)*

### O que será entregue ao final do projeto
1. Repositório público completo (`agents2ai-plug-and-consume`) com arquitetura documentada (System Design, SDD, ADRs e catálogo de Issues-as-a-Prompt).
2. Fábrica de conectores declarativos (`dlt rest_api` + manifestos YAML validados por JSON Schema + agente de descoberta com evals offline).
3. Ingestor unificado de arquivos pré-existentes (**PDF, XLS/XLSX, CSV, TXT**) para a mesma camada analítica.
4. Infraestrutura em nuvem no GCP (`us-central1`, dentro do Free Tier e teto de US$ 10) + modo 100% local com DuckDB.
5. Interface web de negócio com consulta em linguagem natural (NLP → SQL auditável), estatísticas, gráficos, diagramas e infográficos exportáveis.
6. Demonstração cronometrada plugando uma nova fonte de dados ao vivo e simulando diagnóstico de *schema drift*.

### Escopo da série pública
A série pública constrói uma plataforma **single-tenant**, pensada para estudo, portfólio e uso individual ou de uma equipe pequena. Recursos corporativos, como multi-tenancy, controle de acesso (RBAC/SSO) e integração com as fontes próprias de uma empresa, ficam fora do escopo aberto e podem ser tratados como adaptação sob demanda pela Agents2AI.

---

## 2. Roteiro Build in Public (Passo a Passo)

Cada marco abaixo corresponde a um épico e gera uma entrega concreta e compartilhável (post + visual/vídeo curto + atualização no repositório).

| Semana / Episódio | Épico | Foco técnico & de negócio | Entregável visível ao público | Gancho narrativo (leitura leve) |
|---|---|---|---|---|
| **Semana 0 — Ep. 0** | Épico 0 | Abertura da série, visão da mini plataforma, arquitetura e catálogo de Issues-as-a-Prompt | Abertura da série + Prompt Mestre disponível para teste | *"Vamos construir em público uma mini plataforma de dados onde a IA pluga novas fontes e o usuário de negócio pergunta em português."* |
| **Semana 1 — Ep. 1** | Épico 1 | Motor determinístico `dlt` + manifesto YAML + BCB SGS + DuckDB local (custo zero) + validação de contrato na ingestão | Primeiro pipeline rodando local + achados reais do BCB | *"Por que tirei a IA do caminho dos dados — e as 2 armadilhas reais que encontramos na API do Banco Central (datas em 2027 e erro 406)."* |
| **Semana 2 — Ep. 2** | Épico 2 | Agente de descoberta (Control Plane) + 2ª API (Câmara dos Deputados) + evals offline | Agente gerando manifesto da Câmara + PR + placar de evals | *"Plugando a 2ª API sem escrever conector na mão: como a IA lê OpenAPI, gera o contrato e passa por provas automatizadas antes de ir para produção."* |
| **Semana 3 — Ep. 3** | Épico 3 | Nuvem GCP (`us-central1`), GCS Parquet, BigQuery Medallion, FinOps + 3ª API (CISA KEV) | Pipeline na nuvem dentro do Free Tier + 3ª API global | *"Como subir dados de economia, Congresso e cibersegurança mundial no BigQuery sem estourar o cartão (o detalhe de região que evita surpresa na fatura)."* |
| **Semana 4 — Ep. 4** | Épico 4 | Ingestão de arquivos pré-existentes (PDF, XLS/XLSX, CSV, TXT) na mesma camada | Upload de planilhas/PDFs cruzando com Selic/IPCA | *"A vida real não vive só de API: colocando PDFs e planilhas da empresa dentro da mesma plataforma, prontos para cruzar com dados públicos."* |
| **Semana 5 — Ep. 5** | Épico 5 | Interface NLP de negócio: pergunta → SQL auditável → gráficos, estatísticas e infográficos | Demo em vídeo da interface respondendo perguntas de negócio | *"De código técnico para decisão de negócio: perguntando em português, vendo o SQL por trás e gerando gráficos e resumos visuais em segundos."* |
| **Semana 6 — Ep. 6** | Épico 6 | *Schema drift* real (Senado), diagnóstico com IA, demo cronometrada e abertura do pacote completo | Vídeo cronometrado do plug + fechamento da série | *"E quando a API muda sem avisar? Simulando quebra real, diagnóstico automático e a entrega final completa da plataforma."* |

---

Voltar ao [README](README.md) · Testar o [Prompt Mestre](docs/prompts/PROMPT-MESTRE.md)
