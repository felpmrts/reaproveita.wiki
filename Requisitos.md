# 📋 Requisitos e Histórias do Projeto

Esta página reúne todas as **Histórias de Usuário** cadastradas no Jira (com seu status final de entrega), os **Requisitos Funcionais (`RF01`–`RF15`)**, as **Regras de Negócio (`RN01`–`RN16`)** e os **Requisitos Não-Funcionais (`RNF01`–`RNF08`)** do projeto **Reaproveita**.

---

## 1. Histórias do Projeto e Status de Entrega

Todas as **23 histórias** planejadas para o MVP foram desenvolvidas, integradas com testes automatizados e entregues até o encerramento da Sprint 4.

| Código | Épico / Domínio | História de Usuário | Sprint | Status |
| :---: | :--- | :--- | :---: | :---: |
| **ST01** | Identidade e Acesso | Cadastro de contas de usuários (`DONOR` / `RECEIVER`) com unicidade de e-mail (`RN01`) | Sprint 2 | ✅ Entregue |
| **ST02** | Identidade e Acesso | Autenticação (login), encerramento de sessão (logout) e controle de sessão via Cookie `HttpOnly` | Sprint 2 | ✅ Entregue |
| **ST03** | Identidade e Acesso | Consulta e atualização do perfil do usuário autenticado (`/perfil`, `GET/PATCH /users/me`) | Sprint 2 | ✅ Entregue |
| **ST04** | Identidade e Acesso | Controle de Acesso Baseado em Papéis (`RBAC` — `RN03`, `RN14`), middleware e guardas de rota | Sprint 2 | ✅ Entregue |
| **ST05** | Estabelecimentos | Cadastro de estabelecimento comercial com CNPJ, endereço e geocodificação (`SCRUM-16`) | Sprint 2 | ✅ Entregue |
| **ST06** | Estabelecimentos | Gerenciamento e edição de estabelecimento vinculado pelo Doador | Sprint 3 | ✅ Entregue |
| **ST07** | Gestão de Ofertas | Publicação de lotes de alimentos excedentes com termo sanitário (`RN04`, `RN05`) e validação de aprovação (`RN02`) | Sprint 3 | ✅ Entregue |
| **ST08** | Gestão de Ofertas | Edição, inativação, encerramento de ofertas com controle otimista (`revision`) e histórico (`food_batch_history`) | Sprint 3 | ✅ Entregue |
| **ST09** | Descoberta e Catálogo | Visualização detalhada de lote (`/lotes/[id]`), dados do estabelecimento e disponibilidade (`SCRUM-74/75/76`) | Sprint 3 | ✅ Entregue |
| **ST10** | Descoberta e Catálogo | Listagem do catálogo de ofertas ativas (`/explorar`) filtrando lotes aptos e vigentes | Sprint 3 | ✅ Entregue |
| **ST11** | Descoberta e Catálogo | Pesquisa textual e filtros combinados (categoria, validade, janela de retirada e quantidade mínima) | Sprint 3 | ✅ Entregue |
| **ST12** | Descoberta e Catálogo | Cálculo de distância geográfica (Haversine / PostGIS) e filtro/ordenação por proximidade | Sprint 4 | ✅ Entregue |
| **ST13** | Ciclo de Vida (TTL) | Expiração automática de lotes vencidos (`pg_cron` + rotina SQL + `POST /api/food-batches/expire`, `RN13`) | Sprint 3 | ✅ Entregue |
| **ST14** | Descoberta e Catálogo | Motor de Urgência com cálculo de prazo restante e indicadores visuais (`CRITICAL`, `HIGH`, `MEDIUM`, `LOW`) | Sprint 4 | ✅ Entregue |
| **ST15** | Gestão de Reservas | Reserva atômica de quantidades com controle de concorrência (`FOR UPDATE`), idempotência e encerramento automático ao zerar estoque (`RN06`–`RN08`) | Sprint 3 | ✅ Entregue |
| **ST16** | Gestão de Reservas | Cancelamento de reserva ativa pelo Receptor com estorno condicional ao lote válido, bloqueio de concluídas e histórico (`SCRUM-33`, `RN09`, `RN10`) | Sprint 3 | ✅ Entregue |
| **ST17** | Gestão de Reservas | Acompanhamento de reservas pelo Receptor com endereço/janela de retirada e atualização de status | Sprint 3 | ✅ Entregue |
| **ST18** | Operação de Retirada | Gerenciamento das reservas recebidas pelo Doador com identificação do receptor, quantidade, horário previsto e consulta de status (`SCRUM-36`) | Sprint 3 | ✅ Entregue |
| **ST19** | Operação de Retirada | Confirmação de retirada presencial idempotente por código da reserva, registro de responsável/horário e atualização dos indicadores de impacto (`SCRUM-37`, `RN11`, `RN12`, `RN16`) | Sprint 3 | ✅ Entregue |
| **ST20** | Histórico e Impacto | Histórico completo e auditável de operações de reservas, cancelamentos e retiradas (`RF12`, `RN15`) | Sprint 4 | ✅ Entregue |
| **ST21** | Histórico e Impacto | Dashboard analítico do Doador com indicadores de alimentos publicados, reservados e efetivamente resgatados (`RF15`, `RN16`) | Sprint 4 | ✅ Entregue |
| **ST22** | Governança Admin | Console administrativo de moderação (aprovar, rejeitar com justificativa/reenvio e suspender estabelecimentos) + trilha de auditoria (`SCRUM-41`) | Sprint 4 | ✅ Entregue |
| **ST23** | Governança Admin | Dashboard administrativo global com métricas consolidadas e gestão hierárquica de administradores (`SCRUM-42`) | Sprint 4 | ✅ Entregue |

