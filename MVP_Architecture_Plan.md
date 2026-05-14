# MVP Architecture Plan — Aplicație Field Service (Curățenie & DDD)

> **Stack:** Flutter/Dart · FastAPI/Python · PostgreSQL · AWS S3 · Google Maps API  
> **Timeline:** 4 Sprinturi × 2 săptămâni = **8 săptămâni**  
> **Ultima actualizare:** 2026-05-14

---

## 0. ROLURI & PERMISIUNI

Aplicația are **3 roluri distincte**, fiecare cu interfață și flux de autentificare diferit.

| Rol | Cine | Autentificare | Interfață | Poate face |
|-----|------|---------------|-----------|------------|
| `super_admin` | Developer (Andrei) | Email + Parolă (web) | Web — acces total | Tot: conturi, configurări, template-uri, logs, date tehnice |
| `manager` | CEO-ul firmei DDD | Email + Parolă (web) | Web — simplificat | Monitorizare, alocare lucrări, rapoarte, gestionare clienți. **Nu** poate șterge conturi sau modifica configurări sistem |
| `technician` | Angajații de teren | **Număr de telefon + OTP SMS** | Mobile only | Agenda proprie, checklist-uri, poze, proces verbal. Maximum 5 ecrane |

### Matrice permisiuni detaliate

| Resursă | super_admin | manager | technician |
|---------|-------------|---------|------------|
| Gestionare conturi | ✅ CRUD | ❌ | ❌ |
| Clienți & Locații | ✅ CRUD | ✅ Read + Create | ❌ |
| Programări | ✅ CRUD | ✅ CRUD | ✅ Read own + Start/Complete |
| Checklist templates | ✅ CRUD | ✅ Read | ❌ |
| Rapoarte | ✅ All | ✅ Read all | ✅ Create/Sign own |
| Dashboard monitoring | ✅ | ✅ | ❌ |
| Configurări sistem | ✅ | ❌ | ❌ |
| Logs & audit trail | ✅ | ❌ | ❌ |

---

## 1. BACKLOG PE SPRINTURI

### Sprint 1 — Fundație, Auth & Roluri (Săpt. 1–2)

| # | Task | Responsabil | Zile Est. |
|---|------|-------------|-----------|
| S1-1 | Setup repo mono (backend + mobile) + CI/CD schelet | Full-stack | 1 |
| S1-2 | FastAPI project structure, Alembic migrations, PostgreSQL connection | Backend | 2 |
| S1-3 | Modele SQLAlchemy: `users`, `clients`, `locations` (cu 3 roluri) | Backend | 1 |
| S1-4 | Auth email+parolă (JWT, refresh, logout) pentru super_admin & manager | Backend | 1 |
| S1-5 | Auth OTP SMS pentru technician (Redis + SMS.ro) | Backend | 2 |
| S1-6 | RBAC middleware — guard per rol pe toate rutele | Backend | 1 |
| S1-7 | CRUD endpoints: Users, Clients, Locations | Backend | 2 |
| S1-8 | Flutter project setup: arhitectură BLoC + Drift (SQLite offline) | Mobile | 2 |
| S1-9 | Ecran autentificare mobile: input număr telefon → OTP → token storage | Mobile | 2 |
| S1-10 | Infrastructură AWS: RDS PostgreSQL, S3 bucket, ECR, Redis (ElastiCache) | DevOps | 1 |

**Obiectiv Sprint 1:** Toți cei 3 utilizatori se pot loga. Tehnicianul folosește doar telefonul, fără parolă.

---

### Sprint 2 — Scheduling & Programări (Săpt. 3–4)

| # | Task | Responsabil | Zile Est. |
|---|------|-------------|-----------|
| S2-1 | Modele: `appointments`, `checklist_templates`, `checklist_items` | Backend | 1 |
| S2-2 | Endpoints Appointments (CRUD + start/complete/cancel) | Backend | 2 |
| S2-3 | Endpoint `/appointments/today` filtrat per tehnician | Backend | 1 |
| S2-4 | Engine Checklist: template → instanță per programare | Backend | 2 |
| S2-5 | Web Manager: Calendar Drag & Drop (React/Vue cu FullCalendar) | Frontend | 3 |
| S2-6 | Web Manager: Gestiune Clienți + Puncte de Lucru (UI simplificată) | Frontend | 2 |
| S2-7 | Web super_admin: Panou gestionare conturi tehnicieni (creare cu număr tel) | Frontend | 1 |
| S2-8 | Mobile: Ecran „Agenda Zilei" cu lista programărilor (UI ultra-simplu) | Mobile | 2 |
| S2-9 | Mobile: Ecran detaliu programare + checklist interactiv | Mobile | 2 |
| S2-10 | Sync offline: outbox pattern pentru appointments + checklist | Mobile | 1 |

