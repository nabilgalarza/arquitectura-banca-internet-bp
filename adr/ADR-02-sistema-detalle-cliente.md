<!-- Registro de Decisión Arquitectónica — Banca por Internet de la entidad BP -->
**Estado:** Aceptado  |  **Fecha:** Diciembre 2026  |  **Autor:** Nabil Galarza López

# ADR-02: Integración con el Sistema Independiente de Detalle del Cliente

## Contexto
La información del cliente reside en dos sistemas distintos: el Core (datos básicos de identificación y productos) y un sistema independiente que provee datos detallados (p.ej. información sociodemográfica extendida, direcciones adicionales, datos laborales o atributos KYC complementarios) únicamente cuando ciertos flujos los requieren. La frecuencia de acceso a este detalle es considerablemente menor que la consulta de datos básicos o movimientos.

## Opciones Evaluadas

| Opción | Descripción | Ventajas (Pros) | Desventajas (Contras) |
| :--- | :--- | :--- | :--- |
| **Opción A:** Llamada síncrona bajo demanda (*lazy*) directa con Cache-Aside | El cliente o cada microservicio llama al sistema de detalle solo cuando lo necesita, usando caché distribuido. | • No requiere replicar ni sincronizar bases de datos.<br>• Datos relativamente frescos según TTL. | • Si cada canal/servicio integra ambas fuentes por separado, se duplica lógica de agregación y manejo de errores.<br>• Aumenta el acoplamiento de los frontends a la topología interna. |
| **Opción B:** Replicación continua por eventos a un almacén propio | Sincronizar permanentemente todo el detalle de clientes hacia una BD propia de banca digital vía eventos/CDC. | • Latencia mínima y alta disponibilidad local para consultas de detalle.<br>• Independencia total en tiempo de lectura. | • **Sobreingeniería** para datos de uso ocasional.<br>• Duplica datos personales sensibles (PII), ampliando superficie de cumplimiento normativo (LOPDP) y costos de almacenamiento/sincronización.<br>• Depende de que el sistema externo emita eventos confiables. |
| **Opción C:** API Composition (servicio *Perfil de Cliente*) + carga *lazy* + Cache-Aside (Azure Cache for Redis) | Un microservicio agregador expone una vista unificada del perfil; consulta datos básicos del Core y solo invoca al sistema de detalle bajo demanda (parámetro/endpoint específico), cacheando el resultado en Redis. | • Encapsula la agregación en un único componente reutilizable por React y Flutter.<br>• Evita duplicar PII de forma persistente.<br>• Reduce drásticamente llamadas repetidas al sistema de detalle mediante Redis.<br>• Permite degradación elegante si el sistema de detalle falla. | • En *cache miss* la latencia incluye la llamada síncrona al sistema de detalle.<br>• Requiere política clara de invalidación/TTL para evitar datos obsoletos tras actualizaciones. |

## Decisión
Implementar el patrón **API Composition** mediante un microservicio de **"Perfil de Cliente"** que orquesta la consulta de datos básicos (Core) y realiza la invocación **bajo demanda (*lazy*)** al sistema independiente de detalle únicamente en los casos de uso que lo requieran, respaldado por una caché distribuida con el patrón **Cache-Aside** sobre **Azure Cache for Redis**.

## Justificación Teórica
- **API Composition (*microservices.io*, Chris Richardson):** es el patrón estándar para unir datos pertenecientes a múltiples servicios o sistemas de registro sin crear una base de datos monolítica compartida ni transferir la complejidad de orquestación a la SPA o a la app móvil.
- **Cache-Aside (Microsoft Azure Architecture Center):** optimiza lecturas repetitivas dentro de una misma sesión o ventana operativa (TTL corto de 5 a 15 minutos) sin incurrir en la complejidad de sincronización continua, respetando el principio de minimización de datos personales.
- **Principio de Degradación Elegante (*Graceful Degradation*):** al separar los datos básicos de los detallados en el agregador, una indisponibilidad del sistema de detalle no bloquea el acceso del cliente a su banca por internet ni a sus operaciones principales.

## Consecuencias, Riesgos y Mitigación
- **Latencia en *cache miss* y dependencia temporal del sistema de detalle:**  
  *Mitigación:* establecer *timeouts* estrictos (p.ej. 1.5–2 s), *Circuit Breaker* independiente para el sistema de detalle y respuesta parcial controlada (devolviendo datos básicos del Core con un indicador de detalle temporalmente no disponible cuando el flujo no sea bloqueante).
- **Exposición de datos sensibles (PII) en caché y posible obsolescencia:**  
  *Mitigación:* desplegar Azure Cache for Redis con *Private Endpoint* dentro de la VNet, cifrado TLS 1.3 en tránsito y cifrado en reposo, claves de caché sin PII legible (uso de identificadores opacos), TTL corto (5–15 min) e invalidación explícita inmediata ante cualquier operación de actualización de datos del cliente.

---
