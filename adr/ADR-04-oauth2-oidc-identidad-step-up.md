<!-- Registro de Decisión Arquitectónica — Banca por Internet de la entidad BP -->
**Estado:** Aceptado  |  **Fecha:** Diciembre 2026  |  **Autor:** Nabil Galarza López

# ADR-04: Autenticación, Autorización y Gestión de Identidad con OAuth 2.0 / OIDC

La organización cuenta con un producto corporativo existente compatible con **OAuth 2.0**. Para cumplir con los requisitos de seguridad bancaria en dos tipos de clientes distintos (SPA en React y App móvil en Flutter), con onboarding móvil basado en reconocimiento facial y posterior acceso mediante credenciales/biometría, esta decisión se descompone en cuatro sub-decisiones alineadas con los estándares vigentes (**RFC 6749**, **RFC 7636**, **RFC 8252**, **RFC 9700**, **OAuth 2.1 draft** y **OpenID Connect Core 1.0**).

## ADR-04a: Flujo OAuth 2.0 para la SPA (React)

| Opción | Descripción | Ventajas (Pros) | Desventajas (Contras) |
| :--- | :--- | :--- | :--- |
| **Opción A:** Authorization Code + PKCE vía **patrón BFF** (*Token Handler*) | Un backend ligero (BFF) actúa como cliente confidencial OAuth, ejecuta el intercambio de tokens con el IdP y mantiene la sesión con el navegador vía cookies `HttpOnly`, `Secure`, `SameSite=Strict/Lax`. | • **Los tokens nunca llegan al navegador**, eliminando su robo vía XSS.<br>• Permite usar credenciales de cliente confidencial y proteger Refresh Tokens en servidor.<br>• Alineado con las recomendaciones más estrictas para banca digital y RFC 9700. | • Añade un componente ligero (BFF) que mantener y escalar.<br>• Requiere protección CSRF (mitigada con `SameSite` + cabeceras personalizadas/tokens anti-CSRF). |
| **Opción B:** Authorization Code + PKCE directamente en el navegador | La SPA React actúa como cliente público OAuth, almacena el Access Token en memoria JS y renueva sesión vía Refresh Token rotativo o iframe silencioso. | • Menos infraestructura (no requiere BFF).<br>• Cumple el mínimo aceptado por OAuth 2.1 para clientes públicos. | • Mayor exposición ante vulnerabilidades XSS (cualquier script inyectado puede usar o exfiltrar tokens en memoria).<br>• Restricciones de cookies de terceros en navegadores modernos afectan renovaciones silenciosas. |
| **Opción C:** Implicit Grant (`response_type=token`, RFC 6749) | El IdP retorna el Access Token directamente en el fragmento de la URL al navegador. | • Flujo históricamente simple sin llamada *back-channel*. | • **DESCARTADA:** explícitamente deprecada y prohibida por **RFC 9700** (*OAuth 2.0 Security BCP*) y eliminada en **OAuth 2.1 draft** por filtración de tokens en historial/Referer/logs y falta de validación del receptor. |

- **Decisión (ADR-04a):** **Authorization Code + PKCE (RFC 7636) mediante patrón BFF (Token Handler)** con cookies `HttpOnly`, `Secure` y `SameSite=Lax/Strict`.
- **Justificación teórica:** el borrador de **OAuth 2.1** y el **RFC 9700** descartan el flujo Implicit y exigen PKCE en todos los flujos de código de autorización. Para aplicaciones bancarias de alto riesgo, la guía *OAuth 2.0 for Browser-Based Applications* (IETF) y el patrón **Backend for Frontend** (Azure Architecture Center) recomiendan el modelo BFF/Token Handler para impedir que el código JavaScript manipule tokens portadores (*bearer tokens*).

## ADR-04b: Flujo OAuth 2.0 para la App Móvil (Flutter)

