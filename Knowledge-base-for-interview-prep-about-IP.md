# Investigator Portal — Solution Architecture & Deep-Dive

> **Audience:** Senior Developers / Architects
> **Scope:** End-to-end internal architecture of the **`Investigate.InvestigatorPortal`** solution — its projects, request pipeline, layering, front-end, configuration, security, and testing.
 **Repo:** `NICEPSRND/Investigate/Investigate.InvestigatorPortal` · **Runtime:** .NET 10 · **UI:** ASP.NET Core Razor Pages/MVC + Vue 3 SPA

---

## 0. Explain It Simply (The 30-Second Version)

> **"The Investigator Portal is the front door of NICE Investigate. Detectives log in here to work their cases — view evidence, watch and redact media, upload files, search, and share. But the portal doesn't own the data itself; it's a smart receptionist that greets the user, checks their badge, and fetches whatever they need from the specialist services in the back office."**

**The one-line mental model:**
> 🏢 **Portal = a hotel concierge (BFF).** The guest (browser) never walks into the kitchen or the vault — they ask the concierge, who has the master keys (bearer tokens), knows every department, and brings back exactly what's needed.

**Remember it with 4 words — "Greet, Guard, Gather, Glow":**

| Word | Meaning | In the code |
|------|---------|-------------|
| **Greet** | Log the user in & render the page shell | OIDC + cookie auth, Razor views host the Vue app |
| **Guard** | Check who's allowed to do what | Secure-by-default `AuthorizeFilter` + `[AuthorizePrivilegeAccess]` |
| **Gather** | Call the back-office services & combine results | Typed clients + `BearerTokenDelegatingHandler` → CaseAndEvidence, Media, User, etc. |
| **Glow** | Push live updates back to the screen | SignalR hub + Service Bus events |

**Analogy for the two halves:**
- 🧑‍🍳 **Server (.NET)** = the *kitchen* — does the real work, holds the keys, talks to suppliers.
- 🍽️ **Client (Vue SPA)** = the *dining room* — pretty, interactive, but only ever *asks* the kitchen; never cooks or holds keys itself.

**Why this design (the "so what"):**
- The browser stays dumb & safe → no secrets leak to the client.
- One place to enforce security, tenancy, and toggles → consistent & auditable.
- Swap or scale any back-office service → the portal barely notices.

> 💡 **If you remember nothing else:** *"Thin browser, smart portal, specialist services behind it."*

---

## 1. What This Solution Is

The Investigator Portal is the **investigator-facing web application** of the NICE Investigate platform. It is a hybrid app:

- **Server:** ASP.NET Core (.NET 10) — MVC/Razor views for page shells + a large **Web API surface** (`/Api/*Controller`) that the browser calls via AJAX. Acts as a **Backend-for-Frontend (BFF)** that orchestrates downstream platform microservices.
- **Client:** A **Vue 3 + TypeScript** single-page-style front end bundled with **Webpack/Babel**, served from `wwwroot/dist`.

It handles case & evidence management, media viewing/redaction, uploads, search, requests/appeals, sharing, notifications, reporting, and an AI assistant.

---

## 2. Solution Layout

```
InvestigatorPortal.sln
├── src/
│   ├── InvestigatorPortal/                      # Main web app (Razor + Web API + Vue SPA)
│   └── InvestigatorPortal.DefaultConfigImport.CLI/  # Config/toggle import tool (deploy-time)
├── test/
│   ├── InvestigatorPortal.Api.Tests/            # NUnit + NSubstitute unit tests
│   └── InvestigatorPortal.AiAgentProxy.PerformanceTests/  # Load/perf tests
├── l3tests/
│   ├── InvestigatorPortal.L3.IsolatedTests/     # In-process integration (Reqnroll/SpecFlow)
│   ├── InvestigatorPortal.L3.PrivilegeTests/    # Privilege/authorization L3 tests
│   └── InvestigatorPortal.L3.Utilities/         # Shared L3 harness, mocks, seed data
├── Directory.Build.props / Directory.Packages.props   # Central build + package versions
├── docker-compose*.yml / Dockerfile             # Containerized run
└── build.ps1 / .nuke / manifest.json            # NUKE build + deployment manifest
```

### 2.1 Main Project Folder Map (`src/InvestigatorPortal`)

