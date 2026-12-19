# Arquitetura

## Visão geral

Duas metades:

- **Offline (no meu computador, 1 vez por mês):** baixa os CSVs do CNPJ (dezenas de GB) e os
  dados do IBGE, filtra os CNAEs da v1 e agrega por município × CNAE × ano. Resultado: uma
  tabela de cerca de 100 MB, exportada também em Parquet.
- **Online:** só os agregados sobem para um Postgres gratuito. A API Spring Boot consulta e
  combina esses números; o front em React mostra busca, ranking e gráficos.

```
Fontes públicas (CNPJ + IBGE)
        │
        ▼
Ingestão e agregação (Spring Batch / DuckDB)   ← offline
        │
        ▼
Tabela agregada (município × CNAE × ano)
        │  upload mensal
        ▼
Postgres na nuvem  ◄──  API Spring Boot  ◄──  Front React   ← online
```

A base bruta nunca sai do meu computador. Esse padrão se chama pré-agregação.

## Modelo de dados (v1)

| Tabela | Colunas principais | Linhas (aprox.) |
| --- | --- | --- |
| `municipio` | `codigo_ibge` (PK), `codigo_receita`, `nome`, `uf`, `populacao`, `pib_per_capita` | 5.570 |
| `cnae` | `subclasse` (PK), `descricao`, `divisao` | 20 a 30 na v1 |
| `metrica_setor_municipio` | `codigo_ibge`, `cnae`, `ano` (PK composta), `ativas`, `aberturas`, `fechamentos` | ~1,7 milhão |

O score não é gravado: a API calcula a partir dessas tabelas, então os pesos mudam sem recarga.

## Endpoints planejados (v1)

- `GET /api/health`
- `GET /api/cnaes?busca=`
- `GET /api/municipios?busca=`
- `GET /api/metricas?municipio=&cnae=`
- `GET /api/ranking?cnae=&uf=&popMin=&popMax=` (paginado)

## Stack

- **Back:** Java 21, Spring Boot (versão estável mais recente), Spring Batch, Spring Data JPA,
  Flyway, springdoc-openapi, Caffeine.
- **Dados:** PostgreSQL online; DuckDB para explorar e conferir os dados offline.
- **Front:** React, TypeScript, Vite, TanStack Query, Recharts.
- **Testes e CI:** JUnit 5, MockMvc, Testcontainers, GitHub Actions.

## Estrutura do repositório

```
radar-saturacao/
├── backend/      # Spring Boot (API + jobs de ingestão)
├── frontend/     # React + Vite + TypeScript
├── data/         # scripts DuckDB e amostras pequenas (sem a base bruta)
├── http/         # arquivos .http do REST Client
├── docs/         # ROADMAP, ARQUITETURA, DEVLOG, dicionário de dados
├── docker-compose.yml
├── CLAUDE.md
└── README.md
```

## Armadilhas conhecidas dos dados

- Arquivos do CNPJ em Latin-1, separados por `;`.
- O código de município da Receita não é o código do IBGE: precisa de tabela de equivalência.
- Datas vazias ou inválidas aparecem; definir a regra de descarte na Fase 1.
- A base não cobre negócios informais, e há empresas "ativas" que já não funcionam.

## Registro de decisões

Anote aqui cada decisão importante: data, o que foi decidido, alternativas e por quê.

- 2026-12-19: base principal = CNPJ + IBGE, por município. Google Maps descartado
  (pago e termos proíbem armazenar dados). Bairro/raio ficam fora da v1 (exige geocodificação).
- 2026-12-19: pré-agregação offline para caber em planos gratuitos.
