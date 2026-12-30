<!-- Registro de Decisión Arquitectónica — Banca por Internet de la entidad BP -->
**Estado:** Aceptado  |  **Fecha:** Diciembre 2026  |  **Autor:** Nabil Galarza López

# ADR-06: Selección de Framework para la Aplicación Web (SPA)

## Contexto
El canal de banca por internet requiere una aplicación web de página única (SPA) rápida, accesible (WCAG 2.1 AA), fácil de mantener por múltiples células de desarrollo y capaz de integrarse de forma segura con el patrón **BFF (*Token Handler*)** definido en **ADR-04a**. Se requiere evaluar al menos dos alternativas líderes del mercado.

## Opciones Evaluadas

| Opción | Descripción | Ventajas (Pros) | Desventajas (Contras) |
| :--- | :--- | :--- | :--- |
| **Opción A:** React (con TypeScript y Vite/Next.js SPA) | Biblioteca declarativa basada en componentes con ecosistema modular para enrutamiento, estado y pruebas. | • Ecosistema y comunidad más amplios del mercado; alta disponibilidad de talento en Ecuador y Latinoamérica.<br>• Gran flexibilidad para sistemas de diseño corporativos (Design Systems bancarios) y excelente rendimiento.<br>• Integración fluida con el patrón BFF y librerías maduras de accesibilidad, pruebas (Vitest/Playwright) y seguridad CSP. | • Al ser una biblioteca y no un framework opinado, exige definir estándares internos de arquitectura (estado, estructura de carpetas, validación) para evitar heterogeneidad. |
| **Opción B:** Angular | Framework completo y altamente opinado desarrollado por Google, basado en TypeScript, con inyección de dependencias y RxJS integrados. | • Estructura estandarizada de fábrica, útil en organizaciones grandes con gobernanza estricta.<br>• Incluye enrutador, formularios reactivos y cliente HTTP oficiales. | • Curva de aprendizaje más pronunciada (RxJS, decoradores, arquitectura propia).<br>• Tamaño inicial de *bundle* históricamente mayor y migraciones entre versiones mayores con mayor esfuerzo operativo. |
| **Opción C:** Vue.js | Framework progresivo basado en plantillas reactivas y Composition API con TypeScript. | • Curva de aprendizaje baja y excelente productividad para equipos pequeños/medianos.<br>• Buen rendimiento y documentación clara. | • Menor adopción empresarial en el sector bancario regional frente a React/Angular y menor disponibilidad de perfiles sénior especializados en seguridad frontend bancaria. |

## Decisión
Adoptar **React con TypeScript** como tecnología base para la SPA de banca por internet, gobernada mediante un *Design System* interno del banco, manejo de estado servidor con **TanStack Query** (desacoplado de estado local UI), validación estricta de formularios y comunicación exclusivamente con el **BFF Web** bajo políticas estrictas de **Content Security Policy (CSP)** y **Subresource Integrity (SRI)**.

## Justificación Teórica
- **Arquitectura Basada en Componentes y Separación de Responsabilidades:** React favorece componentes puros, reutilizables y testeables, facilitando la evolución hacia *micro-frontends* si el banco decide escalar múltiples dominios (cuentas, tarjetas, inversiones) en células independientes.
- **Compatibilidad con BFF y OWASP ASVS:** React escapa por defecto el contenido renderizado en JSX (reduciendo la superficie de XSS reflejado/almacenado), lo que, sumado a la ausencia de tokens en el navegador (ADR-04a), fortalece la postura de seguridad web.

## Consecuencias, Riesgos y Mitigación
- **Riesgo de fragmentación arquitectónica por la flexibilidad de React:**  
  *Mitigación:* establecer una plantilla corporativa (*starter kit*), reglas de linting/estándares (ESLint, TypeScript estricto), auditoría automatizada de dependencias (Dependabot/SCA) y catálogo centralizado de componentes UI.

---