**Obiectiv Sprint 2:** Manager poate programa task-uri drag & drop. Tehnicianul vede agenda și completează checklist-uri.

---

### Sprint 3 — Operațiuni de Teren (Săpt. 5–6)

| # | Task | Responsabil | Zile Est. |
|---|------|-------------|-----------|
| S3-1 | Model `reports` + `media` (BD) | Backend | 1 |
| S3-2 | Endpoint presigned URL S3 pentru upload poze | Backend | 1 |
| S3-3 | Endpoint înregistrare metadata media post-upload | Backend | 1 |
| S3-4 | Generator PDF Proces-Verbal async (WeasyPrint + Celery) | Backend | 3 |
| S3-5 | Endpoint semnătură digitală (base64 PNG → S3) + finalizare raport | Backend | 2 |
| S3-6 | Mobile: Modul foto (Înainte/După) cu GPS tagging + compresie client | Mobile | 3 |
| S3-7 | Mobile: Upload queue background TUS (retry + exponential backoff) | Mobile | 2 |
| S3-8 | Mobile: Signature Pad + preview Proces Verbal | Mobile | 2 |
| S3-9 | Mobile: Sync engine complet (pull delta + push outbox) | Mobile | 1 |

**Obiectiv Sprint 3:** Tehnicianul poate face poze, semna procesul verbal și genera PDF offline-tolerant.

---

### Sprint 4 — Polish, Monitoring & Lansare (Săpt. 7–8)

| # | Task | Responsabil | Zile Est. |
|---|------|-------------|-----------|
| S4-1 | Web Manager: Dashboard monitoring real-time (status task-uri, hartă) | Frontend | 3 |
| S4-2 | Push notificări (Firebase FCM) pentru reatribuire task-uri | Mobile + Backend | 2 |
| S4-3 | Testing: unit tests backend (pytest, >80% coverage critical paths) | Backend | 2 |
| S4-4 | Testing: integration tests mobile (widget tests Drift + BLoC) | Mobile | 2 |
| S4-5 | CI/CD complet: GitHub Actions → Docker → ECS/Fargate | DevOps | 2 |
| S4-6 | Security audit: rate limiting OTP (anti-brute-force), input validation, CORS | Full-stack | 1 |
| S4-7 | UAT cu utilizatori reali (2 tehnicieni + CEO + developer) | PM | 2 |
| S4-8 | Bug fixes post-UAT + documentație API (Swagger auto) | Full-stack | 2 |

**Obiectiv Sprint 4:** Sistem stabil, testat, deployed în producție. Go-live MVP.

---

## 2. SCHEMA BAZEI DE DATE

### Diagrama Relațională (simplificată)

```
users ──< appointments >── locations ──< clients
              │
    ┌─────────┼──────────┐
    │         │          │
checklist_items  reports  media
```

### Tabele Principale

#### `users`

Tabelul suportă toate cele 3 roluri. Tehnicianul nu are email/parolă — se autentifică doar prin număr de telefon + OTP.

```sql
CREATE TABLE users (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    -- Auth câmpuri (null pentru tehnicieni)
    email         VARCHAR(255) UNIQUE,       -- doar super_admin & manager
    password_hash VARCHAR(255),              -- doar super_admin & manager
    -- Câmpuri comune
    full_name     VARCHAR(255) NOT NULL,
    phone         VARCHAR(20) UNIQUE NOT NULL, -- OBLIGATORIU pentru toți (OTP pe telefon)
    role          VARCHAR(20) NOT NULL CHECK (role IN ('super_admin', 'manager', 'technician')),
    is_active     BOOLEAN DEFAULT TRUE,
    -- Audit
    created_by    UUID REFERENCES users(id), -- cine a creat contul
    created_at    TIMESTAMPTZ DEFAULT NOW(),
    updated_at    TIMESTAMPTZ DEFAULT NOW(),
    deleted_at    TIMESTAMPTZ               -- Soft delete

    -- Constraint: super_admin & manager TREBUIE să aibă email+parolă
    CONSTRAINT email_required_for_web_roles CHECK (
        role = 'technician' OR (email IS NOT NULL AND password_hash IS NOT NULL)
    )
);

-- Index pentru lookup rapid la OTP verify
CREATE INDEX idx_users_phone ON users(phone) WHERE deleted_at IS NULL;
CREATE INDEX idx_users_role ON users(role) WHERE deleted_at IS NULL;
```