| Opción | Descripción | Ventajas (Pros) | Desventajas (Contras) |
| :--- | :--- | :--- | :--- |
| **Opción A:** Authorization Code + PKCE con **navegador del sistema** (RFC 8252 / AppAuth) | La app Flutter abre Custom Tabs (Android) o `ASWebAuthenticationSession` (iOS) para autenticar contra el IdP corporativo y recibe el código vía Universal Links / App Links verificados. | • Cumple íntegramente **RFC 8252** (*OAuth 2.0 for Native Apps*) y **RFC 9700**.<br>• La app nunca toca la contraseña del cliente.<br>• Permite MFA, FIDO2/Passkeys y cambios de política en el IdP sin recompilar la app. | • Breve transición visual al navegador del sistema durante el login inicial (mitigada con Custom Tabs estilizados y acceso posterior por biometría local). |
| **Opción B:** Resource Owner Password Credentials (ROPC, RFC 6749) | La app recolecta usuario y contraseña en campos nativos y los envía directamente al endpoint de token del IdP. | • Experiencia 100% nativa sin abrir navegador. | • **DESCARTADA:** prohibida por **RFC 9700** y eliminada en **OAuth 2.1 draft**; acopla la app al mecanismo de credenciales, impide MFA federado estándar y aumenta el riesgo de *phishing* y exposición de contraseñas. |
| **Opción C:** WebView embebido dentro de la app | Renderizar el login del IdP dentro de un componente `WebView` interno de Flutter. | • Apariencia integrada dentro de la app. | • **DESCARTADA:** contraviene **RFC 8252**; la app anfitriona puede interceptar pulsaciones/cookies, los IdP modernos bloquean WebViews y se pierde el aislamiento de seguridad del sistema operativo. |

- **Decisión (ADR-04b):** **Authorization Code + PKCE utilizando el navegador del sistema externo (RFC 8252)** implementado mediante librerías estándar basadas en **AppAuth** (`flutter_appauth`) con **App Links (Android) / Universal Links (iOS)** para evitar secuestro de esquemas URI personalizados. Tras el **onboarding móvil con reconocimiento facial** (prueba de vida y verificación biométrica contra identidad oficial, que vincula el dispositivo), los accesos subsecuentes se agilizan con **biometría local** (Face ID / Touch ID / BiometricPrompt) que desbloquea criptográficamente el acceso al Refresh Token o clave privada en el enclave seguro del dispositivo.
- **Justificación teórica:** el **RFC 8252** (*OAuth 2.0 for Native Apps*) establece el uso obligatorio del navegador externo del sistema junto con **PKCE (RFC 7636)** para prevenir la intercepción del código de autorización por aplicaciones maliciosas, mientras que **RFC 9700** y **OAuth 2.1 draft** eliminan ROPC por exponer credenciales primarias al cliente.

## ADR-04c: Gestión, Ciclo de Vida y Protección de Tokens

| Opción | Descripción | Ventajas (Pros) | Desventajas (Contras) |
| :--- | :--- | :--- | :--- |
| **Opción A:** Access Tokens cortos (5–10 min) + **Refresh Tokens rotativos** con detección de reutilización + *sender-constraint* (DPoP/mTLS) | Tokens de acceso efímeros; cada renovación emite un nuevo Refresh Token e invalida el anterior. Si se detecta reutilización de uno revocado, se invalida toda la familia de sesión. | • Minimiza drásticamente el impacto de un Access Token interceptado.<br>• Detecta robo de Refresh Token en tiempo real.<br>• **DPoP (RFC 9449)** o **mTLS (RFC 8705)** impiden usar un token robado desde otro dispositivo/cliente. | • Mayor número de llamadas de renovación al IdP.<br>• Requiere manejo cuidadoso de concurrencia en la app móvil al rotar tokens y soporte del IdP para rotación y DPoP/mTLS. |
| **Opción B:** Access Tokens de vida larga (horas/días) sin rotación de Refresh Tokens | Emitir JWTs válidos durante varias horas para reducir llamadas al IdP. | • Menor carga sobre el servidor de autorización y lógica cliente más simple. | • **Inaceptable en banca:** un token robado sigue siendo válido hasta expirar (los JWT *stateless* no se revocan trivialmente sin listas de revocación que anulan su ventaja). |