| Folder | Responsibility |
|--------|----------------|
| `Api/` | Web API controllers (the AJAX surface) + `Helpers/` (business orchestration), `Responses/`, `Extensions/` |
| `Controllers/` | MVC page controllers (`Home`, `Root`, `PasswordReset`, `Settings`, `Templates`, `Uploading`, `Branding`) that render Razor view shells |
| `Views/` | Razor views + HTML template partials (page shells hydrated by Vue) |
| `Scripts/` | Vue 3 components, TypeScript services (`services/*.ts`), front-end build config |
| `App_Start/` | DI composition root — `AddServices`, infrastructure extensions (AI Agent, UserService) |
| `Authentication/` | OIDC + cookie auth config (`AuthenticationConfig`) |
| `Authorization*/` | Privilege authorization + failure handlers |
| `Middlewares/` | Cross-cutting request middleware (caching, logging, localization) |
| `CustomFilters/` | MVC action filters (tenant, locale, branding, product version, help links) |
| `Hubs/` | SignalR `UserNotificationHub` + proxy/watcher |
| `Extensions/` | Service registration extensions (SignalR, etc.) |
| `Helpers/`, `Mappers/`, `Models/`, `DataProviders/`, `DataValidators/` | Domain glue, DTO mapping, view models |
| `Constants/`, `Enums/`, `Resources/` | Config keys, service keys, localized resources |
| `Utility/` | Config binding, communication utilities |
| `appsettings*.json` | Layered system/tenant config + feature/release toggles |

---

## 3. Runtime Composition (`Program.cs`)

The startup sequence establishes the whole application spine:

1. **Startup logger** (Serilog) before config loads.
2. **Configuration layering:** `appsettings.json` → environment overrides → user secrets (dev) → **Azure App Configuration** (system + tenant scoped) via `Stratus.Configuration`.
3. **Crypto registration** (SHA256/512 providers).
4. **Serilog runtime** logging + **Application Insights** telemetry.
5. **`TokenCredential`** singleton (`TokenManager.Azure`) — the basis for all service-to-service auth.
6. **Feature management** (`AddFeatureManagement`) + Azure App Configuration refresh.
7. **Stratus system & tenant configuration** (`ConfigureStratusSystemConfiguration`, `AddStratusTenantConfiguration`) using the `InvestigatorPortal` AAC prefix; tenant AAC endpoint resolved via `ITenantService`.
8. **Linked System Service** — multi-storage (Azure Storage + ConfigurationService) resolution.
9. **`AddServices`** — the DI composition root wiring typed service clients, helpers, providers.
10. **MVC + Razor Pages** with global filters (`UserTenantFilter`, `ProductVersionFilter`, `UserLocaleFilter`, `HeaderBrandingFilter`, `AuthSettingsFilter`, `HelpLinkFilter`) + `AuthorizeFilter` (secure-by-default) + Newtonsoft JSON (camelCase, string enums).
11. **SignalR** (`AddSignalRService`) backed by Azure SignalR.
12. **Auth** (`AuthenticationConfig.AddAuthentication`) — OIDC + cookie.
13. **Health endpoints**, **Swagger** (toggleable), **localization**.

### 3.1 Middleware Pipeline (order matters)

```
Exception handler → HSTS/AppConfig (prod) → Client certs → Custom error pages
→ HTTPS redirect → Output cache → CORS → Static files (dist, webviewer br/gzip)
→ Routing → IdP hint override (/support/login) → Authentication → Service endpoint
→ Authorization → MapControllers (Web API) → Health endpoints
→ PreventBrowserApiCache → LoggerExtensions → Localization middleware
→ Route config → MapHub<UserNotificationHub>("/signalr") → UserNotificationWatcher.Initialize
```

---

## 4. Logical Layering

```mermaid
flowchart TB
    subgraph Client["Browser — Vue 3 + TypeScript"]
        V[Vue Components]
        TS[services/*.ts AJAX + SignalR client]
    end

    subgraph Server["InvestigatorPortal (.NET 10)"]
        MVC[MVC Page Controllers → Razor Views]
        API[Web API Controllers /Api/*]
        FILT[Global Filters + Middleware]
        HELP[Helpers / Providers / Mappers]
        HUB[SignalR UserNotificationHub]
        CLIENTS[Typed Service Clients + BearerTokenDelegatingHandler]
    end

    subgraph Platform["Downstream Platform Services"]
        DS[(CaseAndEvidence · UserService · RequestService · Media · Token · FileUpload · ReportGenerator · Notifications · ConfigurationService · AI Agent · ...)]
    end

    V --> TS
    TS -->|HTTPS AJAX| API
    TS <-->|WebSocket| HUB
    MVC --> V
    API --> FILT --> HELP --> CLIENTS --> DS
    HUB --> CLIENTS
```

**Layer responsibilities**

| Layer | Contents | Notes |
|-------|----------|-------|
| Presentation (server) | `Controllers/` (page shells), `Views/` | Thin — mostly renders the SPA host + branding/localization |
| API (BFF) | `Api/*Controller.cs` | Secure-by-default; validates, authorizes by privilege, orchestrates |
| Orchestration/Domain glue | `Api/Helpers/`, `Helpers/`, `Mappers/`, `DataProviders/` | Aggregates multiple downstream calls into one view model |
| Integration | Typed clients + `BearerTokenDelegatingHandler` | One `HttpClient` per service, bearer-scoped to its App URI |
| Real-time | `Hubs/` + `UserNotificationWatcher` | Fans Service Bus events out to browsers |
| Client | `Scripts/` Vue + TS services | Consumes API + SignalR, renders UI |