#### `otp_codes`

Stocate și în Redis (TTL 5 min), dar tabelul oferă audit trail.

```sql
CREATE TABLE otp_codes (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id     UUID NOT NULL REFERENCES users(id),
    code        VARCHAR(6) NOT NULL,         -- 4-6 cifre
    expires_at  TIMESTAMPTZ NOT NULL,
    used_at     TIMESTAMPTZ,                 -- null = neutilizat
    attempts    INTEGER DEFAULT 0,           -- max 3 încercări
    ip_address  VARCHAR(45),                 -- pentru audit
    created_at  TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_otp_user_active ON otp_codes(user_id, expires_at) WHERE used_at IS NULL;
```

#### `clients`
```sql
CREATE TABLE clients (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    tax_id          VARCHAR(50),              -- CUI/CIF
    billing_address TEXT,
    contact_person  VARCHAR(255),
    phone           VARCHAR(20),
    email           VARCHAR(255),
    notes           TEXT,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW(),
    deleted_at      TIMESTAMPTZ
);
```

#### `locations`
```sql
CREATE TABLE locations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    client_id       UUID NOT NULL REFERENCES clients(id),
    name            VARCHAR(255) NOT NULL,    -- ex: "Sediu Central", "Depozit Nord"
    address         TEXT NOT NULL,
    latitude        DECIMAL(10, 8),
    longitude       DECIMAL(11, 8),
    floor_plan_url  VARCHAR(500),             -- S3 URL plan etaj
    access_notes    TEXT,                     -- instrucțiuni acces
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW(),
    deleted_at      TIMESTAMPTZ
);
```

#### `checklist_templates`
```sql
CREATE TABLE checklist_templates (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name         VARCHAR(255) NOT NULL,
    service_type VARCHAR(50) NOT NULL CHECK (
        service_type IN ('curatenie', 'dezinsectie', 'deratizare', 'dezinfectie')
    ),
    items        JSONB NOT NULL,  -- [{key, label, required, order}]
    is_active    BOOLEAN DEFAULT TRUE,
    created_by   UUID REFERENCES users(id),
    created_at   TIMESTAMPTZ DEFAULT NOW()
);
-- Exemplu items JSONB:
-- [{"key": "chem_applied", "label": "Substanță aplicată", "required": true, "order": 1},
--  {"key": "areas_covered", "label": "Zone acoperite", "required": true, "order": 2}]
```

#### `appointments`
```sql
CREATE TABLE appointments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    location_id     UUID NOT NULL REFERENCES locations(id),
    assigned_to     UUID NOT NULL REFERENCES users(id), -- TREBUIE să fie technician
    template_id     UUID REFERENCES checklist_templates(id),
    scheduled_at    TIMESTAMPTZ NOT NULL,
    duration_min    INTEGER DEFAULT 60,
    service_type    VARCHAR(50) NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'scheduled'
                    CHECK (status IN ('scheduled','in_progress','completed','cancelled')),
    priority        VARCHAR(10) DEFAULT 'normal' CHECK (priority IN ('low','normal','urgent')),
    notes           TEXT,
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    created_by      UUID REFERENCES users(id), -- manager sau super_admin
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW(),
    deleted_at      TIMESTAMPTZ
);
CREATE INDEX idx_appointments_assigned_date ON appointments(assigned_to, scheduled_at);
CREATE INDEX idx_appointments_status ON appointments(status) WHERE deleted_at IS NULL;
```

#### `checklist_items`
```sql
CREATE TABLE checklist_items (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    appointment_id  UUID NOT NULL REFERENCES appointments(id) ON DELETE CASCADE,
    item_key        VARCHAR(100) NOT NULL,
    label           VARCHAR(500) NOT NULL,
    is_completed    BOOLEAN DEFAULT FALSE,
    completed_at    TIMESTAMPTZ,
    value           TEXT,        -- răspuns liber dacă e necesar
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);
```