> **Taxa de entrega:** **23 de 23 histórias entregues (100%)**, validadas por **40 arquivos de teste e 225 testes automatizados**.

---

## 2. Requisitos Funcionais (`RF01`–`RF15`)

| Código | Descrição | Atendimento |
| :---: | :--- | :---: |
| **RF01** | Cadastrar e gerenciar contas de usuários da plataforma. | ✅ Atendido |
| **RF02** | Cadastrar e gerenciar dados cadastrais, operacionais e coordenadas geográficas de estabelecimentos comerciais. | ✅ Atendido |
| **RF03** | Realizar autenticação (login), encerramento de sessão (logout) e controle de sessão ativa via cookies `HttpOnly`. | ✅ Atendido |
| **RF04** | Consultar e atualizar informações do perfil do usuário autenticado. | ✅ Atendido |
| **RF05** | Publicar, editar, inativar e gerenciar lotes de alimentos excedentes. | ✅ Atendido |
| **RF06** | Consultar listagens de ofertas ativas e visualizar a página de detalhes de cada lote. | ✅ Atendido |
| **RF07** | Pesquisar e filtrar ofertas por nome do alimento, categoria, data de validade, disponibilidade e localização. | ✅ Atendido |
| **RF08** | Localizar estabelecimentos comerciais e ofertas próximas à localização informada pelo usuário. | ✅ Atendido |
| **RF09** | Reservar quantidades disponíveis de um lote de alimentos ativo em tempo real. | ✅ Atendido |
| **RF10** | Cancelar reservas ativas em conformidade com as regras de negócio. | ✅ Atendido |
| **RF11** | Registrar e confirmar a retirada presencial dos alimentos reservados pelo estabelecimento. | ✅ Atendido |
| **RF12** | Manter o registro histórico completo e auditável de ofertas, reservas, cancelamentos e retiradas. | ✅ Atendido |
| **RF13** | Controlar automaticamente a validade e a expiração temporal de ofertas e reservas (`pg_cron`). | ✅ Atendido |
| **RF14** | Calcular e apresentar indicadores visuais de urgência para escoamento dos lotes (Motor de Urgência). | ✅ Atendido |
| **RF15** | Disponibilizar painéis analíticos (dashboards) com indicadores de alimentos publicados, reservados e efetivamente resgatados. | ✅ Atendido |

---

## 3. Requisitos Não-Funcionais (`RNF01`–`RNF08`)

