<!-- Registro de Decisión Arquitectónica — Banca por Internet de la entidad BP -->
**Estado:** Aceptado  |  **Fecha:** Diciembre 2026  |  **Autor:** Nabil Galarza López

# ADR-01: Integración con la Plataforma Core Bancaria

## Contexto
La plataforma Core bancaria alberga la información básica del cliente, sus productos financieros y el libro de movimientos. Es el *System of Record* autoritativo para saldos y asientos contables, por lo que cualquier operación de transferencia o pago debe impactarla con garantías transaccionales estrictas. Al mismo tiempo, las consultas de histórico de movimientos representan la mayor proporción del tráfico de banca por internet (relación lectura/escritura típicamente superior a 10:1) y pueden saturar la capacidad transaccional del Core o incrementar costos de licenciamiento por MIPS/transacción si se atienden de forma síncrona directa.

## Opciones Evaluadas

| Opción | Descripción | Ventajas (Pros) | Desventajas (Contras) |
| :--- | :--- | :--- | :--- |
| **Opción A:** API REST/gRPC síncrona vía Capa Anticorrupción (ACL) | Todas las lecturas y escrituras pasan de forma síncrona por un servicio adaptador (ACL) detrás del API Gateway hacia el Core. | • Consistencia fuerte inmediata en lecturas y escrituras.<br>• Arquitectura inicial más simple de operar.<br>• Aísla el modelo de dominio digital del modelo legacy del Core. | • Alto consumo de recursos del Core ante picos de consultas de movimientos.<br>• Latencia y disponibilidad de consultas acopladas directamente al Core.<br>• Ventanas de mantenimiento del Core interrumpen incluso las consultas de histórico. |
| **Opción B:** CDC / Eventos alimentando un modelo de lectura CQRS | Captura de cambios (p.ej. Debezium + Azure Event Hubs) que proyecta movimientos a un almacén de lectura optimizado (p.ej. Azure Cosmos DB o Azure SQL). | • Descarga drásticamente las lecturas del Core.<br>• Latencia muy baja y escalabilidad independiente para consultas.<br>• Permite consultas de histórico incluso durante degradación temporal del Core. | • No resuelve por sí sola las escrituras transaccionales autoritativas (transferencias).<br>• Introduce consistencia eventual en lecturas.<br>• Mayor complejidad operativa (monitoreo de *lag* y proyecciones). |
| **Opción C:** Réplica de base de datos de lectura (*Read Replica*) | Consultas directas desde los microservicios hacia una réplica física/lógica de la BD del Core. | • Menor latencia que el Core transaccional primario.<br>• Replicación nativa del motor de BD sin código de proyección. | • **Alto acoplamiento** al esquema interno del Core: cualquier cambio de tabla rompe los servicios digitales.<br>• Expone modelos legacy complejos y dificulta el gobierno de seguridad y auditoría por API.<br>• Viola el encapsulamiento de microservicios. |

## Decisión
Adoptar un **enfoque híbrido**:
1. **Escrituras (transferencias, pagos) y consultas de saldo autoritativo en tiempo real:** integración **síncrona** contra el Core a través de un servicio adaptador que implementa una **Capa Anticorrupción (Anti-Corruption Layer, ACL)**, protegido con *Circuit Breaker*, *timeouts* estrictos, reintentos con *exponential backoff + jitter*, *Bulkhead* e **idempotencia** mediante clave de transacción (`Idempotency-Key`) para evitar débitos duplicados.
2. **Consultas de histórico de movimientos:** atención desde un **modelo de lectura CQRS** dedicado en Azure (p.ej. Azure Cosmos DB o Azure SQL optimizado para consultas por cliente y rango de fechas), alimentado de forma asíncrona mediante **Change Data Capture (CDC)** (p.ej. Debezium sobre el *transaction log* del Core publicando en **Azure Event Hubs** y procesado por un servicio proyector).

## Justificación Teórica
- **Anti-Corruption Layer (Eric Evans, *Domain-Driven Design*; Microsoft Azure Architecture Center):** traduce entre el lenguaje ubicuo de la banca digital (DTOs modernos en JSON/gRPC) y los contratos propietarios del Core, evitando que la deuda técnica o cambios internos del Core contaminen los microservicios digitales.
- **CQRS (Command Query Responsibility Segregation — Microsoft Azure Architecture Center; Chris Richardson, *microservices.io*):** separa los modelos de escritura y lectura cuando sus cargas, requisitos de latencia y patrones de acceso difieren radicalmente. En banca digital, los movimientos históricos son predominantemente inmutables (*append-only*), escenario ideal para una vista materializada de lectura.
- **Transaction Log Tailing / CDC (*microservices.io*):** captura cambios confirmados en el Core con impacto mínimo sobre su desempeño transaccional, desacoplando la propagación de datos.
- **Patrones de Resiliencia (*Circuit Breaker*, *Retry*, *Bulkhead*, *Idempotency* — Azure Architecture Center):** previenen fallos en cascada cuando el Core experimenta latencia elevada y garantizan seguridad financiera frente a reintentos de red.

## Consecuencias, Riesgos y Mitigación
- **Riesgo de consistencia eventual en movimientos:** un usuario que acaba de realizar una transferencia podría tardar unos segundos en verla reflejada en el histórico CQRS.  
  *Mitigación:* ajustar el *pipeline* CDC para latencias sub-segundo/segundos, devolver el comprobante y el saldo actualizado directamente en la respuesta síncrona de la transferencia (*read-your-own-writes* en sesión), e indicar en la UI la marca temporal de sincronización cuando exista *lag*.
- **Complejidad operativa de mantener dos rutas hacia el Core:**  
  *Mitigación:* instrumentar telemetría distribuida (OpenTelemetry → Azure Monitor) con alertas sobre el *replication lag* de Event Hubs, pruebas automatizadas de reconciliación diaria entre Core y vista CQRS, y contratos versionados en el ACL.

---