#### `reports`
```sql
CREATE TABLE reports (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    appointment_id      UUID UNIQUE NOT NULL REFERENCES appointments(id),
    technician_id       UUID NOT NULL REFERENCES users(id),
    observations        TEXT,
    products_used       JSONB,   -- [{name, quantity, unit}]
    client_name_signed  VARCHAR(255),
    signature_url       VARCHAR(500),   -- S3 URL imagine semnătură
    pdf_url             VARCHAR(500),   -- S3 URL PDF generat
    status              VARCHAR(20) DEFAULT 'draft'
                        CHECK (status IN ('draft','signed','finalized')),
    created_at          TIMESTAMPTZ DEFAULT NOW(),
    updated_at          TIMESTAMPTZ DEFAULT NOW()
);
```

#### `media`
```sql
CREATE TABLE media (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    appointment_id  UUID NOT NULL REFERENCES appointments(id),
    report_id       UUID REFERENCES reports(id),
    type            VARCHAR(20) NOT NULL CHECK (type IN ('before','after','other')),
    s3_key          VARCHAR(500) NOT NULL,
    filename        VARCHAR(255),
    file_size_bytes INTEGER,
    mime_type       VARCHAR(100),
    latitude        DECIMAL(10, 8),
    longitude       DECIMAL(11, 8),
    captured_at     TIMESTAMPTZ,
    uploaded_at     TIMESTAMPTZ DEFAULT NOW(),
    sync_status     VARCHAR(20) DEFAULT 'uploaded'
                    CHECK (sync_status IN ('pending','uploading','uploaded','failed'))
);
CREATE INDEX idx_media_appointment ON media(appointment_id);
```

---

## 3. API ENDPOINTS — FastAPI

### Convenții
- Base path: `/api/v1/`
- Auth: `Authorization: Bearer <JWT>` pe toate rutele (exceptând `/auth/*`)
- Erori standard: `{"detail": "mesaj", "code": "ERR_CODE"}`
- Paginare: `?page=1&size=20` (default size: 20)
- Roluri în tabel: **SA** = super_admin · **M** = manager · **T** = technician

### 3.1 Auth — Două fluxuri paralele

#### Flux Web (super_admin & manager) — Email + Parolă
| Method | Endpoint | Body | Răspuns | Rol |
|--------|----------|------|---------|-----|
| `POST` | `/auth/login` | `{email, password}` | `{access_token, refresh_token, user}` | Public |
| `POST` | `/auth/refresh` | `{refresh_token}` | `{access_token}` | Public |
| `POST` | `/auth/logout` | — | `204` | SA · M |

#### Flux Mobile (technician) — Număr Telefon + OTP SMS
```
POST /auth/otp/request
Body:    { "phone": "0744123456" }
Acțiuni: 1. Verifică că numărul există în DB cu role='technician'
          2. Generează cod 4 cifre
          3. Stochează în Redis cu TTL 300s (cheie: otp:{phone})
          4. Trimite SMS via SMS.ro (provider RO, ~0.04€/SMS)
Response: { "message": "Cod trimis", "expires_in": 300 }
Erori:    429 dacă > 3 request-uri/15min de pe același IP (rate limit)

POST /auth/otp/verify
Body:    { "phone": "0744123456", "code": "4829" }
Acțiuni: 1. Verifică codul din Redis (max 3 încercări, apoi invalidează)
          2. Marchează OTP ca folosit
          3. Returnează JWT identic cu fluxul email
Response: { "access_token": "...", "refresh_token": "...", "user": {...} }
Erori:    401 cod incorect / 410 cod expirat / 429 prea multe încercări
```

> **De ce SMS.ro în loc de Twilio?** Număr local românesc (0800/07xx), prețuri de ~10× mai mici pentru România, latență mai mică, suport în română.

### 3.2 Users

| Method | Endpoint | Notă | Rol |
|--------|----------|------|-----|
| `GET` | `/users` | Listă + filtre `?role=technician` | SA · M |
| `POST` | `/users` | Creare cont — tehnicianul se creează cu `phone` only | SA |
| `GET` | `/users/{id}` | Detalii | SA · M · Own |
| `PATCH` | `/users/{id}` | Update parțial (manager nu poate schimba rolul) | SA · Own |
| `DELETE` | `/users/{id}` | Soft delete | SA |

