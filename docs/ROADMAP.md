# Roadmap

10 fases, de 13 a 19 semanas no total, com umas 10 horas por semana.
Cada fase termina com algo funcionando e um checkpoint: se não consigo fazer o
checkpoint sem consultar nada, a fase ainda não acabou.

Escopo da v1: 20 a 30 CNAEs populares, todos os municípios do Brasil, densidade,
aberturas e fechamentos, ranking de cidades e uma tela simples.
Fora da v1: bairros, mapas, IA, login, tempo real.

---

## Fase 0: Setup e fundamentos (1 semana)

**Objetivo:** Spring Boot rodando, conectado a um Postgres em Docker, e um React chamando a API.
**Conceitos:** estrutura de um projeto Spring, injeção de dependência, `application.yml` e profiles, Docker Compose.

- [x] Criar o repositório no GitHub com README, licença MIT e `.gitignore`
- [x] Gerar o backend no Spring Initializr (Web, Data JPA, PostgreSQL, Flyway, Validation, Actuator)
- [x] Criar o `docker-compose.yml` com o Postgres
- [ ] Fazer um endpoint `GET /api/health` e testá-lo com um arquivo `.http`
- [ ] Criar o frontend com Vite (React + TypeScript) e mostrar a resposta do health na tela

**Entregável:** `docker compose up` + `./mvnw spring-boot:run` + `npm run dev` funcionando.
**Checkpoint:** explicar o que acontece, do `main` até a resposta HTTP, quando chamo `/api/health`.

## Fase 1: Entender os dados (1 a 2 semanas)

**Objetivo:** conhecer a base do CNPJ antes de escrever código de ingestão.
**Conceitos:** ETL, encoding (arquivos em Latin-1, separados por `;`), dicionário de dados, qualidade de dados.

- [ ] Baixar um arquivo de estabelecimentos e as tabelas auxiliares (CNAEs, municípios)
- [ ] Explorar com DuckDB: contar linhas, ver a situação cadastral, achar datas inválidas
- [ ] Escolher os 20 a 30 CNAEs da v1 (padaria, salão, pet shop, academia, farmácia...)
- [ ] Montar a tabela de equivalência entre o código de município da Receita e o código do IBGE
- [ ] Baixar a população por município do IBGE
- [ ] Escrever `docs/dicionario-de-dados.md` com cada campo usado e as armadilhas encontradas

**Entregável:** um script DuckDB em `data/` que gera a tabela agregada de um estado.
**Checkpoint:** explicar como defini "empresa ativa", "abertura" e "fechamento", e quais erros a base tem.

## Fase 2: Modelagem e banco (1 semana)

**Objetivo:** esquema do banco com migrações versionadas.
**Conceitos:** normalização, chaves, índices, migrações com Flyway, mapeamento JPA.

- [ ] Escrever as migrações `V1__municipio.sql`, `V2__cnae.sql` e `V3__metrica.sql`
- [ ] Criar as entidades e os repositories JPA
- [ ] Carregar municípios e CNAEs com um seed simples
- [ ] Criar os índices pensando nas consultas do ranking

**Entregável:** banco criado do zero só com `./mvnw spring-boot:run`.
**Checkpoint:** justificar cada índice e dizer qual consulta ele acelera.

## Fase 3: Ingestão com Spring Batch (2 a 3 semanas)

**Objetivo:** levar o que o script DuckDB fazia para dentro do Spring, de forma robusta.
**Conceitos:** Job, Step, chunk, `ItemReader` / `ItemProcessor` / `ItemWriter`, retomada após falha, inserção em lote.

- [ ] Job que lê os CSVs em streaming, filtra os CNAEs da v1 e converte para o código IBGE
- [ ] Step de agregação que grava as métricas por município × CNAE × ano
- [ ] Tratamento de linhas inválidas com `skip` e log do que foi descartado
- [ ] Rodar com um estado pequeno, depois com o Brasil inteiro, e medir tempo e memória
- [ ] Comparar o resultado com o do script DuckDB da Fase 1

**Entregável:** um comando que popula o banco a partir dos arquivos baixados.
**Checkpoint:** explicar o que acontece se o job cair na metade e por que o chunk não carrega tudo na memória.

## Fase 4: API REST (1 a 2 semanas)

**Objetivo:** expor as métricas com uma API bem desenhada.
**Conceitos:** camadas (controller, service, repository), DTOs, validação, paginação, tratamento global de erros, OpenAPI.

- [ ] `GET /api/cnaes?busca=` para o autocomplete
- [ ] `GET /api/municipios?busca=` com UF e população
- [ ] `GET /api/metricas?municipio=&cnae=` com a série histórica
- [ ] `GET /api/ranking?cnae=&uf=&popMin=&popMax=` paginado
- [ ] `@ControllerAdvice` devolvendo erros no formato Problem Details
- [ ] Swagger UI com springdoc

