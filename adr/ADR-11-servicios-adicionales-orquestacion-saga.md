<!-- Registro de Decisión Arquitectónica — Banca por Internet de la entidad BP -->
**Estado:** Aceptado  |  **Fecha:** Diciembre 2026  |  **Autor:** Nabil Galarza López

# ADR-11: Servicios Adicionales Propuestos y Orquestación de Transferencias Interbancarias

## Contexto
El requerimiento define inicialmente tres servicios detrás del API Gateway (*Consulta de Datos Básicos*, *Consulta de Movimientos* y *Transferencias*, que a su vez invoca servicios externos según el tipo de transferencia) y señala que la arquitectura debe ser extensible. Para operar una banca por internet moderna y regulada en Ecuador, es necesario identificar los microservicios complementarios del ecosistema y definir el patrón de transacciones distribuidas para transferencias interbancarias.

## Catálogo de Servicios Adicionales Propuestos

1. **Servicio de Antifraude y Motor de Riesgo:** evalúa señales transaccionales en tiempo real (*scoring* previo a autorizar una transferencia: monto inusual, nuevo beneficiario, geolocalización/dispositivo anómalo) para decidir si aprueba, dispara **Step-Up Authentication** (ADR-04d) o bloquea, además de consumir eventos de forma asíncrona para detección de patrones.
2. **Servicio de Notificaciones (ADR-05):** orquestador multicanal (Push, SMS, Email) con *failover* automático de proveedores.
3. **Servicio de Auditoría (ADR-09):** persistencia inmutable *append-only* de trazas operativas y de seguridad.
4. **Servicio de Gestión de Beneficiarios:** administra el directorio de cuentas propias, terceros del banco y cuentas interbancarias frecuentes del cliente, validando formatos y aplicando *Step-Up* al registrar nuevos destinatarios.
5. **Adaptador de Pagos Interbancarios — SPI del Banco Central del Ecuador *(supuesto)*:** servicio de integración (*Anti-Corruption Layer*) que encapsula la comunicación con la red interbancaria nacional (p.ej. Sistema de Pagos Interbancarios — SPI del BCE y/o redes locales como Banred, asumiendo sus protocolos de mensajería y ventanas operativas sin inventar especificaciones internas), aislando al servicio de Transferencias de contratos externos.
6. **Servicio de Onboarding & IDV (ADR-08):** orquesta el alta digital del cliente mediante captura de cédula y *selfie*, prueba de vida con un proveedor IDV certificado ISO/IEC 30107-3, validación contra el Registro Civil del Ecuador *(supuesto)* y alta en el IdP.

En conjunto con los tres servicios base (**Perfil de Cliente**, **Movimientos** y **Transferencias**), AKS aloja **nueve microservicios**, como muestra el diagrama C2. Aparte de estos nueve, el **BFF Web (*Token Handler*, ADR-04a)** se despliega dentro de AKS como un contenedor de borde separado, encargado de la seguridad de sesión de la SPA; el **Servicio de Perfil de Cliente (ADR-02)** es uno de los tres servicios base y compone los datos básicos y detallados del cliente.

## Opciones Evaluadas — Patrón Saga para Transferencias Interbancarias

| Opción | Descripción | Ventajas (Pros) | Desventajas (Contras) |
| :--- | :--- | :--- | :--- |
| **Opción A:** **Saga Orquestada** | El Servicio de Transferencias actúa como orquestador central (máquina de estados persistente) que coordina secuencialmente: validar Antifraude → reservar/debitar en Core (ACL) → enviar instrucción al Adaptador SPI → confirmar o ejecutar transacción compensatoria (reverso en Core) si falla un paso. | • **Flujo explícito, determinista y auditable** en un solo lugar.<br>• Simplifica el manejo de compensaciones, *timeouts* y estados intermedios ("Pendiente de confirmación interbancaria").<br>• Evita dependencias cíclicas entre microservicios y facilita conciliación contable. | • Introduce un componente coordinador que debe diseñarse con alta disponibilidad y estado persistente (evitando que concentre lógica ajena a la orquestación). |
| **Opción B:** **Saga Coreografiada** | Cada servicio reacciona a eventos del servicio anterior sin coordinador central (p.ej. Antifraude publica `RiesgoAprobado` → Core ACL escucha y publica `FondosReservados` → SPI escucha y publica `SPIFallido` → Core ACL compensa). | • Bajo acoplamiento directo y sin punto central de orquestación.<br>• Adecuado para flujos simples con 2 o 3 pasos sin compensaciones complejas. | • **Difícil de rastrear, depurar y auditar** cuando existen múltiples ramas de error, *timeouts* de redes externas (SPI) o conciliaciones pendientes.<br>• Alto riesgo de dependencias implícitas y complejidad exponencial al agregar nuevos tipos de pago. |

## Decisión
Adoptar el catálogo de **seis servicios complementarios** detrás de **Azure API Management**, con el **BFF Web** como contenedor de borde separado entre **Azure Front Door** y **Azure API Management**, y aplicar una **arquitectura híbrida de coordinación**:
- **Saga Orquestada** (con máquina de estados persistente e idempotente dentro del **Servicio de Transferencias**) para el flujo crítico de transferencias interbancarias (Antifraude → Core ACL → Adaptador SPI → Confirmación/Compensación).
- **Coreografía por eventos (Pub/Sub)** exclusivamente para efectos secundarios desacoplados posteriores a la confirmación (publicación de `MovimientoRegistrado` vía Outbox hacia Notificaciones, Auditoría y actualización de caché/CQRS).

## Justificación Teórica
- **Saga Pattern — Orchestration (*microservices.io*, Chris Richardson; Azure Architecture Center):** es el patrón recomendado para transacciones distribuidas de múltiples pasos con compensaciones críticas donde la visibilidad del estado y la trazabilidad regulatoria son prioritarias.
- **Compensating Transaction Pattern (Azure Architecture Center):** dado que no es viable usar *Two-Phase Commit (2PC)* sobre sistemas bancarios heterogéneos y redes interbancarias externas (SPI), la compensación explícita (reverso contable o liberación de fondos retenidos) garantiza consistencia financiera eventual controlada.

## Consecuencias, Riesgos y Mitigación
- **Estado incierto (*timeout*) al invocar el adaptador SPI externo:**  
  *Mitigación:* marcar la transferencia en estado `EN_VERIFICACION` (nunca reversar ciegamente ante un *timeout* de red sin consultar), ejecutar consultas idempotentes de estado contra el adaptador externo y alimentar un proceso automatizado de **reconciliación** con alertas operativas.

---