### 3.3 Clients & Locations

| Method | Endpoint | Notă | Rol |
|--------|----------|------|-----|
| `GET` | `/clients` | Cu `?search=` | SA · M |
| `POST` | `/clients` | — | SA · M |
| `GET` | `/clients/{id}` | Include locations | SA · M |
| `PATCH` | `/clients/{id}` | — | SA · M |
| `DELETE` | `/clients/{id}` | Soft delete | SA |
| `GET` | `/clients/{id}/locations` | — | SA · M |
| `POST` | `/clients/{id}/locations` | — | SA · M |
| `PATCH` | `/locations/{id}` | — | SA · M |

### 3.4 Appointments

| Method | Endpoint | Notă | Rol |
|--------|----------|------|-----|
| `GET` | `/appointments` | Filtre: `?date=&technician_id=&status=` | SA · M |
| `POST` | `/appointments` | Creare + instanțiere checklist din template | SA · M |
| `GET` | `/appointments/today` | Agenda zilei tehnicianului curent | T |
| `GET` | `/appointments/{id}` | Include checklist + media | SA · M · T(own) |
| `PATCH` | `/appointments/{id}` | Update general (reatribuire, reprogramare) | SA · M |
| `POST` | `/appointments/{id}/start` | status → in_progress, setează started_at | T |
| `POST` | `/appointments/{id}/complete` | status → completed, validare checklist complet | T |
| `POST` | `/appointments/{id}/cancel` | Cu motiv anulare | SA · M |

### 3.5 Checklists

| Method | Endpoint | Notă | Rol |
|--------|----------|------|-----|
| `GET` | `/appointments/{id}/checklist` | Toate itemele + status | T · SA · M |
| `PATCH` | `/checklist-items/{id}` | `{is_completed, value}` | T |
| `GET` | `/checklist-templates` | Listă template-uri active | SA · M |
| `POST` | `/checklist-templates` | Creare template | SA |
| `PATCH` | `/checklist-templates/{id}` | Update template | SA |

### 3.6 Reports & Semnături

| Method | Endpoint | Notă | Rol |
|--------|----------|------|-----|
| `POST` | `/appointments/{id}/reports` | Creare draft raport | T |
| `GET` | `/reports/{id}` | Include media + semnătură | SA · M · T(own) |
| `PATCH` | `/reports/{id}` | Update observații, produse folosite | T |
| `POST` | `/reports/{id}/sign` | Body: `{signature_b64, client_name}` → salvează în S3 | T |
| `POST` | `/reports/{id}/finalize` | Declanșează generare PDF async (Celery) | T |
| `GET` | `/reports/{id}/pdf` | Redirect la S3 presigned URL pentru PDF | SA · M · T(own) |
| `GET` | `/reports` | Listă rapoarte cu filtre `?date=&technician_id=` | SA · M |

### 3.7 Media

```
# Flux upload în 2 pași — fișierele nu trec niciodată prin backend

# Pasul 1: Obține URL presemnat
POST /media/presigned-url
Body:     { "appointment_id": "uuid", "type": "before", "filename": "img.jpg", "mime_type": "image/jpeg" }
Response: { "upload_url": "https://s3.amazonaws.com/...", "media_id": "uuid", "s3_key": "media/2024/uuid.jpg" }

# Pasul 2: PUT direct din app mobile → S3 (fără backend, fără bandwidth cost)

# Pasul 3: Confirmare după upload reușit
POST /media/{id}/confirm
Body:     { "latitude": 44.43, "longitude": 26.10, "captured_at": "2024-01-15T10:30:00Z", "file_size_bytes": 420000 }
Response: { "id": "uuid", "sync_status": "uploaded" }
```

| Method | Endpoint | Notă | Rol |
|--------|----------|------|-----|
| `POST` | `/media/presigned-url` | Generează URL S3 temporar (TTL 15min) | T |
| `POST` | `/media/{id}/confirm` | Confirmă upload + metadata GPS | T |
| `GET` | `/appointments/{id}/media` | Listă poze cu presigned GET URLs (TTL 1h) | SA · M · T(own) |
| `DELETE` | `/media/{id}` | Marchează ca șters (S3 key păstrat 30 zile) | SA · T(own) |

### 3.8 Sync Offline