**Entregável:** API documentada em `/swagger-ui.html` e um `.http` para cada endpoint.
**Checkpoint:** explicar por que a API devolve DTOs, não entidades.

## Fase 5: Métricas e score (1 a 2 semanas)

**Objetivo:** transformar números em uma resposta comparável entre cidades.
**Conceitos:** regras de negócio isoladas em services, consultas agregadas, testes unitários de regra.

- [ ] Densidade: empresas ativas por mil habitantes
- [ ] Saldo: aberturas menos fechamentos nos últimos 3 anos
- [ ] Comparação com a mediana das cidades da mesma faixa de população
- [ ] Score de 0 a 100 com pesos configuráveis no `application.yml`
- [ ] Testes unitários de cada fórmula com casos-limite (cidade sem empresas, população zero)

**Entregável:** o ranking ordenado pelo score.
**Checkpoint:** defender os pesos escolhidos e dizer em que caso o score engana.

## Fase 6: Testes e CI (1 semana, mas começar já na Fase 2)

**Objetivo:** confiar no código sem testar tudo na mão.
**Conceitos:** pirâmide de testes, Testcontainers, `@SpringBootTest` vs `@WebMvcTest`, GitHub Actions.

- [ ] Testes de repository com Postgres real via Testcontainers
- [ ] Testes de controller com MockMvc
- [ ] Teste de ponta a ponta do job com um CSV pequeno de exemplo
- [ ] Workflow do GitHub Actions rodando os testes a cada push

**Entregável:** selo de build verde no README.
**Checkpoint:** quebrar uma regra de propósito e ver qual teste avisa.

## Fase 7: Front em React (2 semanas)

**Objetivo:** uma tela que responde a pergunta do projeto em 10 segundos.
**Conceitos:** componentes, estado, TanStack Query, gráficos com Recharts, filtros na URL.

- [ ] Busca de atividade e cidade com autocomplete
- [ ] Página da cidade: métricas, gráfico de aberturas e fechamentos por ano, comparação com cidades parecidas
- [ ] Página de ranking com filtros por UF e população
- [ ] Estados de carregando, vazio e erro
- [ ] Aviso visível sobre os limites dos dados

**Entregável:** a v1 utilizável localmente.
**Checkpoint:** explicar onde mora cada estado da tela e por quê.

## Fase 8: Cache e performance (1 semana)

**Objetivo:** respostas rápidas com pouco recurso.
**Conceitos:** `EXPLAIN ANALYZE`, índices compostos, cache com Caffeine, invalidação após cada carga.

- [ ] Medir o tempo de cada endpoint antes de otimizar
- [ ] Ler o plano de execução da consulta do ranking e ajustar índices
- [ ] Cachear CNAEs, municípios e ranking, limpando o cache ao fim de cada job
- [ ] Medir de novo e anotar o ganho no DEVLOG

**Entregável:** tabela de antes e depois no README.
**Checkpoint:** explicar quando o cache devolveria um dado errado.

## Fase 9: Deploy grátis e open source (1 semana)

**Objetivo:** qualquer pessoa usa online ou roda localmente com um comando.
**Conceitos:** Dockerfile multi-stage, variáveis de ambiente, pré-agregação offline, documentação para quem chega.

- [ ] Dockerfile do backend e `docker compose up` subindo tudo com dados de exemplo
- [ ] Exportar a tabela agregada em Parquet e publicar nos releases do GitHub
- [ ] Banco gratuito com os agregados, backend num plano gratuito e front na Vercel ou Netlify
- [ ] README com GIF, a pergunta que o projeto responde, como rodar e os limites dos dados
- [ ] Abrir 5 issues "good first issue"

**Entregável:** link público e repositório pronto para receber contribuições.
**Checkpoint:** um amigo clona e roda sem me perguntar nada.

---

## Depois da v1

| Versão | Extra | O que ensina | Esforço |
| --- | --- | --- | --- |
| v1.1 | Taxa de sobrevivência em 2 e 5 anos | SQL com janelas de tempo, coortes | Baixo |
| v1.1 | Perfil por porte (MEI, ME, EPP) | Mais uma dimensão na agregação | Baixo |
| v1.1 | Renda e PIB municipal do IBGE no score | Integrar mais uma fonte, normalização | Baixo |
| v1.1 | Exportar CSV e link compartilhável | Streaming de resposta, estado na URL | Baixo |
| v2 | Mapa por município (GeoJSON do IBGE + React Leaflet) | Dados geográficos sem geocodificação | Médio |
| v2 | Comparador de duas cidades | Reuso de componentes e endpoints | Médio |
| v2 | Sazonalidade de aberturas por mês | Agregação mensal, gráficos | Médio |
| v2 | Botão "explicar com IA" (Spring AI + Claude) | LLM com dados estruturados, cache e custo | Médio |
| v2 | Carga mensal automática | Agendamento, idempotência, alertas | Médio |

Fora de propósito: análise por bairro ou raio, login, scraping do Google Maps, tempo real.