| Código | Atributo de Qualidade | Especificação | Como foi garantido no Reaproveita |
| :---: | :--- | :--- | :--- |
| **RNF01** | **Usabilidade** | Interface simples, intuitiva e responsiva (*mobile-first*), exigindo o mínimo de cliques para buscar, reservar e confirmar retiradas. | Layout responsivo em Tailwind CSS, diálogos nativos acessíveis (`<dialog>`), máscaras automáticas de CNPJ/CEP/telefone e feedback visual imediato (`role="status"` / `role="alert"`). |
| **RNF02** | **Desempenho** | Consultas de ofertas, filtros geoespaciais e reservas devem responder em menos de 3 segundos em condições normais. | Índices espaciais `GIST` (PostGIS), índices parciais (`WHERE status = 'ACTIVE'`, `WHERE status = 'COMPLETED'`), índices `B-Tree` em chaves estrangeiras e consultas em lote (`findByIds`) evitando problema N+1. |
| **RNF03** | **Segurança** | Senhas com hash criptográfico, RBAC estrito, sessões em cookies `HttpOnly` e isolamento de credenciais sensíveis. | Hash `scrypt` com salt aleatório de 16 bytes + `timingSafeEqual`, assinatura `HMAC-SHA256` para sessões `ADMIN`, `src/middleware.ts` + guardas `requireRole` / `requireEstablishmentOwnership`, e `SUPABASE_SERVICE_ROLE_KEY` estritamente no servidor. |
| **RNF04** | **Integridade e Confiabilidade** | Conformidade ACID total nas operações de abatimento, estorno e baixa de estoque, prevenindo condições de corrida. | Funções transacionais PL/pgSQL (`reserve_food_batch`, `cancel_food_batch_reservation`, `confirm_food_batch_pickup`) com `SELECT ... FOR UPDATE`, `pg_advisory_xact_lock`, constraints `CHECK (available_quantity >= 0)` e triggers de máquina de estados. |
| **RNF05** | **Manutenibilidade** | Arquitetura modular com separação clara entre UI, validação/regras de domínio e persistência de dados. | Separação rigorosa em camadas (`src/components`, `src/app/api`, `src/schemas`, `src/services`, `src/repositories`, `src/lib`) + 40 arquivos de testes automatizados (225 casos) no Vitest. |
| **RNF06** | **Escalabilidade** | Estrutura lógica e de dados preparada para acoplar novos módulos sem reescrita do núcleo. | Interfaces de repositório desacopladas (`IUserRepository`, `IEstablishmentRepository`), migrations SQL versionadas incrementalmente (15 migrations) e arquitetura BFF pronta para deploy serverless na Vercel + Supabase. |
| **RNF07** | **Compatibilidade** | Compatível com navegadores modernos (Chrome, Firefox, Edge e Safari) em desktop e mobile. | Padrões Web/HTML5 nativos (`<dialog>`, API de geolocalização do navegador) sobre React 18 / Next.js 14 e CSS responsivo via Tailwind CSS. |
| **RNF08** | **Privacidade (LGPD)** | Coleta e exibição de dados pessoais restritas ao estritamente necessário para reserva, retirada e auditoria (Lei nº 13.709/2018). | Projeções explícitas de DTOs (ex.: painel do doador recebe apenas `id`, `name` e `phone` do receptor, jamais expondo `passwordHash`, `authUserId` ou dados sensíveis), verificadas em testes automatizados. |

---

## 4. Resumo das Regras de Negócio (`RN01`–`RN16`)

- **RN01 — Unicidade de Usuário:** e-mail exclusivo case-insensitive (`LOWER(btrim(email))`).
- **RN02 — Validação de Estabelecimento:** apenas estabelecimentos `APPROVED` podem publicar lotes.
- **RN03 — Vínculo de Autorização:** Doador só gerencia estabelecimentos, ofertas e retiradas próprios.
- **RN04 — Validade na Publicação:** bloqueio de cadastro de lote com data/hora de validade no passado.
- **RN05 — Responsabilidade Sanitária:** aceite obrigatório (`fitForConsumption: true`) na publicação.
- **RN06 — Consistência de Estoque:** `CHECK (available_quantity >= 0)` no PostgreSQL.
- **RN07 — Validação de Reserva:** exige lote `ACTIVE`, saldo suficiente e prazos vigentes.
- **RN08 — Controle de Concorrência:** bloqueio pessimista (`SELECT ... FOR UPDATE`) em reservas simultâneas.
- **RN09 — Estorno por Cancelamento:** cancelamento válido devolve saldo ao lote somente se ainda vigente.
- **RN10 — Imutabilidade de Concluída:** reservas `COMPLETED` não podem ser canceladas ou modificadas.
- **RN11 — Pré-condição de Retirada:** somente reservas `ACTIVE` e dentro da validade permitem baixa.
- **RN12 — Unicidade de Baixa (Idempotência):** uma reserva não pode ter retirada confirmada duas vezes.
- **RN13 — Bloqueio de Ofertas Expiradas:** expiração automática via `pg_cron` (1 em 1 min) e bloqueio em runtime.
- **RN14 — RBAC Estrito:** segregação total entre `DONOR`, `RECEIVER` e `ADMIN`.
- **RN15 — Rastreabilidade e Auditoria:** tabelas dedicadas de histórico de lotes, reservas, moderação e papéis.
- **RN16 — Contabilização de Impacto:** indicadores de alimentos resgatados somam **exclusivamente** reservas `COMPLETED`.

---

- Anterior: **[🏠 Introdução (Home)](Home)** · Próxima: **[📊 Gestão do Projeto (Scrum)](Gestao-do-Projeto)**
