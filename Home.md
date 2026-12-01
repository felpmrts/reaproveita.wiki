<div align="center">

<img src="https://raw.githubusercontent.com/felpmrts/reaproveita/main/docs/images/reaproveita-banner.jpg" alt="Logo e Banner do Reaproveita — Conectando alimentos excedentes a quem precisa" width="100%" />

# 🌱 Reaproveita — Resgate Inteligente de Alimentos

**Plataforma Web Responsiva (PWA) para resgate presencial de alimentos excedentes, conectando estabelecimentos comerciais a pessoas físicas e instituições sociais.**

*Trabalho Final — Bacharelado em Sistemas de Informação · Disciplina: Processo de Desenvolvimento de Software (PDS) · Profa. Fabíola S. F. Pereira*

</div>

---

## 1. O que é o Reaproveita e o que ele faz?

O **Reaproveita** é uma plataforma web responsiva desenvolvida em **Next.js (App Router)** com **TypeScript**, **Tailwind CSS** e **PostgreSQL 15+ / PostGIS (Supabase)**, projetada para conectar estabelecimentos comerciais do setor alimentício (padarias, restaurantes, hortifrutis e mercados) que possuem alimentos excedentes em plenas condições de consumo a pessoas físicas ou instituições sociais interessadas em resgatá-los presencialmente.

Na prática, o sistema gerencia todo o ciclo de vida do reaproveitamento alimentar em 4 etapas:

<div align="center">
  <img src="https://raw.githubusercontent.com/felpmrts/reaproveita/main/docs/images/reaproveita-fluxo.jpg" alt="Fluxo em 4 etapas do Reaproveita" width="100%" />
</div>

1. **Cadastro e Governança:** Estabelecimentos comerciais (`DONOR`) realizam seu cadastro com CNPJ, endereço e geolocalização. Um Administrador (`ADMIN`) valida e aprova (ou rejeita com justificativa para correção e reenvio) cada estabelecimento antes que ele possa publicar ofertas (`RN02`).
2. **Publicação e Gestão de Lotes:** Estabelecimentos aprovados publicam lotes excedentes informando descrição, categoria, quantidade disponível, condições de armazenamento, prazo de validade, janela de retirada e aceite sanitário obrigatório (`RN04`, `RN05`).
3. **Descoberta Inteligente e Reserva Atômica:** Receptores (`RECEIVER`) exploram o catálogo ordenado pelo **Motor de Urgência** (`CRITICAL`, `HIGH`, `MEDIUM`, `LOW`) e **proximidade geográfica**, aplicando filtros combinados (texto, categoria, validade, janela de coleta, quantidade mínima e distância). Ao reservar, o estoque é abatido atomicamente sem risco de condição de corrida (`RN07`, `RN08`), podendo ser cancelado com estorno automático caso o lote ainda esteja vigente (`RN09`).
4. **Retirada Presencial e Impacto Real:** O receptor apresenta seu código de reserva no estabelecimento e o doador realiza a baixa idempotente da coleta (`RN11`, `RN12`). Apenas retiradas efetivamente confirmadas (`COMPLETED`) são contabilizadas nos indicadores de alimentos resgatados (`RN16`).

### Escopo Claro do Sistema

| O que o Reaproveita **É** | O que o Reaproveita **NÃO É** |
| :--- | :--- |
| Plataforma Web responsiva focada em **retirada presencial** | Aplicativo de delivery ou logística de entregas |
| Canal ágil para escoamento de **lotes excedentes** com validade e urgência | Sistema ERP ou controle comercial completo de estoque |
| Arquitetura **BFF (Backend-for-Frontend)** com persistência ACID e RBAC estrito | Sistema com escrita direta do navegador no banco de dados |
| Plataforma auditável com painéis de impacto para Doador, Receptor e Admin | Marketplace comercial ou sistema de pagamentos financeiros |

---

## 2. Motivação