```python
# Push — batch de schimbări acumulate offline
POST /sync/push
Body: {
  "device_id": "uuid",
  "changes": [
    {
      "entity": "checklist_items",
      "id": "uuid",
      "operation": "update",
      "data": {"is_completed": true, "value": "Tratat cu Perme-ultra 5%"},
      "client_timestamp": "2024-01-15T09:00:00Z"
    },
    {
      "entity": "appointments",
      "id": "uuid",
      "operation": "update",
      "data": {"status": "in_progress"},
      "client_timestamp": "2024-01-15T09:01:00Z"
    }
  ]
}
Response: {
  "processed": 2,
  "conflicts": [],   # entități modificate pe server între timp
  "errors": []
}

# Pull — delta de la ultimul sync
GET /sync/pull?since=2024-01-15T08:00:00Z&entity_types=appointments,checklist_items
Response: {
  "changes": [...],
  "server_timestamp": "2024-01-15T10:00:00Z"
}
```

---

## 4. STRATEGIA MOBILE — OFFLINE FIRST

### Arhitectura Flutter

```
┌─────────────────────────────────────────────────┐
│                  Flutter App                     │
│  ┌────────────┐  ┌──────────┐  ┌─────────────┐  │
│  │   UI Layer │  │   BLoC   │  │  Repository │  │
│  │  (Widgets) │◄─│  Events  │◄─│   Layer     │  │
│  └────────────┘  │  States  │  └──────┬──────┘  │
│                  └──────────┘         │          │
│                              ┌────────▼────────┐ │
│                              │   Drift (SQLite)│ │
│                              │  Local Database │ │
│                              └────────┬────────┘ │
│                                       │          │
│                         ┌─────────────▼────────┐ │
│                         │    Sync Manager      │ │
│                         │ (Outbox + Retry Queue)│ │
│                         └─────────────┬────────┘ │
└───────────────────────────────────────┼──────────┘
                                        │ HTTP (când online)
                                   ┌────▼─────┐
                                   │ FastAPI  │
                                   │ Backend  │
                                   └──────────┘
```

### 4.1 Fluxul de Login OTP pe Mobile

```dart
// auth_bloc.dart
class AuthBloc extends Bloc<AuthEvent, AuthState> {
  
  // Pasul 1: Tehnician introduce numărul
  on<RequestOtpEvent>((event, emit) async {
    emit(AuthLoading());
    try {
      await authRepository.requestOtp(phone: event.phone);
      emit(OtpSentState(phone: event.phone));
    } on RateLimitException {
      emit(AuthError('Prea multe încercări. Încearcă în 15 minute.'));
    }
  });

  // Pasul 2: Tehnician introduce codul din SMS
  on<VerifyOtpEvent>((event, emit) async {
    emit(AuthLoading());
    try {
      final tokens = await authRepository.verifyOtp(
        phone: event.phone, 
        code: event.code,
      );
      // Salvează securizat (Keychain iOS / Keystore Android)
      await secureStorage.write(key: 'access_token', value: tokens.accessToken);
      await secureStorage.write(key: 'refresh_token', value: tokens.refreshToken);
      emit(AuthenticatedState(user: tokens.user));
    } on InvalidOtpException {
      emit(AuthError('Cod incorect. Mai ai ${event.attemptsLeft} încercări.'));
    } on ExpiredOtpException {
      emit(AuthError('Codul a expirat. Solicită unul nou.'));
    }
  });
}
```

**UX pentru tehnician (ecranul de login):**
```
┌─────────────────────────┐
│   🔧 DDD Field App      │
│                         │
│  Număr de telefon:      │
│  ┌───────────────────┐  │
│  │  07__ ___ ___     │  │
│  └───────────────────┘  │
│                         │
│  [  Trimite cod SMS  ]  │
│                         │
│  ─── sau ───            │
│  Cod primit:            │
│  ┌──┐ ┌──┐ ┌──┐ ┌──┐  │
│  │  │ │  │ │  │ │  │   │  ← 4 cifre mari, ușor de tastat
│  └──┘ └──┘ └──┘ └──┘  │
└─────────────────────────┘
```

### 4.2 Gestionarea Stării Offline — Outbox Pattern

