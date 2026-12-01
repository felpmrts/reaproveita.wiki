# 📊 Gestão do Projeto

Esta página documenta o processo de desenvolvimento adotado pela equipe, a organização de papéis, o cronograma e os indicadores quantitativos das 4 Sprints conduzidas com **Scrum**, **Jira** e **GitHub**.

---

## 1. Metodologia de Desenvolvimento

O projeto foi conduzido utilizando a metodologia ágil **Scrum**, adaptada ao calendário acadêmico da disciplina de Processo de Desenvolvimento de Software:

- **Ferramenta de Gestão (Jira):** organização de Épicos (`Epic`), Histórias de Usuário (`Story` — `ST01` a `ST23`), quebra sistemática de todas as histórias de cada Sprint em subtarefas técnicas (`Subtask` com tags `[BE]`, `[FE]`, `[QA]`), estimativa em *Story Points* e acompanhamento contínuo pelo *Scrum Board* (`A fazer` → `Em andamento` → `Concluído`).
- **Fluxo de Versionamento (GitHub — Gitflow simplificado):**
  - `main`: branch estável de produção (integrada ao deploy contínuo na **Vercel**).
  - `develop`: branch de integração das entregas da Sprint.
  - `feature/<historia>`: uma branch dedicada por história, criada a partir da `develop`, integrada via **Pull Requests** com revisão e execução da suíte automatizada (`Vitest` + `tsc` + `next build`).
- **Cerimônias Executadas:**
  - **Definição do Grupo e Tema** (até 16/10) — entrega `[EInicial]`.
  - **Workshop de Requisitos e Kick-off** (21/10) — alinhamento com a cliente (professora) e configuração inicial do Jira.
  - **Sprint 1** (22/10 a 29/10) — criação do backlog, definição de arquitetura/stack e criação do repositório GitHub (`[E1]`).
  - **Sprint Planning (Sprints 2, 3 e 4)** — seleção das histórias, quebra em subtarefas e estimativa de pontos (`[E2-Planning]`, `[E3-Planning]`, `[E4-Planning]`).
  - **Sprint Review (Sprints 2, 3 e 4)** — demonstração em vídeo (máx. 3 min) do Scrum Board atualizado e do software funcionando (`[E2-Review]`, `[E3-Review]`, `[E4-Review]`).
  - **Entrega Final e Seminário** (02/12) — código, Wiki completa e apresentação final (`[EFinal]`).

---

## 2. Equipe e Papéis Assumidos

A equipe é composta por **6 integrantes**, com papéis definidos segundo o Scrum (incluindo o papel dedicado de **Product Owner**):

| Integrante | Usuário GitHub | Papel no Scrum | Principais Contribuições Técnicas no Repositório |
| :--- | :---: | :--- | :--- |
| **Felipe César Martins** | `felpmrts` | **Product Owner (PO)** & Desenvolvedor Full-Stack | Priorização do backlog e validação de critérios de aceite; estrutura inicial, documentação arquitetural, ST01 (cadastro), ST10/ST11/ST13 (catálogo, filtros e expiração `pg_cron`), revisão/integração de PRs, auditoria de papéis e encerramento automático de lotes. |
| **Kaio Antunes Silveira** | `kaiowsz` | **Scrum Master** & Desenvolvedor Full-Stack | Facilitação das cerimônias Scrum e remoção de impedimentos; ST06 (gestão de estabelecimento), ST07/ST08 (publicação e edição de lotes), ST09 (detalhes do lote), ST15 (reserva atômica com idempotência) e ST17 (acompanhamento pelo receptor). |
| **Renan Cesar Vieira Mallagoli** | `RenanMallagoli` | **Desenvolvedor Full-Stack** & Documentação | ST03 (gerenciamento de perfil + validação de segurança contra ID manipulation), ST16 (cancelamento de reserva com estorno atômico e histórico), ST18 (gerenciamento de reservas recebidas pelo doador), ST19 (confirmação de retirada presencial idempotente e indicadores de impacto) e Wiki do projeto. |
| **Lara Machado Barbosa** | `larazquad` | **Desenvolvedora Full-Stack** & Qualidade (QA) | ST02 (autenticação, login, logout e gestão de sessão), ST12/ST14 (cálculo de distância/proximidade e motor de urgência), ST20 (histórico de operações) e ST21 (dashboard de impacto do doador). |
| **Rhyan Videira Barros Guidastre** | `zRhYaN` | **Desenvolvedor Backend** & Segurança (RBAC) | ST04 (controle de acesso baseado em papéis — RBAC, `src/middleware.ts`, guardas de servidor e testes de autorização). |
| **João Marcos de Oliveira Silva**  | `Joaom` | **Desenvolvedor Full-Stack** (Governança & Estabelecimentos) | ST05 (`SCRUM-16` — cadastro de estabelecimento comercial), ST22 (`SCRUM-41` — console administrativo de moderação) e ST23 (`SCRUM-42` — dashboard administrativo global). |

