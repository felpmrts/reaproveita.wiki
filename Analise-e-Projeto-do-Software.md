# 🏗️ Análise e Projeto do Software

Esta página detalha o **Projeto Arquitetural**, o **Projeto de Componentes (UML)**, o **Modelo de Dados**, as **Sketches/Fluxos** e as **Propriedades de Projeto Orientado a Objetos** adotadas no **Reaproveita**, justificadas diretamente por trechos reais do código-fonte.

---

## 1. Projeto Arquitetural

O **Reaproveita** adota o padrão arquitetural **BFF (Backend-for-Frontend)** em camadas, implementado sobre **Next.js 14 (App Router)** com **TypeScript** e integrado ao **Supabase (PostgreSQL 15+ com PostGIS e `pg_cron`)**.

### Decisões Arquiteturais Principais

1. **Separação Estrita Cliente × Servidor (BFF):** o navegador (`React Client Components`) nunca executa mutações diretas (`INSERT`/`UPDATE`/`DELETE`) no banco de dados. Toda requisição de escrita ou consulta sensível atravessa o **Middleware RBAC** (`src/middleware.ts`), os **Route Handlers / Server Actions** (`src/app/api/*`, `src/actions/*`), a validação de contratos (**Zod** em `src/schemas/*`), a camada de domínio (`src/services/*`) e a camada de persistência orientada a objetos (`src/repositories/*`).
2. **Isolamento de Credenciais:** chaves privilegiadas (`SUPABASE_SERVICE_ROLE_KEY`, `SESSION_SECRET`, `CRON_SECRET`) residem estritamente no servidor Node.js, sem jamais vazar para o bundle do navegador.
3. **Consistência ACID e Controle de Concorrência no Banco:** operações críticas de estoque e ciclo de vida (`reserve_food_batch`, `cancel_food_batch_reservation`, `confirm_food_batch_pickup`, `expire_overdue_food_batches`, moderação administrativa e auditoria de papéis) são encapsuladas em **funções PL/pgSQL transacionais** com bloqueio pessimista (`SELECT ... FOR UPDATE`) e locks de idempotência (`pg_advisory_xact_lock`).
4. **Persistência Dual (Supabase ↔ In-Memory):** os repositórios implementam interfaces orientadas a objetos (`IUserRepository`, `IEstablishmentRepository`), alternando automaticamente entre persistência em **PostgreSQL/Supabase** (produção) e **In-Memory** (desenvolvimento local zero-config e suíte de 225 testes automatizados).

### 1.1. Diagrama de Arquitetura Geral (BFF + Supabase)

```mermaid
flowchart TB
    Browser["Cliente Web / PWA (React 18 + Tailwind CSS)"]

    subgraph NextServer["Next.js 14 App Router (Camada BFF e SSR)"]
        Middleware["src/middleware.ts (Guarda de Sessão e RBAC)"]
        Routes["Route Handlers e Server Actions (Validação Zod + RBAC)"]
        Services["Camada de Serviços / Domínio (Urgência, Haversine, Auth, Reservas)"]
        Repos["Camada de Repositórios OO (Supabase ou In-Memory)"]
    end

    subgraph Supabase["Supabase (Infraestrutura de Dados)"]
        PG["PostgreSQL 15+ e PostGIS (GIST, B-Tree, Triggers e RPCs PL/pgSQL)"]
        Auth["Supabase Auth"]
        Cron["pg_cron (Execução a cada 1 min: expire_overdue_food_batches)"]
    end

    Nominatim["OpenStreetMap Nominatim (Geocodificação Reversa)"]

    Browser -->|"HTTPS + Cookie HttpOnly"| Middleware
    Middleware --> Routes
    Routes --> Services
    Services --> Repos
    Repos -->|"service_role (Server-only)"| PG
    Repos -.-> Auth
    Cron -->|"Expira lotes vencidos"| PG
    Routes -.->|"Consulta endereço por lat/lng"| Nominatim
```

### 1.2. Diagrama de Sequência — Reserva Atômica e Retirada Presencial

