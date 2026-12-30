# Arquitectura de Soluciones — Banca por Internet (Entidad BP)

**Prueba técnica – Solution Architect**  
**Autor:** Nabil Galarza López  
**Entidad:** BP (Ecuador)  
**Fecha:** Diciembre 2026  
**Stack Base:** Microsoft Azure | SPA: React | Móvil: Flutter | Modelo C4 (Simon Brown)

---

## Descripción

Este repositorio contiene la propuesta integral de arquitectura de soluciones para la plataforma de **Banca por Internet** de **la entidad BP**, diseñada bajo principios de arquitectura desacoplada, **Zero Trust**, alta disponibilidad multi-zona, recuperación ante desastres (**HA/DR**), cumplimiento regulatorio ecuatoriano (**LOPDP 2021** y normativa de la **Superintendencia de Bancos del Ecuador**) y optimización de costos (**FinOps**).

El documento ejecutivo y técnico consolidado se encuentra disponible en:
- **[Documento principal en PDF — v3 actualizada (`docs/Arquitectura_Banca_Internet_BP_v3_actualizada.pdf`)](docs/Arquitectura_Banca_Internet_BP_v3_actualizada.pdf)**
- [Documento original v3 (`docs/Arquitectura_Banca_Internet_BP_v3.pdf`)](docs/Arquitectura_Banca_Internet_BP_v3.pdf) — versión entregada en CoderPad (30/12/2026)
- [Documento extendido en PDF (`docs/Arquitectura_Banca_Internet_BP.pdf`)](docs/Arquitectura_Banca_Internet_BP.pdf)

### Cambios en la versión actualizada

1. **ADR-11:** se alineó el catálogo con el C2: nueve microservicios en AKS (tres base y seis complementarios, incluido Onboarding & IDV), más el BFF Web como contenedor de borde separado.
2. **ADR-08:** se aclaró que Azure AI Face ofrece componentes, incluido *liveness* certificado ISO/IEC 30107-3, y que el proveedor IDV especializado entrega el flujo completo de *onboarding*.
3. **Cosmos DB:** se corrigió la descripción del TTL: un proceso lector del *Change Feed* archiva la auditoría en Blob WORM y, al expirar el TTL, los datos ya archivados se eliminan de Cosmos DB.
4. **Diagrama C2:** el BFF Web quedó dentro del límite del clúster AKS, conservando el flujo Front Door → BFF → APIM.
5. **ADR-06 & ADR-07:** se reemplazó la redacción en primera persona por una redacción técnica e impersonal.
6. **Nota presupuestaria:** se ajustó la redacción sobre el costeo con Azure Pricing Calculator.
7. **Tono:** se sustituyeron expresiones coloquiales de las páginas 1 y 6 por un tono técnico.
8. **Diagrama C3 y metadatos:** se unificaron las etiquetas de Antifraude y Adaptador SPI / BCE con la terminología de componentes y se definieron el autor y el título del PDF.
9. **Etiquetas del diagrama C2:** se reubicaron "Web [HTTPS]" y "REST + JWT" sobre sus respectivas flechas (Front Door → BFF → APIM), separadas del flujo móvil.
10. **ADR-09 (retención):** se unificó en 180 días el tiempo de retención caliente de la auditoría en Cosmos DB.
11. **ADR-08 (redacción):** se precisó la redacción sobre construir el flujo de *onboarding* con componentes sueltos de visión.
12. **Cosmos DB Change Feed:** se aclaró que un proceso lector del *Change Feed* es el que archiva la auditoría en Blob WORM.

---

## Índice del Repositorio

```text
.
├── README.md
├── docs/
│   ├── Arquitectura_Banca_Internet_BP_v3_actualizada.pdf   # Documento principal (versión narrativa actualizada, 9 páginas)
│   ├── Arquitectura_Banca_Internet_BP_v3.pdf   # Versión entregada en CoderPad (30/12/2026)
│   └── Arquitectura_Banca_Internet_BP.pdf   # Documento extendido (Portada, C4, ADR-01..ADR-11, HA/DR, Seguridad, FinOps)
├── diagrams/
│   ├── C1_Contexto.drawio                   # Editable (XML mxGraph) — Nivel 1: Contexto
│   ├── C1_Contexto.png                      # Render alta resolución — Nivel 1: Contexto
│   ├── C2_Contenedores.drawio               # Editable (XML mxGraph) — Nivel 2: Contenedores
│   ├── C2_Contenedores.png                  # Render alta resolución — Nivel 2: Contenedores
│   ├── C3_Componentes.drawio                # Editable (XML mxGraph) — Nivel 3: Componentes
│   └── C3_Componentes.png                   # Render alta resolución — Nivel 3: Componentes
└── adr/
    ├── ADR-01-integracion-core-bancario.md
    ├── ADR-02-sistema-detalle-cliente.md
    ├── ADR-03-capa-integracion-api-gateway.md
    ├── ADR-04-oauth2-oidc-identidad-step-up.md
    ├── ADR-05-notificaciones-asincronas-canales.md
    ├── ADR-06-frontend-spa-react.md
    ├── ADR-07-app-movil-multiplataforma-flutter.md
    ├── ADR-08-onboarding-reconocimiento-facial-seguridad-movil.md
    ├── ADR-09-base-datos-arquitectura-auditoria.md
    ├── ADR-10-persistencia-clientes-frecuentes.md
    └── ADR-11-servicios-adicionales-orquestacion-saga.md
```

