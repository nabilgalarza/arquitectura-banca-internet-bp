<!-- Registro de Decisión Arquitectónica — Banca por Internet de la entidad BP -->
**Estado:** Aceptado  |  **Fecha:** Diciembre 2026  |  **Autor:** Nabil Galarza López

# ADR-10: Mecanismo de Persistencia y Optimización para Clientes Frecuentes

## Contexto
El requerimiento solicita proponer un mecanismo de persistencia para **clientes frecuentes** (*hot accounts* o usuarios recurrentes que consultan repetidamente sus productos, perfil, beneficiarios y movimientos recientes) basado en patrones de diseño, con el objetivo de minimizar latencia percibida, descargar al Core bancario y optimizar costos de cómputo/lectura.

## Opciones Evaluadas

| Opción | Descripción | Ventajas (Pros) | Desventajas (Contras) |
| :--- | :--- | :--- | :--- |
| **Opción A:** **Cache-Aside** con Azure Cache for Redis | La aplicación consulta primero Redis; ante *cache miss*, consulta la fuente de datos (modelo CQRS / Core), devuelve la respuesta y pobla Redis con un TTL definido. | • Control granular de qué se cachea (solo clientes activos/frecuentes) y su TTL.<br>• Resiliencia natural: si Redis falla, el sistema continúa operando degradado contra el almacén base.<br>• Excelente latencia (sub-milisegundo en red privada). | • Primer acceso tras expiración sufre *cache miss*.<br>• Riesgo de datos ligeramente obsoletos si no se combina con invalidación dirigida por eventos. |
| **Opción B:** **Read-Through / Write-Behind** | La capa de caché intercepta todas las lecturas y escrituras, persistiendo de forma diferida en la base de datos subyacente. | • Código de aplicación más simple al delegar lectura/escritura al proveedor de caché.<br>• Absorbe picos de escritura. | • **Riesgo inaceptable para operaciones bancarias en *Write-Behind*:** una caída del nodo de caché antes de volcar a BD provoca pérdida de escrituras confirmadas.<br>• Mayor acoplamiento a proveedores especializados de caché en memoria. |
| **Opción C:** **Modelo de lectura CQRS materializado** (Cosmos DB / Azure SQL Read Store) sin caché en memoria | Vistas precalculadas optimizadas por cliente actualizadas por CDC/eventos. | • Lecturas rápidas y persistentes con historial amplio sin límites de memoria RAM.<br>• Consistencia estructurada y consultas complejas (filtros por fecha/monto). | • Latencia y costo por RU/DTU mayores que Redis cuando un cliente frecuente realiza consultas repetitivas de perfil, productos o últimos movimientos en la misma sesión. |

## Decisión
Adoptar una **estrategia combinada de dos niveles** totalmente coherente con ADR-01 y ADR-02:
1. **Nivel 1 (Memoria — Clientes Frecuentes):** patrón **Cache-Aside** sobre **Azure Cache for Redis** (desplegado en VNet privada con *Private Endpoint* y replicación de zona) para almacenar las vistas más consultadas de clientes activos/frecuentes: resumen de productos/cuentas, perfil consolidado, lista de beneficiarios frecuentes y últimas *N* transacciones recientes.
2. **Nivel 2 (Persistencia de Lectura):** **modelo de lectura CQRS materializado** (ADR-01) alimentado por CDC desde el Core para históricos extensos y respaldo en *cache miss*.

**Políticas operativas de caché:**
- **TTL diferenciado por volatilidad:** 1–2 minutos para resúmenes de productos/últimos movimientos; 5–15 minutos para perfil detallado y beneficiarios frecuentes.
- **Invalidación dirigida por eventos (*Event-Driven Cache Invalidation*):** un consumidor ligero suscrito a **Azure Service Bus** (eventos `MovimientoRegistrado`, `PerfilActualizado`, `BeneficiarioModificado`) elimina o refresca inmediatamente la clave afectada (`cliente:{hash_id}:resumen`), reduciendo la ventana de obsolescencia a prácticamente cero.
- **Seguridad de datos sensibles:** cifrado TLS 1.3 en tránsito, cifrado en reposo, claves opacas (sin cédula ni número de cuenta en el nombre de la clave) y cifrado a nivel de campo (o exclusión de atributos críticos) para datos personales sensibles. **Los saldos autoritativos previos a ejecutar un débito jamás se toman del caché**, sino directamente del Core vía ACL (ADR-01).

## Diagrama Textual de Componentes Interactuantes

```text
[React SPA / Flutter App]
           |
           v  (HTTPS / TLS 1.3)
  [Azure API Management (APIM)]
           |
           v  (mTLS en VNet)
[Microservicios: Perfil / Movimientos / Beneficiarios]
     |                        |
     | 1. GET (Cache-Aside)   | 2. Si Cache Miss -> Consulta
     v                        v
[Azure Cache for Redis]  [Modelo Lectura CQRS (Cosmos/SQL)]  <--- [CDC / Event Hubs] <--- [Core Bancario]
     ^                                                                                        |
     | 3. Invalidación reactiva (DEL clave)                                                   |
     +---- [Worker Invalidación] <--- [Azure Service Bus Topics: MovimientoRegistrado / PerfilActualizado]
```

## Justificación Teórica
- **Cache-Aside + Materialized View (Microsoft Azure Architecture Center):** permite que solo los clientes frecuentes permanezcan "calientes" en RAM (*working set* natural por política LRU — *Least Recently Used*), optimizando el costo de memoria mientras el modelo CQRS absorbe el resto del universo de clientes.
- **Event-Driven Invalidation:** resuelve la principal debilidad clásica del patrón Cache-Aside (obsolescencia ante cambios concurrentes) aprovechando el mismo bus de eventos ya adoptado en ADR-05.

## Consecuencias, Riesgos y Mitigación
- **Efecto estampida (*Cache Stampede*) en picos masivos (p.ej. quincena/fin de mes):**  
  *Mitigación:* aplicar *jitter* aleatorio en los TTL, bloqueos cortos por clave (*singleflight*) en caso de *miss* concurrente y autoescalado del nivel de lectura CQRS.

---