```mermaid
sequenceDiagram
    actor R as Receptor (RECEIVER)
    participant ResAPI as POST /api/receiver/reservations
    participant DB as PostgreSQL RPC (PL/pgSQL)
    actor D as Doador (DONOR)
    participant PickupAPI as POST /api/donor/reservations/[id]/confirm-pickup

    R->>ResAPI: Solicita reserva (batchId, quantity, requestId)
    ResAPI->>DB: reserve_food_batch() com advisory lock + FOR UPDATE
    alt Saldo suficiente e lote ACTIVE no prazo
        DB->>DB: Abate estoque e marca CLOSED se saldo chegar a 0
        DB-->>ResAPI: Retorna reserva ACTIVE (HTTP 201)
        ResAPI-->>R: Código único da reserva para retirada presencial
    else Estoque insuficiente, expirado ou CLOSED
        DB-->>ResAPI: Exceção de regra de negócio
        ResAPI-->>R: HTTP 409 (BATCH_UNAVAILABLE / BATCH_EXPIRED)
    end

    Note over R,D: Retirada presencial no estabelecimento
    D->>PickupAPI: Confirma baixa por código (reservationId, requestId)
    PickupAPI->>DB: confirm_food_batch_pickup() valida dono (RN03) e status ACTIVE
    alt Reserva ativa e válida (RN11 / RN12)
        DB->>DB: UPDATE status = COMPLETED + grava food_batch_reservation_history
        DB-->>PickupAPI: Retorna confirmação e métricas atualizadas (HTTP 200)
        PickupAPI-->>D: Indicador de alimentos resgatados atualizado (RN16)
    else Já concluída, cancelada ou expirada
        DB-->>PickupAPI: Exceção de conflito
        PickupAPI-->>D: HTTP 409 (sem baixa duplicada)
    end
```

### 1.3. Diagrama de Estados — Estabelecimento e Lote de Alimentos

```mermaid
stateDiagram-v2
    state "Estabelecimento (RN02)" as Est {
        [*] --> PENDING: Cadastro pelo Doador
        PENDING --> APPROVED: Admin aprova
        PENDING --> REJECTED: Admin rejeita com justificativa
        REJECTED --> PENDING: Doador corrige e reenvia
        APPROVED --> SUSPENDED: Admin suspende com motivo
        SUSPENDED --> APPROVED: Admin reativa
    }

    state "Lote de Alimentos (RF05 / RF13)" as Batch {
        [*] --> ACTIVE: Publicação (estabelecimento APPROVED)
        ACTIVE --> INACTIVE: Doador inativa manualmente
        ACTIVE --> CLOSED: Doador encerra ou estoque chega a 0
        INACTIVE --> CLOSED: Doador encerra definitivamente
        ACTIVE --> EXPIRED: Validade ou coleta vencida (pg_cron)
        INACTIVE --> EXPIRED: Validade ou coleta vencida (pg_cron)
    }
```

---

## 2. Projeto de Componentes (Diagramas UML)

O sistema foi modularizado em pacotes coesos com direção única de dependência (Interface → BFF/Rotas → Serviços de Domínio → Repositórios → Banco de Dados).

### 2.1. Diagrama UML de Componentes / Pacotes

```mermaid
flowchart LR
    subgraph UI["Pacote: Presentation (src/components + src/app/**/page.tsx)"]
        UIAuth["auth (LoginForm, RegisterForm, RoleNavigation)"]
        UIBatch["food-batches (Catalog, SearchFilters, DetailsView, Form, ManageForm)"]
        UIRes["reservations (ReceiverReservationsList, ReceiverHistoryList, DonorReservationsPanel)"]
        UIDonor["donor e establishments (DonorDashboard, EstablishmentForm)"]
        UIAdmin["admin (AdminConsole)"]
    end

    subgraph BFF["Pacote: API / BFF (src/app/api + src/actions + src/middleware.ts)"]
        MW["Middleware RBAC"]
        AuthAPI["Rotas Auth e Perfil"]
        EstAPI["Rotas Estabelecimentos e Geocoding"]
        BatchAPI["Rotas Lotes e Expiração"]
        ResAPI["Rotas Reservas (Receptor e Doador)"]
        AdminAPI["Rotas Admin (Moderação, Papéis, Métricas)"]
    end

    subgraph Domain["Pacote: Domain e Validation (src/services + src/schemas + src/lib)"]
        Schemas["Schemas Zod (auth, user, establishment, food-batch, reservation)"]
        Services["Services (auth, user, establishment, food-batch, reservation)"]
        Security["Segurança (rbac.ts, auth.ts, password.ts, admin-session.ts)"]
    end

    subgraph Data["Pacote: Persistence OO (src/repositories + supabase/migrations)"]
        UserRepo["IUserRepository (Supabase / InMemory)"]
        EstRepo["IEstablishmentRepository (Supabase / InMemory)"]
        BatchRepo["FoodBatch e Reservation Repository"]
        AdminRepo["Admin Repository e Auditoria"]
    end

    UI --> BFF
    BFF --> Schemas
    BFF --> Security
    BFF --> Services
    Services --> Data
```