Diariamente, padarias, mercados, restaurantes e hortifrutis descartam volumes significativos de alimentos próprios para consumo simplesmente por estarem próximos do vencimento ou por sobrarem ao final do expediente — ao mesmo tempo em que famílias e instituições sociais enfrentam insegurança alimentar na mesma região.

Escolhemos desenvolver o **Reaproveita** por três motivos principais:

- **Impacto socioambiental real:** atacar diretamente o desperdício de alimentos por meio de uma ponte digital ágil e gratuita entre quem precisa escoar o excedente em poucas horas e quem pode aproveitá-lo imediatamente.
- **Riqueza de regras de negócio para Engenharia de Software:** o domínio exige desafios técnicos concretos e relevantes para a disciplina de PDS — controle de concorrência em reservas simultâneas (`SELECT ... FOR UPDATE`), idempotência na confirmação de retiradas, expiração temporal automatizada (`pg_cron`), controle de acesso estrito por perfis (`RBAC`), geolocalização (`PostGIS` + Haversine) e trilhas de auditoria completas.
- **Aplicação prática do Scrum em entregas incrementais:** a estrutura do produto permitiu fatiar o desenvolvimento em 4 Sprints coerentes (planejamento/arquitetura → autenticação e estabelecimentos → lotes, catálogo e reservas/retiradas → geolocalização, histórico, dashboards e moderação administrativa), entregando valor funcionando a cada Sprint Review.

---

## 3. Perfis de Usuários

| Perfil | Papel (`role`) | Principais Atribuições |
| :--- | :---: | :--- |
| **Doador / Comerciante** | `DONOR` | Cadastrar/gerenciar estabelecimento, publicar/editar/inativar/encerrar lotes, gerenciar fila de reservas recebidas, confirmar retiradas presenciais por código e acompanhar seu dashboard de impacto. |
| **Receptor / Beneficiário** | `RECEIVER` | Explorar catálogo por urgência e distância, visualizar detalhes dos lotes, reservar quantidades disponíveis, cancelar reservas ativas dentro das regras e acompanhar seu histórico de resgates. |
| **Administrador** | `ADMIN` | Aprovar, rejeitar ou suspender estabelecimentos com motivo auditado, gerenciar papéis de administradores secundários, consultar usuários/ofertas/auditoria e acompanhar indicadores globais. |

---

## 4. Telas do Sistema (Prints)

> **Espaço reservado para os prints das telas do sistema em funcionamento:**

### 4.1. Landing Page e Autenticação (`/`, `/login`, `/register`)
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/9cf832b7-b56b-489e-be84-cd02686bbc43" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d398191c-fbe8-40ac-8d65-68e17e3ec3e1" />

### 4.2. Catálogo Inteligente e Detalhes do Lote (`/explorar`, `/lotes/[id]`)
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f0361daa-3ac8-4fe5-8e03-3a99d5c0039f" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c300216c-8548-4dd2-ad3c-aa58729b6edf" />

### 4.3. Painel do Receptor (`/painel/receptor`)
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/14e2ddbe-c77d-4593-b934-5bb031292838" />

### 4.4. Painel do Doador e Operação de Retiradas (`/painel/doador`, `/painel/doador/lotes`, `/painel/doador/reservas`)
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/106548d8-8214-450b-8e7e-3140eb229026" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a0baa1b8-57fe-4ac2-ab61-a9b0a9376b32" />

### 4.5. Painel Administrativo (`/painel/admin`)
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/cd8a273d-1970-4960-a771-8605eaf5df59" />

---

## Navegação da Documentação

- Próxima página: **[📋 Requisitos e Histórias](Requisitos)**
- **[📊 Gestão do Projeto (Scrum)](Gestao-do-Projeto)**
- **[🏗️ Análise e Projeto do Software](Analise-e-Projeto-do-Software)**
- **[🎯 Conclusão e Lições Aprendidas](Conclusao)**