---

## 5. Web API Surface (Feature Map)

The `/Api` controllers define the portal's capabilities. Grouped by domain:

| Domain | Controllers |
|--------|-------------|
| **Case & Evidence** | `CaseController`, `EvidenceController`, `DocumentController`, `MediaController`, `TagController`, `ChecklistController`, `DiscussionController` |
| **Media processing** | `DocumentRedactionController`, `PdfRedactionController`, `DocumentSummaryController`, `TranscriptionSummaryController` |
| **Search & Filters** | `SearchController`, `FilterController`, `MapsController` |
| **Uploads** | `UploadsController`, `ExternalFileUploadController` |
| **Requests / Appeals / Sharing** | `RequestController`, `RequestFileController`, `RequestSourceController`, `ExternalRequestController`, `AppealController`, `ShareController` |
| **Reporting** | `ReportController`, `BulkOperationController` |
| **Users / Groups / Prefs** | `UserController`, `UserLookupController`, `UserSettingsController`, `PreferencesController`, `GroupController`, `PartnerController` |
| **Business/Partner data** | `BusinessController`, `ResourceDataController`, `ExternalSystemController` |
| **Notifications** | `NotificationController` + SignalR hub |
| **AI Assistant** | `AiAgentProxyController` (SSE proxy to AI Agent service) |
| **Config / Platform** | `ConfigController`, `SystemSettingsController`, `FeatureTogglesController`, `NoOpController` |

MVC page controllers: `HomeController` (CaseList/CaseDetail/EvidenceDetail), `RootController`, `PasswordResetController`, `SettingsController`, `TemplatesController`, `UploadingController`, `BrandingController`.

---

## 6. Security Model

- **User authentication:** OpenID Connect + Cookie (`AuthenticationConfig`). `/support/login` supports an IdP hint override for operations users.
- **Secure-by-default:** global `AuthorizeFilter` — every endpoint requires auth unless explicitly opted out.
- **Privilege authorization:** endpoints decorated with `[AuthorizePrivilegeAccess]`; privileges sourced from UserService, cached (`PrivilegeCacheOptions`, 60s). Failure handlers under `AuthorizationFailureHandlers/`.
- **Service-to-service auth:** `TokenCredential` + `BearerTokenDelegatingHandler` attaches `Bearer` tokens scoped to each target service's `AzureAppUri` + `/.default`.
- **Transport:** HTTPS redirect + HSTS; optional client certificates (`UseClientCertificates`).
- **Anti-abuse:** reCAPTCHA on public flows (`IsCaptchaCheckingEnabled`); single-session enforcement (`SingleSessionEnabled`).
- **Secrets:** Key Vault (`KeyVaultBaseUrl`) + Azure App Configuration; no secrets committed.

---

## 7. Configuration & Multi-Tenancy

Layered via `Stratus.Configuration`:

| File | Purpose |
|------|---------|
| `appsettings.json` | Production defaults with `<placeholder>` tokens filled at deploy time |
| `appsettings.Development.json` | Local dev overrides |
| `appsettings.Tenant[.Development].json` | Tenant-scoped settings |
| `appsettings.TenantFeatureFlags.json` | Tenant feature toggles |
| `appsettings.SystemReleaseToggles.json` | System release toggles (override via `ReleaseToggleOverride_*` env vars) |

- **System vs Tenant config** both pulled from **Azure App Configuration** with the `InvestigatorPortal` prefix; tenant endpoint resolved per-request via `ITenantService`.
- **Toggle precedence:** release toggles win over feature toggles of the same name; env-var release toggles win over file-based.
- **Feature toggles** exposed to the SPA via `FeatureTogglesController` and gate both server logic and client UI.
- **`InvestigatorPortal.DefaultConfigImport.CLI`** imports default config/toggles into AAC at deploy time (referenced in `manifest.json` `tools`).

---

## 8. Front-End Architecture

- **Vue 3 + TypeScript**, built with **Webpack + Babel** (ES2020 → ES5), chunked per page (`WebpackChunkNameProvider`); output to `wwwroot/dist`.
- Razor views render the **page shell + branding + localization + bootstrap state**; Vue hydrates and drives interactivity.
- TS **service modules** (`Scripts/services/*.ts`, e.g. `mediaService.ts`) call the Web API and manage the SignalR client connection at `/signalr`.
- **Client logging** via JSNLog forwarded to server-side Serilog (`ClientLoggingSettings`).
- **Localization:** resource-driven, `LocalizationMiddleware` + `UserLocaleFilter`; UTC in/out for all date-times.
- Rich media features: video.js redaction dialogs, image editor (WebGL), map panels (OSM/ArcGIS), PDF/WebViewer (pre-compressed br/gzip assets).