---

## Decisiones Arquitectónicas Clave (ADRs)

| ID | Decisión | Opción Elegida | Documento |
| :--- | :--- | :--- | :--- |
| **ADR-01** | Integración con Plataforma Core | Enfoque híbrido: **ACL síncrono** (escrituras/saldos) + **CDC/CQRS** (movimientos) | [ADR-01](adr/ADR-01-integracion-core-bancario.md) |
| **ADR-02** | Sistema de Detalle del Cliente | **API Composition** (*Perfil de Cliente* lazy) + **Cache-Aside (Redis)** | [ADR-02](adr/ADR-02-sistema-detalle-cliente.md) |
| **ADR-03** | Capa de Integración y API Gateway | **Azure API Management (APIM)** + WAF perimetral + mTLS interno | [ADR-03](adr/ADR-03-capa-integracion-api-gateway.md) |
| **ADR-04** | OAuth 2.0 / OIDC (Web, Móvil, Tokens, Step-Up) | **SPA:** Auth Code+PKCE vía **BFF**; **Móvil:** RFC 8252/AppAuth; tokens cortos + rotación + DPoP/mTLS; **Step-Up (`acr`)** | [ADR-04](adr/ADR-04-oauth2-oidc-identidad-step-up.md) |
| **ADR-05** | Notificaciones Asíncronas y Canales | **Pub/Sub (Service Bus Topics)** + Outbox + DLQ; **Push (ANH)** y **SMS/Email (ACS + failover Twilio/SendGrid)** | [ADR-05](adr/ADR-05-notificaciones-asincronas-canales.md) |
| **ADR-06** | Frontend Web (SPA) | **React** con TypeScript + Design System + BFF | [ADR-06](adr/ADR-06-frontend-spa-react.md) |
| **ADR-07** | App Móvil Multiplataforma | **Flutter** (compilado AOT, Impeller, ofuscación nativa) | [ADR-07](adr/ADR-07-app-movil-multiplataforma-flutter.md) |
| **ADR-08** | Onboarding Facial y Protección Móvil | **Proveedor IDV certificado ISO/IEC 30107-3** + biometría local/FIDO2 + **RASP & App Attestation** | [ADR-08](adr/ADR-08-onboarding-reconocimiento-facial-seguridad-movil.md) |
| **ADR-09** | Arquitectura y BD de Auditoría | **Event-Driven** (Service Bus + Outbox) → **Cosmos DB (*append-only*) + Blob WORM** + hash encadenado | [ADR-09](adr/ADR-09-base-datos-arquitectura-auditoria.md) |
| **ADR-10** | Persistencia Clientes Frecuentes | **Modelo CQRS materializado + Cache-Aside (Redis)** con TTL diferenciado e invalidación por eventos | [ADR-10](adr/ADR-10-persistencia-clientes-frecuentes.md) |
| **ADR-11** | Servicios Adicionales y Transferencias | Catálogo ampliado (Onboarding & IDV, Antifraude, Beneficiarios, SPI, Auditoría, Notificaciones; BFF como contenedor separado) + **Saga Orquestada** | [ADR-11](adr/ADR-11-servicios-adicionales-orquestacion-saga.md) |

---

## Diagramas C4 (Simon Brown)

- **Nivel 1 — Contexto:** [`diagrams/C1_Contexto.png`](diagrams/C1_Contexto.png) | [`diagrams/C1_Contexto.drawio`](diagrams/C1_Contexto.drawio)
- **Nivel 2 — Contenedores:** [`diagrams/C2_Contenedores.png`](diagrams/C2_Contenedores.png) | [`diagrams/C2_Contenedores.drawio`](diagrams/C2_Contenedores.drawio)
- **Nivel 3 — Componentes:** [`diagrams/C3_Componentes.png`](diagrams/C3_Componentes.png) | [`diagrams/C3_Componentes.drawio`](diagrams/C3_Componentes.drawio)

### Cómo abrir y editar los archivos `.drawio`
1. **Web (sin instalación):** ingresar a [https://app.diagrams.net](https://app.diagrams.net), seleccionar *Open Existing Diagram* y abrir cualquiera de los archivos en `diagrams/*.drawio`.
2. **VS Code / Cursor:** instalar la extensión *Draw.io Integration* (`hediet.vscode-drawio`) y hacer clic directamente sobre cualquier archivo `.drawio`.
3. **Escritorio:** abrir directamente con **draw.io Desktop** (Windows, macOS o Linux).
