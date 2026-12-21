# DEVLOG

Uma entrada curta por sessão, a mais recente no topo. Formato:

```
## AAAA-MM-DD: Fase N, tarefa
- Fiz:
- Aprendi:
- Travei em:
- Próximo:
```

---

## 2026-12-21: Fase 0, repositório, backend e Postgres
- Fiz: JDK 21, `.gitignore`, licença, README e primeiro push (dia 19); backend gerado no Spring
  Initializr; Postgres 17 no Docker Compose; Spring conectado ao banco, com `/actuator/health`
  respondendo `UP`.
- Aprendi: `javac` compila e `java` executa; `JAVA_HOME` indica onde está o JDK; o Spring Boot
  configura o que encontra nas dependências, por isso o JPA exige um banco para iniciar; a senha
  fica no `.env`, e o Spring só o lê por causa do `spring.config.import`.
- Travei em: regras do `.gitignore` (`./pasta` não funciona); primeiro projeto gerado sem as
  dependências; porta 5432 já ocupada pelo Postgres 12 do Windows, resolvido usando a 5433.
- Próximo: criar o `HealthController` (`GET /api/health`) e testá-lo com um arquivo `.http`.

## 2026-12-19: Planejamento
- Fiz: defini a ideia (Radar de Saturação), o escopo da v1, a arquitetura e o roadmap em 10 fases.
- Aprendi: dá para caber num plano gratuito pré-agregando os dados offline; o Mapa de Empresas
  do governo e o Sebrae já mostram contagens, mas não um score comparável nem uma API aberta.
- Travei em: nada ainda.
- Próximo: Fase 0, criar o repositório e o backend no Spring Initializr.
