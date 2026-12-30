<!-- Registro de Decisión Arquitectónica — Banca por Internet de la entidad BP -->
**Estado:** Aceptado  |  **Fecha:** Diciembre 2026  |  **Autor:** Nabil Galarza López

# ADR-05: Notificaciones Asíncronas y Selección de Canales/Proveedores

## Contexto
La normativa financiera exige notificar al cliente sobre los movimientos registrados en sus cuentas a través de sistemas propios o externos con un mínimo de **dos canales** (p.ej. notificaciones *push* y SMS/correo electrónico). El envío de notificaciones nunca debe bloquear ni hacer fallar una transferencia exitosa en el Core, pero sí debe garantizar entrega confiable, trazabilidad para auditoría y resiliencia ante caídas de proveedores externos.

## Sub-decisión 5.1: Patrón de Mensajería (Punto a Punto vs. Publish/Subscribe)

| Opción | Descripción | Ventajas (Pros) | Desventajas (Contras) |
| :--- | :--- | :--- | :--- |
| **Opción A:** Bus de eventos **Pub/Sub** (Azure Service Bus Topics / Event Grid / Event Hubs) | El servicio de transferencias/Core publica un evento de dominio (`MovimientoRegistrado`) en un *Topic*; múltiples suscriptores independientes (Notificaciones, Auditoría, Antifraude) reciben su propia copia. | • **Máximo desacoplamiento:** agregar nuevos consumidores (p.ej. analítica o fidelización) no requiere modificar el productor.<br>• Soporta filtrado por suscripción, colas dedicadas por canal, reintentos y *Dead-Letter Queue (DLQ)* nativa.<br>• Garantías de entrega empresarial (sesiones, deduplicación). | • Ligera mayor complejidad de topología (tópicos, suscripciones y reglas de enrutamiento) frente a una cola simple. |
| **Opción B:** Cola punto a punto (Azure Service Bus Queues / Azure Storage Queues) | El productor envía un mensaje directo a una cola consumida exclusivamente por el servicio de notificaciones. | • Modelo sencillo y de menor costo inicial (especialmente Storage Queues). | • **Acoplamiento de intención:** si Auditoría o Antifraude necesitan reaccionar al mismo movimiento, el productor debe conocer y escribir en múltiples colas.<br>• Storage Queues carece de funciones avanzadas de mensajería empresarial (deduplicación nativa, sesiones, filtrado). |
| **Opción C:** Invocación HTTP síncrona al servicio/proveedor de notificaciones | Llamar al proveedor externo dentro del flujo de la transferencia. | • Sin infraestructura de mensajería intermedia. | • **DESCARTADA:** acopla la disponibilidad y latencia de las transferencias a terceros externos; riesgo de inconsistencia si la transferencia se confirma pero falla la notificación. |

## Sub-decisión 5.2: Selección de Canales y Proveedores (Mínimo 2 Canales con Failover)

Se definen **dos canales principales obligatorios** —**Push Móvil** y **SMS / Correo Electrónico Transaccional**— evaluando dos opciones de proveedor por canal:

