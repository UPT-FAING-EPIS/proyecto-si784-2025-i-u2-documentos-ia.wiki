
# 🧠 GDI-IA · Generador de Documentación Inteligente

## Índice
- [Descripción General](#descripción-general)
- [Características del Producto](#características-del-producto)
- [Versiones Finales](#versiones-finales)
- [Arquitectura del Sistema](#arquitectura-del-sistema)
- [Tecnologías Utilizadas](#tecnologías-utilizadas)
- [Modelo de Datos](#modelo-de-datos)

---

## 📘 Descripción General
GDI-IA es una plataforma web que automatiza la creación de documentación técnica para proyectos de software, empleando inteligencia artificial. Mediante formularios interactivos y asistentes IA, los usuarios generan documentación personalizada, incluyendo diagramas UML y elementos visuales.

La herramienta es ideal para equipos de desarrollo, docentes, analistas de sistemas y estudiantes de ingeniería de software.

---

## 🧩 Características del Producto

### 🔧 Funcionalidades Principales
- 🔐 Sistema de autenticación de usuarios: Registro e inicio de sesión seguros.
- 🧾 Formularios interactivos: Captura de datos detallados del proyecto.
- 🧱 Selección de plantillas: Plantillas para diferentes tipos de documentación.
- 🤖 Generación asistida por IA: Basado en APIs como ChatGPT y Gemini.
- 🗂️ Almacenamiento de documentos generados.
- 📥 Exportación de documentación a PDF.
- 🧠 Generación de diagramas UML con PlantUML y Mermaid.
- 🌐 Soporte multilenguaje.
- 🔔 Notificaciones de generación.
- ☁️ Integración con servidor FTP para almacenamiento.

### ⭐ Beneficios Clave
- Ahorro de tiempo y esfuerzo en documentación.
- Documentación profesional, clara y precisa.
- Accesible para todos los niveles técnicos.
- Adaptabilidad a múltiples tipos de proyectos.

---

## 🗓️ Versiones Finales

### ✅ Versión 3.5 - Refinamiento (Agosto 2025)
- Soporte multilenguaje.
- Ampliación de plantillas.
- Mejoras UX y rendimiento.

### ✅ Versión 3.0 - Sistema Completo (Julio 2025)
- Exportación a PDF.
- Servidor FTP.
- Notificaciones de generación.
- Optimización de prompts.

### ✅ Versión 2.5 - Diagramas Avanzados (Julio 2025)
- Integración con PlantUML y Mermaid.
- UML: Clases, secuencia, componentes.
- Mejoras UI y feedback de usuarios.

### ✅ Versión 2.0 - Integración IA (Junio 2025)
- Conexión a APIs de IA.
- Generación en Markdown.
- Preguntas inteligentes.

### ✅ Versión 1.5 - Gestión de Proyectos (Mayo 2025)
- Creación y edición de proyectos.
- Panel de usuario.
- Primeras plantillas.

### ✅ Versión 1.0 - Base del Sistema (Abril 2025)
- Autenticación de usuarios.
- Interfaz inicial.
- Base de datos.

---

## 🧱 Arquitectura del Sistema

### 🎨 Frontend
- HTML5, CSS3, JavaScript.
- Interfaz responsiva.
- Formularios dinámicos.

### ⚙️ Backend
- PHP para lógica del servidor.
- Integración con APIs IA (ChatGPT, Gemini).
- Generación y almacenamiento de archivos.

### 💾 Almacenamiento
- MySQL: usuarios, proyectos, plantillas, respuestas.
- FTP: documentación generada.

---

## 🧪 Tecnologías Utilizadas
- **Lenguajes:** PHP, JavaScript, HTML, CSS.
- **Base de Datos:** MySQL.
- **IA APIs:** ChatGPT, Gemini, DeepSeek.
- **Diagramas:** PlantUML, Mermaid.
- **PDF:** FPDF (PHP).
- **Infraestructura:** Servidor FTP.

---

## 🗃️ Modelo de Datos

**Tablas principales:**
- `Usuarios`: Datos de los usuarios.
- `Proyectos`: Información técnica de los proyectos.
- `Plantillas`: Tipos de documentos disponibles.
- `Documentos`: Historial de documentación generada.
- `PreguntasIA`: Preguntas generadas por la IA.
- `RespuestasUsuario`: Respuestas a preguntas IA.
- `FeedbackUsuarios`: Opiniones y calificaciones.

---

_Última actualización: 13 de junio de 2025_.
