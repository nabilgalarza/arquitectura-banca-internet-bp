<!-- Registro de Decisión Arquitectónica — Banca por Internet de la entidad BP -->
**Estado:** Aceptado  |  **Fecha:** Diciembre 2026  |  **Autor:** Nabil Galarza López

# ADR-08: Onboarding Móvil con Reconocimiento Facial y Acceso Posterior

## Contexto
El requerimiento exige un **onboarding móvil con reconocimiento facial**, seguido de accesos posteriores mediante **usuario y clave, huella u otro factor**. En banca digital, el *onboarding* remoto es uno de los vectores de fraude más atacados (suplantación con fotos, videos, máscaras 3D, *deepfakes* e inyección de cámara virtual). La solución debe integrar controles biométricos certificados, validación contra identidad oficial y endurecimiento del dispositivo móvil.

## Opciones Evaluadas — Motor de Reconocimiento Facial y Liveness

| Opción | Descripción | Ventajas (Pros) | Desventajas (Contras) |
| :--- | :--- | :--- | :--- |
| **Opción A:** Proveedor especializado de Verificación de Identidad (IDV) certificado **ISO/IEC 30107-3** (p.ej. **FacePhi**, **Jumio**, **Onfido/Entrust**) | SDK móvil nativo + API SaaS especializada en OCR documental, biometría facial y detección de prueba de vida (*liveness* pasivo/activo) certificada contra ataques de presentación (PAD Nivel 1/2) e inyección. | • **Certificación formal ISO/IEC 30107-3** auditada por laboratorios independientes (p.ej. iBeta).<br>• Incluye detección anti-inyección de cámara, lectura OCR/MRZ de cédula ecuatoriana y *telemetry* de fraude.<br>• Reducción drástica de *time-to-market* y responsabilidad especializada ante nuevas técnicas de *deepfake*. | • Costo recurrente por verificación (*per-onboarding*) o licencia anual.<br>• Dependencia de proveedor externo (mitigable con adaptador desacoplado). |
| **Opción B:** Solución construida *in-house* sobre **Azure AI Face** / AWS Rekognition | Desarrollo interno de captura documental, comparación facial y validaciones sobre APIs genéricas de visión en la nube. | • Control total del flujo y menor costo unitario por llamada de API.<br>• Permanencia íntegra de los datos dentro de la suscripción Azure del banco. | • **Alto riesgo de fraude y esfuerzo elevado:** construir y mantener anti-spoofing, detección de inyección de video y OCR documental bancario requiere especialización continua.<br>• Mayor tiempo de salida a producción y carga regulatoria/auditoría recae 100% en el banco. |

## Sub-evaluación — Enrolamiento de Dispositivo y Biometría para Accesos Posteriores

| Opción | Descripción | Ventajas (Pros) | Desventajas (Contras) |
| :--- | :--- | :--- | :--- |
| **Opción 1:** Biometría local (Face ID / Touch ID / BiometricPrompt) que desbloquea clave/Refresh Token en Keychain/Keystore | El usuario autentica una vez con usuario/clave tras el *onboarding*; el enclave seguro protege el acceso al Refresh Token rotativo (ADR-04c) exigiendo desbloqueo biométrico local. | • Adopción inmediata en el 100% de dispositivos actuales.<br>• Menor complejidad de integración con el producto OAuth corporativo existente. | • Depende de la vinculación criptográfica adicional del dispositivo para resistir clonación si no se combina con *device binding* y DPoP. |
| **Opción 2:** **Passkeys / FIDO2 (WebAuthn)** | Par de claves asimétricas generado en el hardware seguro del dispositivo; la biometría local autoriza la firma de un desafío criptográfico enviado por el IdP. | • **Resistente a phishing** por diseño; ninguna credencial ni token reutilizable viaja por la red.<br>• Estándar moderno de autenticación fuerte sin contraseñas. | • Requiere soporte explícito de FIDO2/WebAuthn en el producto de identidad corporativo y política clara de recuperación ante cambio de teléfono. |

## Decisión
1. **Motor de Onboarding:** adoptar un **proveedor IDV especializado con certificación ISO/IEC 30107-3** (p.ej. **FacePhi** — ampliamente probado en banca latinoamericana —, **Jumio** u **Onfido**), integrado mediante un microservicio adaptador (*Anti-Corruption Layer*) para evitar *vendor lock-in*.
2. **Flujo de Onboarding End-to-End:**
   1. Captura de cédula de identidad ecuatoriana (anverso/reverso + OCR/validación de seguridad documental).
   2. Captura de *selfie* con **prueba de vida (*liveness*)** certificada ISO/IEC 30107-3 y verificación anti-inyección de cámara.
   3. Comparación biométrica (1:1 contra foto del documento) y **validación contra el Registro Civil del Ecuador** *(declarado como supuesto de integración)*, además de cruce con listas de control/antifraude.
   4. Alta o activación de la identidad digital del cliente en el **IdP corporativo** (OAuth 2.0/OIDC).
   5. **Enrolamiento criptográfico del dispositivo** y activación de biometría local.
3. **Acceso Posterior y Evolución:** el ingreso subsecuente soporta **usuario y clave + segundo factor** (huella/Face ID o OTP), implementando en Fase 1 **biometría local desbloqueando clave/Refresh Token rotativo en Keychain/Keystore con vinculación de dispositivo**, y preparando la hoja de ruta hacia **Passkeys / FIDO2** conforme el IdP corporativo lo habilite.
4. **Robustez del Dispositivo Móvil:** incorporar herramientas estándar de industria: **App Attestation** (**Google Play Integrity API** en Android y **Apple App Attest** en iOS) para validar que las peticiones provienen de la app genuina no alterada, **RASP** (*Runtime Application Self-Protection*, p.ej. Promon/Guardsquare/Appdome) para detectar *root/jailbreak*, emuladores y *hooking*, y **antifraude de dispositivo** (*device fingerprinting* y telemetría de riesgo).

## Justificación Teórica
- **ISO/IEC 30107-3 (Biometric Presentation Attack Detection):** estándar internacional que acredita científicamente la resistencia del algoritmo de *liveness* frente a suplantación física y digital.
- **OWASP MASVS (Mobile Application Security Verification Standard):** recomienda explícitamente validación de integridad de la aplicación (*App Attestation*), protección en tiempo de ejecución (RASP) y uso del almacén respaldado por hardware para claves biométricas.

## Consecuencias, Riesgos y Mitigación
- **Privacidad de datos biométricos (categoría especial bajo LOPDP Ecuador):**  
  *Mitigación:* recabar consentimiento explícito e informado antes de la captura facial, transmitir plantillas cifradas, exigir al proveedor IDV no retener imágenes biométricas más allá de la verificación (o retención estrictamente auditada/anonimizada) y almacenar solo el resultado verificable y evidencia cifrada exigida por normativa.
- **Falsos rechazos en *onboarding* por iluminación o cámara de gama baja:**  
  *Mitigación:* guía interactiva de captura en el SDK y canal de contingencia (*fallback*) hacia validación asistida por video o agencia bancaria.

---