### 2.2. Diagrama UML de Classes (Backend Orientado a Objetos)

O backend adota programação orientada a objetos com **interfaces de repositório**, **implementações polimórficas** (produção Supabase × memória), **fábricas de resolução de dependência** e **hierarquia tipada de exceções de domínio**:

```mermaid
classDiagram
    class IUserRepository {
        <<interface>>
        +findByEmail(email: string) Promise~UserEntity~
        +findById(id: string) Promise~UserEntity~
        +findByIds(ids: string[]) Promise~UserEntity[]~
        +create(input: CreateUserRecordInput) Promise~UserEntity~
        +update(id: string, input: UpdateUserProfileInput) Promise~UserEntity~
    }

    class SupabaseUserRepository {
        +findByEmail(email: string) Promise~UserEntity~
        +findById(id: string) Promise~UserEntity~
        +findByIds(ids: string[]) Promise~UserEntity[]~
        +create(input: CreateUserRecordInput) Promise~UserEntity~
        +update(id: string, input: UpdateUserProfileInput) Promise~UserEntity~
    }

    class InMemoryUserRepository {
        -usersById: Map~string, UserEntity~
        -userIdByEmail: Map~string, string~
        +findByEmail(email: string) Promise~UserEntity~
        +findById(id: string) Promise~UserEntity~
        +findByIds(ids: string[]) Promise~UserEntity[]~
        +create(input: CreateUserRecordInput) Promise~UserEntity~
        +clear() Promise~void~
    }

    class IEstablishmentRepository {
        <<interface>>
        +create(ownerId: string, input: CreateEstablishmentInput) Promise~EstablishmentEntity~
        +findById(id: string) Promise~EstablishmentEntity~
        +findByIds(ids: string[]) Promise~EstablishmentEntity[]~
        +findByCnpj(cnpj: string) Promise~EstablishmentEntity~
        +findByOwner(ownerId: string) Promise~EstablishmentEntity[]~
        +updateStatus(id: string, status: EstablishmentStatus) Promise~EstablishmentEntity~
        +updateOwned(id: string, ownerId: string, patch: UpdateEstablishmentInput) Promise~EstablishmentEntity~
    }

    class SupabaseEstablishmentRepository {
        +create(ownerId: string, input: CreateEstablishmentInput) Promise~EstablishmentEntity~
        +findById(id: string) Promise~EstablishmentEntity~
        +findByOwner(ownerId: string) Promise~EstablishmentEntity[]~
        +updateOwned(id: string, ownerId: string, patch: UpdateEstablishmentInput) Promise~EstablishmentEntity~
    }

    class InMemoryEstablishmentRepository {
        -establishments: Map~string, EstablishmentEntity~
        -establishmentIdByCnpj: Map~string, string~
        +create(ownerId: string, input: CreateEstablishmentInput) Promise~EstablishmentEntity~
        +findById(id: string) Promise~EstablishmentEntity~
        +findByOwner(ownerId: string) Promise~EstablishmentEntity[]~
        +clear() Promise~void~
    }

    class Error {
        +name: string
        +message: string
    }

    class UnauthorizedError {
        +statusCode: 401
        +code: "UNAUTHORIZED"
    }

    class ForbiddenError {
        +statusCode: 403
        +code: "FORBIDDEN"
    }

    class ReservationCancellationError {
        +statusCode: 403 | 404 | 409
        +code: ReservationCancellationErrorCode
    }

    class PickupConfirmationError {
        +statusCode: 403 | 404 | 409
        +code: PickupConfirmationErrorCode
    }

    class FoodBatchUnavailableForReservationError {
        +code: "BATCH_UNAVAILABLE" | "BATCH_EXPIRED"
        +reason: FoodBatchReservationBlockReason
    }

    IUserRepository <|.. SupabaseUserRepository
    IUserRepository <|.. InMemoryUserRepository
    IEstablishmentRepository <|.. SupabaseEstablishmentRepository
    IEstablishmentRepository <|.. InMemoryEstablishmentRepository

    Error <|-- UnauthorizedError
    Error <|-- ForbiddenError
    Error <|-- ReservationCancellationError
    Error <|-- PickupConfirmationError
    Error <|-- FoodBatchUnavailableForReservationError
```

