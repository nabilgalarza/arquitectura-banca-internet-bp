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
- **[Documento principal en PDF — v3 corregida (`docs/Arquitectura_Banca_Internet_BP_v3_corregida.pdf`)](docs/Arquitectura_Banca_Internet_BP_v3_corregida.pdf)** (10 páginas)
- [Documento extendido en PDF (`docs/Arquitectura_Banca_Internet_BP_corregida.pdf`)](docs/Arquitectura_Banca_Internet_BP_corregida.pdf) (27 páginas) — documento extendido corregido y alineado con la v3 corregida

### Cambios en la versión corregida respecto de la versión entregada en CoderPad (30/12/2026)

1. **ADR-11:** catálogo alineado con el C2: nueve microservicios en AKS (tres base y seis complementarios, incluido Onboarding & IDV), más el BFF Web como contenedor de borde separado.
2. **ADR-08:** se reconoce que Azure AI Face y AWS Rekognition ofrecen *liveness* certificado ISO/IEC 30107-3; el proveedor IDV especializado se justifica por el flujo completo (cédula ecuatoriana, fraude documental, orquestación KYC, SLA).
3. **ADR-09 y Cosmos DB:** un proceso lector del *Change Feed* archiva la auditoría en Blob WORM; el TTL solo purga registros > 180 días ya archivados. Retención caliente unificada en 180 días.
4. **Resiliencia:** Service Bus Premium con Geo-Replication (replica metadatos y mensajes) y reenvío desde la tabla Outbox; RPO 0 ante caída de zona y ≤ 30 s ante caída regional.
5. **Diagrama C1:** supuestos con el color de la leyenda y flechas separadas para transferencias y CDC.
6. **Diagrama C2:** BFF Web dentro de AKS, clientes fuera del perímetro de Azure ("Dispositivos del cliente"), Front Door identificado en el borde global y etiquetas reubicadas sobre sus flechas.
7. **Diagrama C3:** etiquetas de la Saga y del Outbox en sus flechas, y Antifraude / Adaptador SPI rotulados como contenedores, coherentes con la leyenda.
8. **Azure Managed Redis:** reemplaza a Azure Cache for Redis (su sucesor), en texto y diagramas.
9. **Tono y forma:** redacción técnica e impersonal, sin expresiones coloquiales; pie de página y metadatos (título, autor, asunto) actualizados.
10. **Documento extendido:** se corrigió el documento extendido (27 páginas) y se alineó con la v3 corregida; reemplaza al documento extendido anterior de 26 páginas.

---

## Índice del Repositorio

```text
.
├── README.md
├── docs/
│   ├── Arquitectura_Banca_Internet_BP_v3_corregida.pdf   # Documento principal (versión corregida, 10 páginas)
│   └── Arquitectura_Banca_Internet_BP_corregida.pdf   # Documento extendido corregido y alineado con la v3 corregida (27 páginas; Portada, C4, ADR-01..ADR-11, HA/DR, Seguridad, FinOps)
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
| **ADR-02** | Sistema de Detalle del Cliente | **API Composition** (*Perfil de Cliente* lazy) + **Cache-Aside (Azure Managed Redis)** | [ADR-02](adr/ADR-02-sistema-detalle-cliente.md) |
| **ADR-03** | Capa de Integración y API Gateway | **Azure API Management (APIM)** + WAF perimetral + mTLS interno | [ADR-03](adr/ADR-03-capa-integracion-api-gateway.md) |
| **ADR-04** | OAuth 2.0 / OIDC (Web, Móvil, Tokens, Step-Up) | **SPA:** Auth Code+PKCE vía **BFF**; **Móvil:** RFC 8252/AppAuth; tokens cortos + rotación + DPoP/mTLS; **Step-Up (`acr`)** | [ADR-04](adr/ADR-04-oauth2-oidc-identidad-step-up.md) |
| **ADR-05** | Notificaciones Asíncronas y Canales | **Pub/Sub (Service Bus Topics)** + Outbox + DLQ; **Push (ANH)** y **SMS/Email (ACS + failover Twilio/SendGrid)** | [ADR-05](adr/ADR-05-notificaciones-asincronas-canales.md) |
| **ADR-06** | Frontend Web (SPA) | **React** con TypeScript + Design System + BFF | [ADR-06](adr/ADR-06-frontend-spa-react.md) |
| **ADR-07** | App Móvil Multiplataforma | **Flutter** (compilado AOT, Impeller, ofuscación nativa) | [ADR-07](adr/ADR-07-app-movil-multiplataforma-flutter.md) |
| **ADR-08** | Onboarding Facial y Protección Móvil | **Proveedor IDV certificado ISO/IEC 30107-3** + biometría local/FIDO2 + **RASP & App Attestation** | [ADR-08](adr/ADR-08-onboarding-reconocimiento-facial-seguridad-movil.md) |
| **ADR-09** | Arquitectura y BD de Auditoría | **Event-Driven** (Service Bus + Outbox) → **Cosmos DB (*append-only*) + Blob WORM** + hash encadenado | [ADR-09](adr/ADR-09-base-datos-arquitectura-auditoria.md) |
| **ADR-10** | Persistencia Clientes Frecuentes | **Modelo CQRS materializado + Cache-Aside (Azure Managed Redis)** con TTL diferenciado e invalidación por eventos | [ADR-10](adr/ADR-10-persistencia-clientes-frecuentes.md) |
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