---

## 9. Real-Time Notifications

```mermaid
sequenceDiagram
    participant SB as Azure Service Bus
    participant W as UserNotificationWatcher
    participant H as UserNotificationHub
    participant B as Browser (Vue)
    SB-->>W: Domain event (upload done, workflow complete, request update)
    W->>H: Dispatch to user group
    H-->>B: Push over WebSocket (/signalr)
    B->>B: Update UI (notification menu, progress)
```

Backed by **Azure SignalR Service**; `UserNotificationWatcher.InitializeAsync()` runs at startup to subscribe and route events to user-scoped connections.

---

## 10. Build, Run & Deploy

- **Central build:** NUKE (`build.ps1`, `.nuke`), central package versions (`Directory.Packages.props`), shared MSBuild props (`Directory.Build.props`).
- **Front-end build:** `npm run dev|build|release` from `Scripts/`, or `build.ps1 -Target Npm-Build|Npm-Release`.
- **Containerized:** `Dockerfile` + `docker-compose*.yml` (local multi-service run; in Docker, tenant AAC is skipped in favour of local config).
- **NPM feed:** Azure Artifacts `@PublicSafety` scope (auth via `vsts-npm-auth`).
- **Deployment:** `manifest.json` describes service + tools versions; `Investigate.Deployment` fills `<placeholder>` config values per environment.
- **Docs site:** `mkdocs.yml` + `buildTechDocs.ps1`; component metadata in `catalog-info.yaml` (Backstage).

---

## 11. Testing Strategy

| Project | Type | Stack |
|---------|------|-------|
| `InvestigatorPortal.Api.Tests` | Unit | NUnit + NSubstitute (mirrors source layout, `ControllerContextSetup`, `TestContextGenerator`) |
| `InvestigatorPortal.L3.IsolatedTests` | In-process integration (BDD) | Reqnroll/SpecFlow + shared `L3.Utilities` harness, service mocks, seed data |
| `InvestigatorPortal.L3.PrivilegeTests` | Authorization coverage | Verifies `[AuthorizePrivilegeAccess]` endpoints per privilege |
| `InvestigatorPortal.L3.Utilities` | Shared harness | Single-boot factory, `TestIdentities`, service mocks (added here, not in test projects) |
| `InvestigatorPortal.AiAgentProxy.PerformanceTests` | Load/perf | Targets the SSE AI Agent proxy |

Naming convention: `MethodUnderTest_Scenario_ExpectedOutcome`. Mocks declared as private fields, instantiated in `[SetUp]`.

---

## 12. Key Cross-Cutting Libraries

| Library | Role |
|---------|------|
| `Investigate.CaseAndEvidence.Client` | Typed CaseAndEvidence access |
| `Investigate.ConfigurationService.Client` | Typed ConfigurationService access |
| `Investigate.QueryService` | Search/query abstractions |
| `Stratus.Configuration` / `Stratus.TenantService` | System + tenant config, feature management |
| `Stratus.LinkedSystemService` | Multi-storage linked-system resolution |
| `Investigate.TokenManager.Azure` | Azure `TokenCredential` |
| `Investigate.MessageQueues` | Service Bus messaging |
| `Investigate.Http` (`BearerTokenDelegatingHandler`) | Outbound HTTP + bearer injection |
| `Investigate.Logging.Serilog` | Structured logging bootstrap |
| `Stratus.Configuration.FeatureManagement` | Feature/release toggles |

---

## 13. Architectural Characteristics (Summary)

- **BFF/aggregator** — the portal owns orchestration; the SPA stays thin and never holds service credentials.
- **Secure-by-default** — global authorization + per-endpoint privilege gating.
- **Config-driven & multi-tenant** — behaviour varies by tenant config and toggles without redeploy.
- **Resilient integration** — per-service `HttpClient` with connection lifetime management (notably HTTP/2 + SSE tuning for the AI Agent).
- **Real-time first** — SignalR + Service Bus for push updates.
- **Observability** — Serilog + App Insights + client log forwarding + health endpoints.

---

## 14. Notes

- This document is derived directly from the solution's own code and configuration (`Program.cs`, `appsettings*.json`, `Api/`, `Controllers/`, `App_Start/`, `Hubs/`, `README.md`, build/deploy files). For downstream service internals, see the companion `Investigate-Platform-Architecture.md`.
- Placeholder `<...>` values in `appsettings.json` are environment-injected by `Investigate.Deployment` — treat them as the config seam.