### 2.3. Diagrama UML de Implantação (Deployment)

```mermaid
flowchart TB
    subgraph ClientNode["Nó: Dispositivo do Usuário (Desktop / Mobile)"]
        WebApp["Navegador Moderno (PWA React 18)"]
    end

    subgraph VercelNode["Nó: Vercel Cloud (Runtime Node.js 20 LTS)"]
        EdgeMW["Edge Middleware (src/middleware.ts)"]
        NextApp["Next.js 14 Server (SSR + Route Handlers BFF)"]
    end

    subgraph SupabaseNode["Nó: Supabase Cloud (PostgreSQL 15+ Managed)"]
        DB["PostgreSQL 15+ + PostGIS + Triggers + RPCs"]
        PgCron["Extensão pg_cron (Job de Expiração 1/1 min)"]
        SupaAuth["Supabase Auth"]
    end

    subgraph ExternalNode["Nó: Serviço Externo"]
        OSM["OpenStreetMap Nominatim API"]
    end

    WebApp -->|"HTTPS (TLS)"| EdgeMW
    EdgeMW --> NextApp
    NextApp -->|"HTTPS / Service Role"| DB
    NextApp -.->|"HTTPS"| SupaAuth
    NextApp -.->|"HTTPS (Geocoding)"| OSM
    PgCron --> DB
```

### 2.4. Modelo Entidade-Relacionamento (PostgreSQL 15+)

```mermaid
erDiagram
    users ||--o{ establishments : "possui (owner_id)"
    users ||--o{ food_batches : "publica (published_by)"
    users ||--o{ food_batch_reservations : "reserva (receiver_id)"
    users ||--o{ admin_moderation_audit : "modera (actor_id)"
    users ||--o{ admin_role_audit : "altera papel"

    establishments ||--o{ food_batches : "oferta (establishment_id)"
    establishments ||--o{ admin_moderation_audit : "auditado em"

    food_batches ||--o{ food_batch_history : "versionado em"
    food_batches ||--o{ food_batch_reservations : "recebe"

    food_batch_reservations ||--o{ food_batch_reservation_history : "auditada em"

    users {
        uuid id PK
        varchar name
        varchar email UK
        user_role role "DONOR | RECEIVER | ADMIN"
        boolean is_active
        boolean is_primary_admin
    }

    establishments {
        uuid id PK
        uuid owner_id FK
        varchar cnpj UK
        geometry location "Point 4326 (GIST)"
        establishment_status status "PENDING | APPROVED | REJECTED | SUSPENDED"
        text review_notes
        timestamptz reviewed_at
    }

    food_batches {
        uuid id PK
        uuid establishment_id FK
        uuid published_by FK
        integer available_quantity
        timestamptz expires_at
        timestamptz pickup_ends_at
        text status "ACTIVE | INACTIVE | CLOSED | EXPIRED"
        integer revision
    }

    food_batch_reservations {
        uuid id PK
        uuid batch_id FK
        uuid receiver_id FK
        uuid request_id
        integer quantity
        text status "ACTIVE | CANCELLED | COMPLETED"
        timestamptz completed_at
        uuid completed_by FK
    }
```

---

## 3. Descrição das Sketches / Fluxo Conceitual

Antes de codificar as telas de catálogo, reserva, painel do doador e governança administrativa, o time estruturou o fluxo visual em 4 macroetapas (presente na imagem `docs/images/reaproveita-fluxo.jpg` exibida na [Home](Home)) e o mapa de telas no documento de especificação (`docs/documentacao-reaproveita.pdf`, seção 7). Esse alinhamento prévio garantiu consistência entre as histórias desenvolvidas em paralelo pelos 6 integrantes (ex.: a integração direta entre o código gerado em `ST15`, o cancelamento em `ST16`, o acompanhamento em `ST17`, a fila em `ST18` e a confirmação de retirada por código em `ST19`).

---

## 4. Propriedades de Projeto Aplicadas (com Trechos Reais de Código)

### 4.1. Inversão de Dependência (DIP), Polimorfismo e Padrão Repository (OO)