```dart
// drift/tables.dart — Tabel local pentru outbox
class OutboxEvents extends Table {
  UuidColumn get id => customType(DriftAnyColumnType('uuid'))();
  TextColumn get entity => text()(); // 'appointments', 'checklist_items'
  TextColumn get entityId => text()();
  TextColumn get operation => text()(); // 'create', 'update', 'delete'
  TextColumn get payload => text()(); // JSON encoded
  IntColumn get retryCount => integer().withDefault(const Constant(0))();
  TextColumn get status => text().withDefault(const Constant('pending'))();
  // 'pending' | 'processing' | 'failed'
  DateTimeColumn get createdAt => dateTime()();
}

// sync_manager.dart
class SyncManager {
  final AppDatabase _db;
  final ApiClient _api;
  Timer? _syncTimer;

  void startPeriodicSync() {
    _syncTimer = Timer.periodic(
      const Duration(seconds: 30),
      (_) => _flushOutbox(),
    );
    // Sincronizare imediată la revenirea conectivității
    Connectivity().onConnectivityChanged.listen((status) {
      if (status != ConnectivityResult.none) _flushOutbox();
    });
  }

  Future<void> _flushOutbox() async {
    final pendingEvents = await _db.getPendingOutboxEvents();
    if (pendingEvents.isEmpty) return;
    
    try {
      final response = await _api.syncPush(pendingEvents);
      await _db.markEventsProcessed(response.processedIds);
    } catch (e) {
      await _db.incrementRetryCount(pendingEvents.map((e) => e.id).toList());
    }
  }
}
```

### 4.3 Regulile de Conflict Resolution

| Scenariul | Strategie |
|-----------|-----------|
| Tehnician completează checklist offline, manager anulează programarea | Server câștigă: status `cancelled` se aplică, checklist items ignorat |
| Doi tehnicieni editează același raport | Nu se permite — ownership exclusiv (un tehnician per programare) |
| Timestamp client incorect (ceas greșit) | Server normalizează la `server_received_at` |
| Entitate ștearsă pe server, update offline | Server returnează `404` în conflicts, clientul șterge local |

### 4.4 Fluxul Upload Poze — Fără Blocarea UI

```
[Tehnician face poza]
        │
        ▼
[Compresie client-side → max 1MB, JPEG 85%, max 1920px]
        │
        ▼
[Salvează local: /app_documents/pending_uploads/uuid.jpg]
[Scrie în BD locală: media{sync_status: 'pending'}]
        │
        ▼ ← UI confirmă imediat! Poza vizibilă din local
        │
[Background Upload Worker — WorkManager/BGTaskScheduler]
        │
        ├─► POST /media/presigned-url → upload_url S3
        │
        ├─► PUT imagine direct pe S3 (TUS resumable)
        │
        ├─► POST /media/{id}/confirm → metadata GPS
        │
        └─► Actualizează local: sync_status='uploaded'
            Șterge fișier temporar local
```

### 4.5 Delta Sync la Pornire App

```dart
Future<void> onAppResume() async {
  final lastSync = await prefs.getString('last_sync_timestamp');
  
  // 1. Flush outbox (schimbări locale acumulate)
  await syncManager.flushOutbox();
  
  // 2. Pull delta de la server
  final delta = await api.syncPull(since: lastSync);
  
  // 3. Aplică în BD locală
  await db.applyDelta(delta.changes);
  
  // 4. Actualizează timestamp pentru următorul sync
  await prefs.setString('last_sync_timestamp', delta.serverTimestamp);
}
```

---

## 5. RISCURI TEHNICE MAJORE

### Risc 1 — Conflicte la Sincronizare Offline (Probabilitate: MEDIE | Impact: MARE)

**Scenariul:** Tehnicianul lucrează 4 ore fără semnal, acumulează 50+ events în outbox. Când sincronizează, unele entități au fost modificate pe server de manager.

**Mitigări:**
1. **Ownership strict** — fiecare programare are un singur tehnician atribuit. Nu există editare concurentă legitimă.
2. **Conflict detection** — `/sync/push` compară `client_timestamp` cu `updated_at` din server. Dacă server > client timestamp → returnează conflict cu datele curente.
3. **UI de reconciliere** — app-ul afișează: „Programarea X a fost modificată. Dorești să reiei?"
4. **Tranziții unidirecționale** — `scheduled→in_progress→completed` — elimină ambiguitatea de stare.

---

### Risc 2 — Generare PDF Blochează Workeri API (Probabilitate: MARE | Impact: MEDIU)

