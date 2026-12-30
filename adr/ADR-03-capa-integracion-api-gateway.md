<!-- Registro de Decisión Arquitectónica — Banca por Internet de la entidad BP -->
**Estado:** Aceptado  |  **Fecha:** Diciembre 2026  |  **Autor:** Nabil Galarza López

# ADR-03: Capa de Integración y API Gateway

## Contexto
El sistema requiere una capa de integración centralizada que reciba las peticiones de los canales digitales (SPA React y App móvil Flutter) y las enrute hacia los servicios de negocio según el tipo de transacción —inicialmente tres servicios: *Consulta de Datos Básicos*, *Consulta de Movimientos* y *Transferencias* (el cual invoca servicios externos según el tipo de transferencia)— permitiendo incorporar nuevos servicios sin impactar a los clientes. En un entorno bancario, esta capa debe aplicar controles uniformes de seguridad, límite de tasa, auditoría técnica y observabilidad.

## Opciones Evaluadas

| Opción | Descripción | Ventajas (Pros) | Desventajas (Contras) |
| :--- | :--- | :--- | :--- |
| **Opción A:** Azure API Management (APIM) | Servicio PaaS gestionado de API Gateway en Azure (tier *Premium* o *Standard v2* con integración VNet y soporte multi-región). | • Integración nativa con Azure AD/Entra, Key Vault, Azure Monitor y VNet privada.<br>• Soporta *Gateway Offloading* completo (validación JWT, *rate limiting*, cuotas, transformación, mTLS hacia backends).<br>• Portal de desarrolladores, versionado de APIs y alta disponibilidad nativa (zonas/multi-región). | • Costo mayor en tier *Premium* (necesario para multi-región e inyección VNet completa).<br>• Riesgo de sobreusar políticas XML si se introduce lógica de negocio. |
| **Opción B:** Kong Gateway (autogestionado en AKS o Enterprise) | API Gateway basado en NGINX/OpenResty desplegado sobre Kubernetes (AKS) o versión comercial Enterprise. | • Muy bajo *overhead* de latencia y alta portabilidad multi-nube.<br>• Amplio ecosistema de *plugins* (JWT, mTLS, *rate limiting*). | • Mayor carga operativa (actualizaciones, parches, HA del plano de control y base de datos/DB-less) si es autogestionado.<br>• Licenciamiento Enterprise adicional para funcionalidades bancarias avanzadas y soporte 24/7. |
| **Opción C:** Azure Application Gateway (WAF L7) únicamente | Usar un balanceador L7 con WAF como única puerta de entrada sin API Gateway dedicado. | • Menor costo y menos componentes en la ruta de red.<br>• Protección WAF OWASP nativa en capa HTTP. | • Carece de capacidades de gobierno de APIs: no valida claims JWT complejos, no gestiona versionado, cuotas por cliente/operación, catálogo de APIs ni políticas granulares por transacción.<br>• Obliga a duplicar controles transversales en cada microservicio. |

## Decisión
Adoptar **Azure API Management (APIM)** como API Gateway central de la capa de integración, desplegado detrás de un borde con **WAF** (**Azure Front Door con WAF** o **Azure Application Gateway WAF**) bajo un esquema de **defensa en profundidad**. APIM operará con integración de red privada (VNet) y comunicación **mTLS** hacia los microservicios internos, aplicando políticas estandarizadas de validación de JWT contra el endpoint JWKS del IdP corporativo, *rate limiting* y *throttling* por usuario/operación, inyección de identificadores de correlación (`X-Correlation-ID`) y envío de telemetría a Azure Monitor.

## Justificación Teórica
- **Gateway Routing y Gateway Offloading (Microsoft Azure Architecture Center):** desacopla a los clientes de la topología interna de microservicios (permitiendo agregar nuevos servicios detrás de rutas versionadas `/v1/...`) y descarga preocupaciones transversales (autenticación perimetral, TLS, *throttling*, *logging*) fuera del código de negocio.
- **API Gateway Pattern (*microservices.io*, Chris Richardson):** proporciona un punto único de entrada coherente para múltiples tipos de clientes, evitando el acoplamiento directo entre frontends y microservicios internos.
- **Defensa en Profundidad y Zero Trust:** combinar WAF perimetral (protección L7 contra OWASP Top 10 y DDoS) con APIM (validación de identidad, contratos OpenAPI y cuotas) y **mTLS** hacia los backends asegura autenticación mutua incluso dentro de la red privada.

## Consecuencias, Riesgos y Mitigación
- **Riesgo de antipatrón Smart Gateway / ESB** (acumular lógica de negocio compleja en políticas de APIM):  
  *Mitigación:* restringir APIM estrictamente a enrutamiento, seguridad perimetral, validación de esquemas y *throttling*; toda orquestación de negocio reside en los microservicios.
- **Riesgo de punto único de fallo y costo en Azure:**  
  *Mitigación:* desplegar APIM con redundancia de zonas de disponibilidad (y réplica pasiva/activa en región secundaria para DR), gestionar configuraciones como código (IaC con Terraform/Bicep) y dimensionar unidades con autoescalado basado en capacidad/TPS para optimizar el presupuesto.

---