- **Decisión (ADR-04c):** Emitir **Access Tokens de vida corta (5 a 10 minutos)** firmados asimétricamente (RS256/ES256) y **Refresh Tokens con rotación automática y detección de reutilización** (RFC 9700 / OAuth 2.1). En móvil, los tokens se almacenan exclusivamente en **iOS Keychain** y **Android Keystore** (respaldado por hardware/Secure Enclave); en la SPA, se mantienen en el servidor BFF (respaldado por Redis cifrado). Como capa de endurecimiento recomendada para banca, se habilitan **tokens con sender-constraint** mediante **DPoP (RFC 9449)** para clientes móviles/BFF y **mTLS (RFC 8705)** entre BFF/microservicios y el IdP.
- **Justificación teórica:** **RFC 9700** y **OAuth 2.1 draft** exigen que los Refresh Tokens en clientes públicos sean rotativos con detección de reutilización o vinculados al remitente (*sender-constrained*). Complementar con **DPoP (RFC 9449)** o **mTLS (RFC 8705)** neutraliza la reutilización de tokens filtrados fuera del cliente legítimo.

## ADR-04d: Identidad con OIDC y Step-Up Authentication para Transacciones

| Opción | Descripción | Ventajas (Pros) | Desventajas (Contras) |
| :--- | :--- | :--- | :--- |
| **Opción A:** **OIDC Core 1.0** + **Step-Up Authentication** por transacción sensible | Usar OIDC (ID Token + UserInfo) para identidad y exigir elevación de autenticación (`acr_values` / verificación de claims `acr` y `amr`) con MFA/OTP/biometría fuerte ante transferencias o cambios críticos. | • Equilibra usabilidad (consultas rápidas) y máxima seguridad en movimientos de dinero.<br>• Protege contra secuestro de sesión activa (*session hijacking*).<br>• Cumple prácticas de autenticación fuerte de cliente (SCA) y normativa bancaria. | • Requiere coordinación entre el servicio de transferencias, APIM y el IdP para validar `acr` y vigencia de autenticación (`auth_time`). |
| **Opción B:** MFA únicamente en el inicio de sesión (*login*) | Solicitar segundo factor solo al entrar a la app/web; todas las operaciones posteriores usan la misma sesión. | • Menor fricción para el usuario en transferencias repetitivas.<br>• Implementación más sencilla. | • Si la sesión es comprometida o el dispositivo queda desbloqueado, un atacante puede ejecutar transferencias sin nuevo desafío criptográfico o biométrico. |

- **Decisión (ADR-04d):** Adoptar **OpenID Connect (OIDC) Core 1.0** sobre OAuth 2.0 para la capa de identidad (ID Token para perfil mínimo de sesión y endpoint `UserInfo` cuando corresponda) e implementar **Step-Up Authentication dinámico por transacción**. Las operaciones de lectura requieren un nivel base (`acr` nivel 1), mientras que transferencias interbancarias, pagos sobre umbral o registro de nuevos beneficiarios exigen un `acr` elevado con validación reciente (`max_age`) mediante segundo factor (biometría vinculada al dispositivo, OTP dinámico o firma transaccional).
- **Justificación teórica:** **OIDC Core 1.0** estandariza los claims `acr` (*Authentication Context Class Reference*), `amr` (*Authentication Methods References*) y `auth_time`, permitiendo a los servidores de recursos verificar el nivel de aseguramiento real de la autenticación según el riesgo de cada operación financiera.

## Consecuencias, Riesgos y Mitigación (ADR-04)
- **Dependencia de capacidades del producto OAuth corporativo existente:**  
  *Mitigación:* validar desde la fase de descubrimiento soporte nativo para PKCE, rotación de Refresh Tokens, `acr_values` y DPoP; si el producto actual no soporta DPoP inicialmente, habilitarlo en fase 2 manteniendo BFF + tokens cortos + mTLS desde el día uno.
- **Condiciones de carrera en rotación de Refresh Tokens (múltiples peticiones simultáneas en Flutter):**  
  *Mitigación:* serializar las solicitudes de renovación mediante un interceptor único con *lock/mutex* en el cliente HTTP de Flutter y configurar una ventana de gracia mínima controlada si el IdP lo soporta.

---