**Scenariul:** 20 tehnicieni finalizează simultan. WeasyPrint durează 3–5s/PDF, blochează toți workerii Gunicorn.

```python
# Soluție: Task async Celery + Redis
@router.post("/reports/{report_id}/finalize")
async def finalize_report(report_id: UUID, db: Session = Depends(get_db)):
    report = get_report_or_404(db, report_id)
    report.status = "processing"
    db.commit()
    
    generate_pdf_task.delay(str(report_id))  # Răspuns imediat 202
    return {"status": "processing", "message": "PDF se generează. Disponibil în ~30s."}

@celery_app.task(bind=True, max_retries=3)
def generate_pdf_task(self, report_id: str):
    # 1. Generează PDF din template HTML (WeasyPrint)
    # 2. Upload pe S3
    # 3. Actualizează report.pdf_url + status='finalized'
    # 4. Trimite push notification FCM tehnicianului
```

**Beneficiu:** API răspunde în <100ms. Celery workers scalabili orizontal independent de API.

---

### Risc 3 — Upload Poze Eșuează pe Conectivitate Slabă (Probabilitate: MARE | Impact: MARE)

**Scenariul:** Tehnicianul face 15 poze în subsol fără semnal. La ieșire, conexiunea e 2G instabilă.

| Măsură | Detalii |
|--------|---------|
| **Compresie agresivă** | JPEG 85%, max 1920px → ~400KB/poză vs 4MB original |
| **Upload rezumabil TUS** | Reia de la byte-ul unde s-a oprit, nu de la zero |
| **Exponential backoff** | Retry la 5s → 15s → 45s → 2min → 5min |
| **Raport fără upload complet** | PDF draft se generează cu pozele disponibile; restul se adaugă async |
| **UI transparent** | ✓ uploaded · ↑ uploading · ⏳ pending · ⚠ failed per poză |

```dart
class ResumableUploader {
  Future<void> upload(File file, String mediaId) async {
    final client = TusClient(
      Uri.parse('$apiBase/tus/upload'),
      file,
      store: TusFileStore(),  // persistă offset local între sesiuni
      headers: {'Authorization': 'Bearer $token'},
      metadata: {'media_id': mediaId},
    );
    
    await client.upload(
      onProgress: (count, total) => _updateProgress(mediaId, count / total),
      onComplete: () => _confirmUpload(mediaId),
    );
  }
}
```

---

## 6. SUMAR ARHITECTURAL

```
┌──────────────────────────────────────────────────────────────────┐
│                        INFRASTRUCTURE                             │
│  AWS ECS (FastAPI + Celery)  ·  RDS PostgreSQL  ·  S3  ·  Redis  │
│  CloudFront (CDN)  ·  ECR (Docker)  ·  FCM (Push)  ·  SMS.ro    │
└───────────────────────────────────────────────────────────────────┘
          │                              │
┌─────────▼──────────────┐   ┌──────────▼──────────────────────────┐
│     Web App            │   │        Flutter Mobile App            │
│  React/Vue.js          │   │  iOS + Android                       │
│                        │   │  Offline-First (Drift/SQLite)        │
│  super_admin:          │   │  BLoC Architecture                   │
│  • Toate setările      │   │  Background Sync + TUS Upload        │
│  • Gestionare conturi  │   │                                      │
│                        │   │  Login: Telefon → OTP SMS → JWT      │
│  manager (CEO):        │   │  (fără parolă, fără email)           │
│  • Calendar D&D        │   │                                      │
│  • Dashboard hartă     │   │  Max 5 ecrane:                       │
│  • Rapoarte            │   │  Agenda → Detaliu → Checklist        │
└────────────────────────┘   │  → Foto → Semnătură                 │
                             └──────────────────────────────────────┘
```

**Principii de design:**
1. **Mobile-first data flow** — tehnicianul nu poate fi blocat de server niciodată
2. **Server is truth, offline is local** — server-ul e sursa de adevăr, clientul sincronizează
3. **Async everything heavy** — PDF, notificări, email → Celery queue
4. **Zero hardcoded secrets** — AWS Secrets Manager / environment variables
5. **UUID everywhere** — elimină conflicte de ID la merge offline
6. **Friction-free pentru teren** — tehnician: 0 parole, 0 email-uri, 1 număr de telefon