---

## 3. Números do Projeto (Descrição Quantitativa)

### 3.1. Linha do Tempo e Cerimônias

| Marco / Sprint | Período | Principais Entregas |
| :--- | :---: | :--- |
| **Definição de Grupo e Tema** | até 16/10/2026 | Tema Reaproveita, escopo inicial e equipe (`[EInicial]`). |
| **Workshop de Requisitos (Kick-off)** | 21/10/2026 | Alinhamento com a cliente e criação do projeto no Jira. |
| **Sprint 1** | 22/10 a 29/10/2026 | Backlog completo, especificação (RFs/RNs/RNFs), decisão arquitetural e criação do repositório (`[E1]`). |
| **Sprint 2** | 01/11 a 08/11/2026 *(Review 09/11)* | Identidade, Autenticação, Perfil, RBAC e Cadastro de Estabelecimento (**ST01–ST05**). |
| **Sprint 3** | 11/11 a 22/11/2026 *(Review 23/11)* | Gestão de Estabelecimento, Lotes, Catálogo, Expiração, Reservas, Cancelamento e Confirmação de Retirada (**ST06–ST11, ST13, ST15–ST19**). |
| **Sprint 4** | 25/11 a 29/11/2026 *(Review 30/11)* | Proximidade/Distância, Urgência, Histórico de Operações, Dashboard do Doador, Moderação Admin e Dashboard Global (**ST12, ST14, ST20–ST23**). |
| **Entrega Final e Seminário** | 02/12/2026 | Repositório consolidado, Wiki completa e apresentação ao vivo (`[EFinal]`). |

### 3.2. Métricas Consolidadas (Jira + GitHub)