Os serviços de domínio dependem de interfaces abstratas (`IUserRepository`, `IEstablishmentRepository`), nunca de detalhes concretos de banco de dados. Uma função fábrica seleciona em tempo de execução entre `SupabaseEstablishmentRepository` e `InMemoryEstablishmentRepository`, promovendo **baixo acoplamento** e **alta testabilidade**.

*Trecho real de `src/repositories/establishment.repository.ts`:*
```ts
export interface IEstablishmentRepository {
  create(ownerId: string, input: CreateEstablishmentInput): Promise<EstablishmentEntity>;
  findById(id: string): Promise<EstablishmentEntity | null>;
  findByIds(ids: string[]): Promise<EstablishmentEntity[]>;
  findByCnpj(cnpj: string): Promise<EstablishmentEntity | null>;
  findByOwner(ownerId: string): Promise<EstablishmentEntity[]>;
  updateStatus(id: string, status: EstablishmentStatus): Promise<EstablishmentEntity | null>;
  updateOwned(id: string, ownerId: string, patch: UpdateEstablishmentInput): Promise<EstablishmentEntity | null>;
}

export function getEstablishmentRepository(): IEstablishmentRepository {
  if (isSupabaseConfigured() && process.env.SUPABASE_SERVICE_ROLE_KEY) {
    return new SupabaseEstablishmentRepository();
  }
  return getInMemoryEstablishmentRepository();
}
```

### 4.2. Encapsulamento e Hierarquia de Exceções de Domínio

As regras de segurança (`RN03`, `RN14`) e máquina de estados (`RN09`–`RN12`) lançam classes especializadas que encapsulam o código semântico de negócio e o status HTTP correspondente, centralizando o tratamento de erros nas rotas sem duplicar lógica.

*Trecho real de `src/lib/rbac.ts`:*
```ts
export class ForbiddenError extends Error {
  public readonly statusCode = 403 as const;
  public readonly code = 'FORBIDDEN' as const;

  constructor(message = 'Acesso negado. Você não possui permissão para realizar esta operação.') {
    super(message);
    this.name = 'ForbiddenError';
  }
}

export function requireEstablishmentOwnership(
  user: Pick<UserEntity, 'id' | 'role'>,
  establishmentOwnerId: string
): void {
  if (user.role !== 'DONOR') {
    throw new ForbiddenError('Apenas usuários com perfil Doador podem gerenciar estabelecimentos.');
  }
  if (user.id !== establishmentOwnerId) {
    throw new ForbiddenError(
      'Acesso negado. O Doador pode gerenciar apenas estabelecimentos aos quais está vinculado.'
    );
  }
}
```

### 4.3. Alta Coesão e Validação Estrita de Contratos na Fronteira

Todo payload externo é validado antes de alcançar a camada de domínio utilizando schemas estritos (`.strict()`) em **Zod**, impedindo *mass assignment* e dados inconsistentes.

*Trecho real de `src/schemas/reservation.schema.ts`:*
```ts
export const cancelReservationSchema = z
  .object({
    status: z.literal('CANCELLED'),
    reason: z
      .string()
      .trim()
      .max(300, 'O motivo do cancelamento deve ter no máximo 300 caracteres.')
      .optional(),
  })
  .strict();
```

### 4.4. Integridade Transacional e Idempotência no PostgreSQL (`RN08`, `RN11`, `RN12`)

Para garantir confiabilidade sob concorrência real, a baixa presencial valida posse do estabelecimento, expiração e executa atualização condicional atômica (`WHERE status = 'ACTIVE'`), protegendo contra baixa dupla e garantindo replay seguro em retentativas de rede.

*Trecho real de `supabase/migrations/20261122000004_reservation_pickup_confirmation.sql`:*
```sql
-- RN12: Atualização atômica condicional WHERE status = 'ACTIVE'
UPDATE public.food_batch_reservations
   SET status = 'COMPLETED',
       completed_at = checked_at,
       completed_by = p_donor_id,
       pickup_confirmation_request_id = COALESCE(p_request_id, pickup_confirmation_request_id)
 WHERE id = reservation.id
   AND status = 'ACTIVE'
 RETURNING * INTO reservation;

IF NOT FOUND THEN
  RAISE EXCEPTION 'RESERVATION_ALREADY_COMPLETED' USING ERRCODE = '23514';
END IF;
```

---

- Anterior: **[📊 Gestão do Projeto (Scrum)](Gestao-do-Projeto)** · Próxima: **[🎯 Conclusão e Lições Aprendidas](Conclusao)**