| Canal | Opción 1 (Primaria Evaluada) | Opción 2 (Alternativa / Failover) | Decisión y Justificación |
| :--- | :--- | :--- | :--- |
| **Canal 1: Push Móvil** | **Azure Notification Hubs (ANH)** enrutando hacia FCM (Android) y APNs (iOS).<br>*Pros:* nativo en Azure, escala a millones de dispositivos, plantillas y telemetría unificadas.<br>*Contras:* costo adicional sobre FCM/APNs directos y dependencia de servicio PaaS Azure. | **Integración directa con FCM + APNs** (o OneSignal).<br>*Pros:* sin intermediario Azure (menor costo directo).<br>*Contras:* obliga a mantener lógica propia de gestión de tokens, reintentos masivos, segmentación y ambos SDK/APIs de servidor. | **Elegido: Azure Notification Hubs** como orquestador unificado sobre FCM/APNs, reduciendo código operativo y manteniendo gobernanza en Azure. Si el push no tiene token activo o falla entrega, se dispara *fallback* a SMS/Email. |
| **Canal 2: SMS Transaccional** | **Azure Communication Services (ACS) SMS.**<br>*Pros:* integración directa con Azure, identidad gestionada (Managed Identity), facturación consolidada.<br>*Contras:* cobertura/enrutamiento local en Ecuador puede requerir validación de *shortcodes* y tarifas por operador. | **Twilio Programmable Messaging** (o agregador SMS local ecuatoriano con SMPP/API).<br>*Pros:* alta entregabilidad global/regional, rutas redundantes en Latinoamérica, soporte maduro de *delivery receipts*.<br>*Contras:* costo por mensaje potencialmente mayor y gestión de proveedor externo. | **Elegido: Esquema multi-proveedor con adaptador agnóstico** — **ACS** como primario (o agregador/Twilio si las pruebas de entregabilidad en Ecuador lo favorecen) y **Twilio** como **proveedor secundario de *failover* automático** ante errores 5xx o caída de tasa de entrega. |
| **Canal 2 (Complemento): Email Transaccional** | **Azure Communication Services (ACS) Email.**<br>*Pros:* integración nativa, baja fricción de seguridad y costo competitivo.<br>*Contras:* analítica de entregabilidad más básica que especialistas dedicados. | **Twilio SendGrid.**<br>*Pros:* estándar de industria para email transaccional bancario, reputación de IPs dedicadas, DKIM/SPF/DMARC avanzados y *webhooks* detallados.<br>*Contras:* gestión contractual externa. | **Elegido: ACS Email** como primario + **SendGrid** como respaldo (*failover*), con registros SPF, DKIM y DMARC estrictos para prevenir *spoofing* bancario. |

## Decisión (ADR-05)
Implementar una arquitectura de notificaciones basada en **Publish/Subscribe con Azure Service Bus Topics**. Al confirmarse un movimiento, se registra el evento `MovimientoRegistrado` mediante el **patrón Transactional Outbox** (garantizando publicación atómica con la transacción local sin pérdida de eventos). El tópico distribuye el evento de forma independiente hacia:
1. **Servicio de Notificaciones**, que enruta a **colas dedicadas por canal** (Push, SMS, Email), cada una con política de reintentos exponenciales y **Dead-Letter Queue (DLQ)** monitoreada.
2. **Servicio de Auditoría** (persistencia inmutable de acciones y alertas enviadas).
3. **Motor Antifraude** (análisis asíncrono en tiempo casi real).

Los consumidores implementan **idempotencia** (tabla/caché de `EventId` procesados) para evitar notificaciones duplicadas bajo entrega *at-least-once*. Para los canales externos, se adopta **Azure Notification Hubs** (Push → FCM/APNs) y **Azure Communication Services** (SMS/Email) con **failover automático hacia Twilio / SendGrid** mediante un adaptador desacoplado (*Strategy Pattern*).

## Justificación Teórica
- **Publish-Subscribe y Competing Consumers (Microsoft Azure Architecture Center):** desacopla productores y consumidores, permite escalado independiente por canal (p.ej. picos de SMS en fechas de pago) y facilita la extensión funcional sin tocar el Core ni el servicio de transferencias.
- **Transactional Outbox Pattern (*microservices.io*, Chris Richardson):** resuelve el problema de escritura dual (*dual-write*) entre base de datos y broker de mensajería, garantizando que ningún movimiento confirmado quede sin notificar.
- **Idempotent Consumer y Dead-Letter Queue (Enterprise Integration Patterns; Azure Architecture Center):** aseguran entrega confiable sin duplicados visibles para el cliente y permiten reprocesamiento controlado y auditable de mensajes fallidos para cumplimiento normativo.

## Consecuencias, Riesgos y Mitigación
- **Duplicación de mensajes por entrega *at-least-once* de Service Bus:**  
  *Mitigación:* habilitar detección de duplicados nativa en Azure Service Bus (`MessageId` = `EventId`) y validación idempotente en cada *worker* de canal antes de invocar al proveedor externo.
- **Acumulación de mensajes en DLQ o degradación silenciosa de un proveedor de SMS/Email:**  
  *Mitigación:* alertas automáticas en Azure Monitor ante cualquier mensaje en DLQ o caída de tasa de entrega (*webhooks* de *delivery status*), *Circuit Breaker* que conmuta automáticamente al proveedor secundario (Twilio/SendGrid) y registro auditable del intento y confirmación de envío.

---