| Indicador | Quantidade |
| :--- | :---: |
| **Total de Sprints executadas** | **4 Sprints** (`PDS-Sprint 1` a `PDS-Sprint 4`) |
| **Data de Kick-off (Workshop de Requisitos)** | **21/10/2026** |
| **Cerimônias formais entregues (Teams + Jira)** | **9 marcos** (`EInicial`, `E1`, `E2-P/R`, `E3-P/R`, `E4-P/R`, `EFinal`) |
| **Total de Work Items cadastrados no Jira** | **111 tickets** (Épicos + 23 Histórias + Subtasks `[BE]`/`[FE]`/`[QA]`) |
| **Histórias de Usuário planejadas / entregues** | **23 / 23 (100%)** |
| **Commits integrados na branch `main`** | **77 commits** |
| **Pull Requests mergeados** | **28 PRs** (PR #1 ao PR #30) |
| **Migrations SQL (PostgreSQL / PostGIS / `pg_cron`)** | **15 migrations** |
| **Endpoints de API (BFF Route Handlers)** | **21 rotas** |
| **Páginas de Interface (App Router)** | **15 páginas** |
| **Testes Automatizados (`Vitest` + `Testing Library`)** | **40 arquivos · 225 testes passando (100%)** |

### 3.3. Gráficos Burndown e Relatórios do Jira

#### Visão Geral dos Relatórios do Jira (111 Work Items)

![Relatório Geral do Jira — Work items by status, type e assignee](https://github.com/user-attachments/assets/36a3fe83-aebf-482d-8a11-a38b0227f0e2)

#### Gráfico Burndown — Sprint 2

![Gráfico Burndown da Sprint 2 no Jira](https://github.com/user-attachments/assets/9a17a802-5024-4b9e-bae1-16a46fd0852c)

#### Gráfico Burndown — Sprint 3

![Gráfico Burndown da Sprint 3 no Jira](https://github.com/user-attachments/assets/8b0b9422-f4b3-4fd4-94e4-fc7c72898fc0)

#### Gráfico Burndown — Sprint 4

![Gráfico Burndown da Sprint 4 no Jira](https://github.com/user-attachments/assets/4f92fef5-7c1a-4560-aa84-59b3f0006c3c)

---

## 4. Análise de Transbordos de Tarefas

Durante a execução das 4 Sprints, a equipe priorizou fechar todas as dependências de núcleo antes de avançar para os módulos analíticos e de refinamento:

- **Sprints 1 e 2:** o planejamento inicial foi concluído dentro do prazo, consolidando a base de autenticação, perfil, RBAC e cadastro de estabelecimentos (`ST01`–`ST05`), com ajustes pontuais de integração de login e fallback em memória resolvidos antes da Sprint 3.
- **Sprint 3 → Sprint 4:** devido ao alto volume de histórias transacionais interdependentes na Sprint 3 (publicação de lotes, catálogo, expiração automática, reserva atômica, cancelamento, acompanhamento, fila do doador e confirmação de retirada — `ST06`–`ST11`, `ST13`, `ST15`–`ST19`), as histórias de refinamento de descoberta geoespacial e indicadores visuais de urgência (**ST12** e **ST14**) foram replanejadas para a **Sprint 4**, onde foram concluídas sem comprometer o cronograma final.
- **Sprint 4:** encerrada com **todas as histórias funcionais entregues** (`ST12`, `ST14`, `ST20`, `ST21`, `ST22`, `ST23`), totalizando 18 tickets concluídos apenas na última semana da Sprint 4 e 100% do MVP funcionando em produção.

---

## 5. Backlog Inicial vs. Backlog Final

### Evidências do Jira

#### Backlog Inicial (Sprint 1 / `[E1]`)

![Backlog Inicial no Jira — Parte 1](https://github.com/user-attachments/assets/8f43a619-f7ea-43d5-ae49-411c35ed7a6d)

![Backlog Inicial no Jira — Parte 2](https://github.com/user-attachments/assets/3a341b9a-f30b-4a7d-bdda-116eeb4ebaf4)

#### Backlog Final (Pós-Sprint 4 — Todas as Sprints Concluídas)

![Backlog Final no Jira — Parte 1](https://github.com/user-attachments/assets/4d924bc7-2f98-40a2-b1f6-21323fcb8c5c)

![Backlog Final no Jira — Parte 2](https://github.com/user-attachments/assets/cda57754-5515-45a7-a55e-3ea51b9c8c36)

### Discussão: O que foi planejado inicialmente foi totalmente executado?

**Sim — 100% do escopo planejado para o MVP foi executado**, e o produto final ainda incorporou refinamentos de robustez operacional identificados durante as revisões:

| Dimensão | Backlog Inicial (Sprint 1) | Backlog Final (Sprint 4) | Avaliação |
| :--- | :--- | :--- | :--- |
| **Autenticação, Perfil e RBAC** | `ST01`–`ST04` | `ST01`–`ST04` + assinatura `HMAC-SHA256` em sessões `ADMIN` e script CLI `seed-admin.mjs` | ✅ 100% executado + reforço de segurança |
| **Estabelecimentos e Moderação** | `ST05`, `ST06`, `ST22` | `ST05`, `ST06`, `ST22` + fluxo completo de rejeição com justificativa e reenvio (`REJECTED → PENDING`) | ✅ 100% executado + melhoria de UX |
| **Lotes, Catálogo, Urgência e TTL** | `ST07`–`ST14` | `ST07`–`ST14` + encerramento automático (`CLOSED`) ao esgotar estoque + geocodificação reversa Nominatim | ✅ 100% executado + automação extra |
| **Reservas, Cancelamento e Retirada** | `ST15`–`ST19` | `ST15`–`ST19` com RPCs PL/pgSQL atômicas, idempotência por `requestId` e bloqueio de duplicidade | ✅ 100% executado com garantias ACID |
| **Histórico e Dashboards de Impacto** | `ST20`, `ST21`, `ST23` | `ST20`, `ST21`, `ST23` + gestão hierárquica de administradores (proteção ao `is_primary_admin`) | ✅ 100% executado + governança auditável |

---

- Anterior: **[📋 Requisitos e Histórias](Requisitos)** · Próxima: **[🏗️ Análise e Projeto do Software](Analise-e-Projeto-do-Software)**
