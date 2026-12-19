# Radar de Saturação

**Vale a pena abrir um negócio do tipo X na cidade Y?**

O Radar de Saturação ajuda a responder essa pergunta com dados públicos. Ele cruza o
cadastro de CNPJ da Receita Federal com dados de população e renda do IBGE para comparar,
por município e atividade econômica (CNAE), quantas empresas existem, quantas abrem e
quantas fecham.

> **Status:** em desenvolvimento, na fase de setup. Ainda não há uma versão utilizável.

## O que a primeira versão vai ter

- Densidade de empresas ativas por mil habitantes
- Aberturas e fechamentos por ano
- Score de 0 a 100, comparando cidades de população parecida
- Ranking de cidades por atividade, com filtros por UF e população

A v1 vai cobrir todos os municípios do Brasil e de 20 a 30 atividades populares, como
padarias, salões de beleza, pet shops e academias.

## Tecnologias

- **Backend:** Java 21, Spring Boot, Spring Batch, PostgreSQL
- **Frontend:** React, TypeScript, Vite
- **Exploração dos dados:** DuckDB

## Limites dos dados

- Negócios informais não aparecem na base do CNPJ.
- Algumas empresas constam como ativas, mas já não funcionam.
- A análise é por município, sem detalhar bairros.

O resultado é um ponto de partida para a pesquisa, não uma recomendação de investimento.

## Documentação

- [Roadmap](docs/ROADMAP.md): fases e progresso do projeto
- [Arquitetura](docs/ARQUITETURA.md): visão geral, modelo de dados e decisões
- [Diário de desenvolvimento](docs/DEVLOG.md): o que foi feito e aprendido em cada sessão

## Licença

Distribuído sob a licença [MIT](LICENSE).
