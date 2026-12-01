# 🎯 Conclusão

O desenvolvimento do **Reaproveita** permitiu vivenciar um ciclo completo de engenharia de software — desde o levantamento de requisitos e decisões arquiteturais até a entrega contínua em produção com testes automatizados, controle transacional e governança multi-perfil.

---

## 1. Lições Aprendidas

### 1.1. Em Termos de Processo (Scrum e Gestão)

- **Fatiamento orientado a valor e dependências:** organizar o backlog em Épicos e quebrar cada história em subtarefas claras de banco, backend e frontend (`[BE]` / `[FE]`) facilitou o paralelismo entre os 6 integrantes da equipe e tornou o progresso visível no *Scrum Board* do Jira.
- **Disciplina de Sprint Reviews frequentes:** as revisões em vídeo de até 3 minutos ao final de cada Sprint forçaram o grupo a manter software realmente integrável e funcionando a cada iteração, em vez de deixar a integração toda para a semana final.
- **Gitflow e Pull Requests com verificação automatizada:** trabalhar sempre em branches `feature/*` criadas a partir da `develop`, fazer `fetch`/`rebase` antes de integrar e rodar a suíte de testes antes de cada merge reduziu drasticamente conflitos e impediu que regressões quebrassem funcionalidades já entregues em Sprints anteriores.
- **Documentação viva como contrato entre a equipe:** manter `agent/rules/contex.md`, a especificação do sistema (`RF01`–`RF15`, `RN01`–`RN16`, `RNF01`–`RNF08`) e as migrations SQL versionadas serviu como fonte única de verdade para que diferentes desenvolvedores implementassem módulos interdependentes de forma compatível.

### 1.2. Em Termos de Desenvolvimento Técnico

- **Regras críticas pertencem ao servidor e ao banco de dados:** validar estoque, concorrência (`SELECT ... FOR UPDATE`), imutabilidade de reservas concluídas (triggers) e idempotência diretamente no PostgreSQL + camada BFF garantiu confiabilidade real, independente do comportamento do navegador ou de retentativas de rede.
- **Testes automatizados aceleram a evolução:** construir uma suíte sólida (**40 arquivos e 225 testes automatizados** cobrindo regras unitárias, rotas HTTP de integração e componentes React) deu segurança para refatorar serviços compartilhados (como `reservation.service.ts` e `food-batch.repository.ts`) durante merges paralelos das Sprints 3 e 4.
- **Arquitetura desacoplada facilita desenvolvimento e demonstração:** o padrão Repository com modo dual (**Supabase PostgreSQL** ↔ **In-Memory**) eliminou gargalos de ambiente entre os integrantes e permitiu validar toda a aplicação localmente com zero fricção.

---

## 2. Dificuldades Encontradas e Como Foram Superadas

1. **Dependência direta entre histórias desenvolvidas em paralelo na mesma Sprint:**
   - *Cenário:* Na Sprint 3, histórias do ciclo de reservas (`ST15` Reserva → `ST16` Cancelamento → `ST17` Acompanhamento → `ST18` Fila do Doador → `ST19` Confirmação de Retirada) tocavam os mesmos arquivos centrais (`food-batch.repository.ts` e `reservation.service.ts`).
   - *Solução:* Alinhamento constante entre os integrantes para aguardar o merge da história-base (`ST15`) na `develop` antes de ramificar `ST16`, além do uso sistemático de `git fetch` + `git rebase origin/develop` (como na integração entre `ST17` e `ST18`), resolvendo conflitos de forma limpa e revalidando todos os testes antes do push.

2. **Controle de concorrência e idempotência em dois modos de persistência (PostgreSQL vs. In-Memory):**
   - *Cenário:* Garantir que 20 requisições simultâneas de reserva ou confirmações duplicadas de retirada tivessem exatamente o mesmo comportamento determinístico tanto no PostgreSQL quanto nos testes automatizados em memória.
   - *Solução:* Implementação de `pg_advisory_xact_lock` + `SELECT ... FOR UPDATE` nas RPCs PL/pgSQL e serialização síncrona sem `await` intermediário nos stores em memória, comprovada por testes concorrentes com `Promise.all(...)`.

3. **Alinhamento de segurança e RBAC em múltiplas camadas:**
   - *Cenário:* Impedir elevação de privilégio, acesso cruzado entre doadores (`ID manipulation`) ou rebaixamento indevido do Administrador Principal.
   - *Solução:* Combinação de middleware de rotas (`src/middleware.ts`), guardas de servidor (`requireRole`, `requireEstablishmentOwnership`, `requireReservationOwnership`), cookies `HttpOnly` com assinatura `HMAC-SHA256` para sessões administrativas e testes automatizados específicos de segurança (`401`/`403`).

4. **Ritmo intenso de Sprints curtas (1 a 2 semanas) conciliado com outras disciplinas:**
   - *Cenário:* O volume de funcionalidades planejadas na Sprint 3 exigiu priorização rigorosa para manter a qualidade e o prazo das entregas.
   - *Solução:* Replanejamento consciente de **ST12** e **ST14** para a Sprint 4, permitindo entregar o núcleo transacional completo na Sprint 3 e finalizar 100% das 23 histórias planejadas até o fim da Sprint 4.

---

## 3. Considerações Finais

O projeto **Reaproveita** atingiu integralmente os objetivos técnicos e metodológicos propostos pela disciplina: entregamos uma aplicação web responsiva funcional de ponta a ponta, com backend orientado a objetos, persistência transacional ACID, 225 testes automatizados verdes e um processo Scrum transparente e rastreável do início ao fim.

---

- Anterior: **[🏗️ Análise e Projeto do Software](Analise-e-Projeto-do-Software)** · Voltar ao início: **[🏠 Introdução (Home)](Home)**
