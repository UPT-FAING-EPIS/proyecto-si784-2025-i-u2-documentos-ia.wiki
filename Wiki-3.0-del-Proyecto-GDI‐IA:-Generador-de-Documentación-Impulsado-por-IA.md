## Índice
- [Descripción General](#descripción-general)  
- [Características del Producto](#características-del-producto)  
- [Versiones Finales](#versiones-finales)  
- [Futuras Implementaciones Integradas](#futuras-implementaciones-integradas)  
- [Arquitectura del Sistema](#arquitectura-del-sistema)  
- [Tecnologías Utilizadas](#tecnologías-utilizadas)  
- [Modelo de Datos](#modelo-de-datos)  
- [Notas Finales](#notas-finales)  

---

## Descripción General

**GDI-IA** es una plataforma web inteligente que transforma la forma en que los desarrolladores y equipos técnicos crean documentación para proyectos de software. Mediante la integración de inteligencia artificial, diagramas dinámicos y plantillas personalizables, permite generar documentación completa, precisa y profesional con mínima intervención manual.

La herramienta está pensada para ser modular, escalable y usable tanto por desarrolladores como por equipos de gestión y documentación técnica.

---

## Características del Producto

### Funcionalidades Clave

- 🔐 **Sistema de autenticación seguro**
- 📁 **Gestión de múltiples proyectos por usuario**
- 📄 **Generación automática de documentación** con IA (Markdown, HTML, PDF)
- 🧠 **Preguntas dinámicas impulsadas por IA**
- 🧩 **Plantillas adaptables** (manual técnico, API, requerimientos, etc.)
- 📊 **Diagramas UML generados automáticamente** con PlantUML y Mermaid
- 🌐 **Soporte multilingüe** (Español, Inglés, Portugués)
- 🔔 **Notificaciones internas** por cada documento generado
- ☁️ **Almacenamiento seguro en servidor FTP**
- 📤 **Exportación directa en PDF y Markdown**
- 💬 **Sistema de feedback para documentos**
- 📌 **Historial de versiones por documento**
- 🔌 **(Nuevo)** **API REST pública** para integración con herramientas externas
- 🎯 **(Nuevo)** **Asistente IA entrenado por rol de usuario (docente, desarrollador, gestor)**

---

## Versiones Finales

### 📌 Versión 4.0 – Extensión Inteligente (Septiembre 2025)
- Asistente de redacción IA por perfil de usuario
- API REST para integración externa
- Historial de versiones documentales
- Exportación automática por correo y FTP
- Validación de campos con reglas IA por tipo de plantilla

### 📌 Versión 3.5 – Refinamiento Final (Agosto 2025)
- Soporte multilingüe
- Optimización UX/UI
- Nuevas plantillas y tipos de documentación
- Motor de prompts mejorado

### 🔁 Versiones anteriores
- 3.0: Sistema funcional completo
- 2.5: Diagramas avanzados
- 2.0: IA + Markdown
- 1.5: Proyectos y plantillas
- 1.0: Base del sistema

---

## Futuras Implementaciones Integradas

Estas características ya han sido parcialmente desarrolladas o están en proceso de prueba para ser incorporadas de forma estable:

| Función Propuesta                  | Estado       | Descripción breve                                         |
|-----------------------------------|--------------|-----------------------------------------------------------|
| **API REST externa**              | ✅ Integrada | Permite a otras apps consumir la documentación generada  |
| **Asistente contextual IA**       | ✅ Integrada | Redacción guiada según rol del usuario                   |
| **Versionado de documentos**      | ✅ Parcial   | Guarda y compara cambios por fecha y versión             |
| **Validación inteligente**        | 🛠 En curso  | Reglas dinámicas de validación según tipo de documento   |
| **Panel administrativo avanzado** | 🛠 En curso  | Métricas, registros, control de errores                   |
| **Integración GitHub/GitLab**     | 🧪 Beta      | Publicación automática de docs a repositorios remotos     |

---

## Arquitectura del Sistema

### Frontend

- HTML5 + CSS3 (Tailwind opcional)
- JavaScript (con módulos modernos)
- Marked.js para renderizado Markdown
- Diseño responsivo adaptado a móviles
- Vista previa en tiempo real del documento generado

### Backend

- PHP 8 (modular, orientado a controladores)
- FPDF y DomPDF para generación de documentos
- APIs conectadas con IA (OpenAI, Gemini, DeepSeek)
- Middleware de control de roles
- Exportación vía FTP y email automático
- Control de versiones por archivo

### Base de Datos

- MySQL optimizada para relaciones entre usuarios, proyectos, plantillas y versiones
- Seguridad basada en hash y tokens únicos

---

## Tecnologías Utilizadas

| Área                  | Tecnología                                   |
|-----------------------|-----------------------------------------------|
| Backend               | PHP 8                                         |
| Frontend              | HTML5, CSS3, JavaScript                       |
| Base de Datos         | MySQL                                         |
| IA Generativa         | ChatGPT, Gemini, DeepSeek                     |
| Diagramas UML         | PlantUML, Mermaid                             |
| Exportación Documentos| FPDF, DomPDF                                  |
| Render Markdown       | Marked.js                                     |
| Almacenamiento        | FTP + Email                                   |
| Integraciones         | GitHub, GitLab (beta), API REST propia        |

---

## Modelo de Datos

| Tabla               | Función principal                                                                      |
|--------------------|-----------------------------------------------------------------------------------------|
| `usuarios`         | Datos de acceso, preferencias, idioma, rol                                              |
| `proyectos`        | Información técnica de proyectos creados                                                |
| `plantillas`       | Tipos de documentos disponibles                                                         |
| `documentos`       | Archivos generados (incluye versiones y formato)                                        |
| `preguntas_ia`     | Preguntas generadas por el sistema para completar datos técnicos                       |
| `respuestas_usuario` | Respuestas que alimentan al sistema IA para documentos personalizados                |
| `feedback_usuarios`| Comentarios sobre la calidad o errores en documentación                                |
| `historial_documentos` | Registro de versiones anteriores de un mismo documento                            |
| `api_keys`         | Claves para uso externo de la API pública                                               |

---

## Notas Finales

- **Licencia:** MIT  
- **Autoría:** Proyecto abierto liderado por desarrolladores independientes  
- **Futuro:** Plan de expansión con módulos para documentación legal, educativa y técnica integrada a IA

> 📫 ¿Quieres contribuir? Visita el repositorio y abre un issue o pull request.