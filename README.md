# Reporte de Auditoría de Seguridad: Frontend (ClawBot)

![Security Audit](https://img.shields.io/badge/Security-Audit-red.svg)

Este documento detalla las vulnerabilidades y debilidades de seguridad identificadas tras el análisis del código fuente HTML/JS de la página principal.

## 🛡️ Resumen de Hallazgos

Se han identificado puntos críticos relacionados con la ejecución de scripts de terceros, la falta de políticas de integridad y la exposición de metadatos de la infraestructura.

## 🔍 Detalle de Vulnerabilidades

### 1. Riesgo de Inyección de Scripts de Terceros (Supply Chain Attack)

**Descripción:**  
El sitio carga scripts externos desde dominios como `googletagmanager.com`, `trys.ai` y `pageview.app` sin mecanismos de restricción.

**Riesgo:**  
Si alguno de estos proveedores es comprometido, un atacante podría ejecutar código arbitrario en el navegador de los usuarios de ClawBot (robo de cookies, redirecciones maliciosas).

**Impacto:**  
Alto.

### 2. Ausencia de Subresource Integrity (SRI)

**Descripción:**  
Los archivos locales de Next.js (`/_next/static/chunks/...`) y los scripts externos no incluyen el atributo `integrity` (hash criptográfico).

**Riesgo:**  
Un atacante que realice un ataque de Man-in-the-Middle (MitM) o comprometa el CDN podría modificar los scripts en tránsito sin que el navegador lo detecte.

**Impacto:**  
Medio.

### 3. Exposición de Huella Digital (Fingerprinting)

**Descripción:**  
La estructura de los archivos estáticos y las clases de CSS revelan explícitamente el uso de Next.js, Tailwind CSS y Lucide Icons.

**Riesgo:**  
Facilita a un atacante la búsqueda de vulnerabilidades específicas conocidas (CVEs) para estas versiones de frameworks.

**Impacto:**  
Bajo (Informativo).

### 4. Manipulación de Estado vía LocalStorage (Potencial XSS Indirecto)

**Descripción:**  
El script de gestión de temas (light/dark) lee valores directamente de `localStorage.getItem("theme")` y los aplica como clases al elemento `<html>`.

**Riesgo:**  
Si existe una vulnerabilidad de XSS en cualquier otra parte del sitio, un atacante podría persistir un ataque manipulando este valor para inyectar clases o atributos maliciosos.

**Impacto:**  
Bajo/Medio.

## 🚀 Recomendaciones de Mitigación

### Implementar Content Security Policy (CSP)

Añadir una cabecera HTTP o una etiqueta `<meta>` que restrinja los dominios permitidos para ejecutar scripts.

```html
<meta http-equiv="Content-Security-Policy" content="default-src'self'; script-src 'self' https://googletagmanager.com...">
```

Usa el código con precaución.

### Habilitar SRI en Next.js

Configurar el archivo `next.config.js` para generar hashes de integridad automáticamente en cada build.

### Sanitización de Entradas en el Lado del Cliente

Asegurar que cualquier valor recuperado de `localStorage` sea validado contra una lista blanca (ej. solo permitir "light" o "dark") antes de procesarlo.

### Atributos de Seguridad en Enlaces

Asegurar que todos los enlaces externos (`target="_blank"`) incluyan `rel="noopener noreferrer"` para prevenir ataques de tabnabbing.

## 🛠 Herramientas Sugeridas para Pruebas

- **OWASP ZAP:** Para escaneo dinámico de vulnerabilidades.
- **Mozilla Observatory:** Para validar la fortaleza de las cabeceras de seguridad.
- **Lighthouse (Seguridad):** Para auditorías rápidas desde el navegador.

**Nota:** Este reporte se basa únicamente en el código HTML proporcionado. Se recomienda una auditoría del lado del servidor (Backend) y de las APIs de ClawBot para un diagnóstico completo.
