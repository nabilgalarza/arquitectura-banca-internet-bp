<!-- Registro de Decisión Arquitectónica — Banca por Internet de la entidad BP -->
**Estado:** Aceptado  |  **Fecha:** Diciembre 2026  |  **Autor:** Nabil Galarza López

# ADR-07: Selección de Framework para la Aplicación Móvil Multiplataforma

## Contexto
El banco requiere una aplicación móvil para **iOS y Android** que soporte *onboarding* con reconocimiento facial, autenticación OAuth 2.0/OIDC con navegador del sistema (ADR-04b), biometría local, consultas fluidas y transferencias seguras, optimizando el *time-to-market* y el costo de mantenimiento frente a mantener dos bases de código nativas separadas.

## Opciones Evaluadas

| Opción | Descripción | Ventajas (Pros) | Desventajas (Contras) |
| :--- | :--- | :--- | :--- |
| **Opción A:** Flutter (Dart, motor gráfico Impeller) | Framework multiplataforma compilado *Ahead-of-Time* (AOT) a código máquina nativo ARM con motor de renderizado propio. | • **Rendimiento consistente (60/120 fps)** sin puente JavaScript.<br>• **UI 100% uniforme** entre versiones de Android e iOS, ideal para identidad visual bancaria.<br>• **Seguridad reforzada:** compilación AOT a binario nativo + ofuscación oficial (`--obfuscate --split-debug-info`), dificultando ingeniería inversa frente a *bundles* JS.<br>• Plugins maduros (`local_auth`, `flutter_secure_storage`, `flutter_appauth`) y *MethodChannels* limpios para SDKs nativos de liveness/RASP. | • Lenguaje Dart requiere capacitación inicial si el equipo proviene únicamente de JavaScript.<br>• Tamaño de binario ligeramente superior al nativo puro (aunque manejable en dispositivos actuales). |
| **Opción B:** React Native (TypeScript/JS, New Architecture JSI/Fabric) | Framework multiplataforma que ejecuta lógica en JavaScript/TypeScript renderizando componentes nativos del SO. | • Reutilización de conocimientos (TypeScript/React) con el equipo de la SPA.<br>• Amplio ecosistema comunitario y acceso a componentes nativos del sistema operativo. | • Mayor dependencia de librerías de terceros para mantener paridad visual entre iOS y Android.<br>• El código JS/Hermes requiere herramientas adicionales de endurecimiento/ofuscación comercial para equiparar la resistencia a análisis estático.<br>• Actualizaciones mayores de dependencias nativas suelen introducir fricción de mantenimiento. |

## Decisión
Adoptar **Flutter** para la aplicación móvil multiplataforma de banca digital (iOS y Android), aplicando compilación *release* con ofuscación de símbolos, almacenamiento exclusivo de secretos en **Keychain / Keystore** (`flutter_secure_storage`), autenticación **AppAuth** (`flutter_appauth`), biometría nativa (`local_auth`) y puentes nativos (*Platform Channels*) para integrar los SDKs certificados de verificación facial, **RASP** y **App Attestation**.

## Justificación Teórica
- **Consistencia y Seguridad Móvil (OWASP MASVS):** al compilar a código máquina nativo y prescindir de *WebViews* y puentes JS dinámicos, Flutter reduce la superficie de inspección en tiempo de ejecución y simplifica el cumplimiento de controles de resiliencia de **OWASP MASVS**.
- **Eficiencia Operativa Multiplataforma:** una sola base de código compartida para lógica de presentación y negocio cliente reduce costos de desarrollo, pruebas automatizadas y paridad de funcionalidades entre Android e iOS.

## Consecuencias, Riesgos y Mitigación
- **Integración de SDKs nativos de terceros (liveness biométrico, RASP) que solo publican librerías Kotlin/Swift:**  
  *Mitigación:* encapsular cada SDK nativo detrás de un *plugin* interno de Flutter vía *MethodChannels*, versionado y probado en CI/CD sobre dispositivos reales/emuladores de ambos sistemas operativos.

---
