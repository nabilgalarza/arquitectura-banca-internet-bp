<!-- Registro de Decisión Arquitectónica — Banca por Internet de la entidad BP -->
**Estado:** Aceptado  |  **Fecha:** Diciembre 2026  |  **Autor:** Nabil Galarza López

# ADR-09: Base de Datos y Arquitectura de Auditoría

## Contexto
La solución debe mantener una **base de datos de auditoría de todas las acciones del cliente** (inicios de sesión, consultas de saldos y movimientos, intentos fallidos, cambios de perfil, registro de beneficiarios, transferencias, desafíos MFA y notificaciones enviadas). En el sector financiero, la auditoría es un requisito regulatorio crítico que exige completitud, inmutabilidad, no repudio y retención multianual sin penalizar la latencia de las operaciones del usuario.

## Opciones Evaluadas

| Opción | Descripción | Ventajas (Pros) | Desventajas (Contras) |
| :--- | :--- | :--- | :--- |
| **Opción A:** Servicio de Auditoría **Event-Driven** (Service Bus / Event Hubs) → almacén **append-only inmutable** (**Azure Cosmos DB** con *Change Feed* + **Azure Blob Storage WORM**) | Cada microservicio emite eventos de auditoría (usando *Outbox* en transacciones críticas); un servicio dedicado los persiste en Cosmos DB (consulta rápida operativa) y archiva lotes con **hash encadenado** en Blob Storage con política de inmutabilidad **WORM** (*Write Once, Read Many*). | • **Cero impacto en latencia** de la transacción principal y total desacoplamiento.<br>• Escalabilidad masiva para alto volumen de eventos de lectura y escritura.<br>• Inmutabilidad legal certificable (WORM) y detección de alteración mediante hash encadenado.<br>• Bajo costo de retención multianual al combinar almacenamiento caliente y frío/archivo. | • Consistencia eventual de milisegundos/segundos para visualizar el log.<br>• Requiere gobernanza de esquemas de eventos (p.ej. CloudEvents / JSON Schema) y monitoreo de DLQ. |
| **Opción B:** Escritura síncrona directa desde cada microservicio a una BD relacional central (Azure SQL) | Cada servicio inserta filas de auditoría de manera síncrona en una base de datos relacional compartida durante cada petición HTTP. | • Consistencia inmediata y modelo SQL familiar para reportes ad-hoc. | • **Antipatrón de BD compartida:** crea un cuello de botella y punto único de fallo que degrada o detiene la banca por internet si la BD de auditoría se satura.<br>• Costos elevados de almacenamiento y mantenimiento de índices a medida que crece el histórico multianual.<br>• Un administrador con altos privilegios podría alterar registros si no existe capa WORM externa. |

## Decisión
Implementar un **Servicio de Auditoría orientado a eventos (*Event-Driven*)** que consume de **Azure Service Bus / Azure Event Hubs** (recibiendo tanto el evento `MovimientoRegistrado` del ADR-05 como eventos de acceso y seguridad emitidos desde APIM y microservicios). Para operaciones financieras críticas, los emisores garantizan la publicación mediante el **patrón Transactional Outbox** (o *Event Sourcing* selectivo en el libro de eventos transaccionales). El servicio persiste los registros en un modelo **append-only** en **Azure Cosmos DB** (retención caliente de 90–180 días para consultas rápidas de soporte, reclamos y cumplimiento) y, mediante **Cosmos DB Change Feed**, consolida y archiva periódicamente los registros en **Azure Blob Storage con Inmutabilidad WORM** (políticas *time-based retention* bloqueadas) aplicando **encadenamiento criptográfico de hashes (SHA-256)** por lote/secuencia para garantizar integridad verificable (*tamper-evidence*).

## Justificación Teórica
- **Event-Driven Architecture & Transactional Outbox (*microservices.io*; Azure Architecture Center):** desacopla la escritura de auditoría del camino síncrono del cliente sin sacrificar durabilidad ni integridad transaccional.
- **Inmutabilidad WORM y Hash Encadenado:** responde a controles de no repudio y preservación de evidencia digital de **ISO/IEC 27001:2022** y normativa de la Superintendencia de Bancos del Ecuador, asegurando que ni siquiera cuentas privilegiadas puedan modificar o borrar trazas históricas dentro del período de retención legal.

## Consecuencias, Riesgos y Mitigación
- **Pérdida potencial de eventos no transaccionales (p.ej. consultas de solo lectura) si el broker falla momentáneamente:**  
  *Mitigación:* *buffering* local con reintentos asíncronos en los servicios, respaldo de trazas de acceso en **Azure Monitor / Log Analytics** y alertas inmediatas ante cualquier mensaje en *Dead-Letter Queue (DLQ)* de auditoría.
- **Exposición de PII o secretos en los registros de auditoría:**  
  *Mitigación:* enmascaramiento estricto (nunca registrar contraseñas, tokens, CVV ni biometría cruda), cifrado con claves gestionadas por el cliente (**CMK en Azure Key Vault**) y control de acceso basado en roles (RBAC) con principio de mínimo privilegio.

---
