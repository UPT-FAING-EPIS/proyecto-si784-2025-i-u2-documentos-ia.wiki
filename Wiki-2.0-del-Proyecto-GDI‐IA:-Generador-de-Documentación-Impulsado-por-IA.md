## Índice
- [Descripción General](#descripción-general)  
- [Características del Producto](#características-del-producto)  
- [Versiones Finales](#versiones-finales)  
- [Arquitectura del Sistema](#arquitectura-del-sistema)  
- [Tecnologías Utilizadas](#tecnologías-utilizadas)  
- [Modelo de Datos](#modelo-de-datos)  
- [Notas Finales](#notas-finales)  

---

## Descripción General

**GDI-IA** es una herramienta web avanzada que facilita la generación automática de documentación técnica para proyectos de software, utilizando inteligencia artificial. Está diseñada para agilizar el proceso documental sin requerir conocimientos técnicos avanzados por parte del usuario.

Con una interfaz intuitiva, formularios interactivos, integración con modelos de lenguaje IA y motores de diagramado, el sistema permite crear documentación estructurada, visual y exportable con alta eficiencia.

---

## Características del Producto

### Funcionalidades Finales

- ✅ **Autenticación de usuarios** (registro seguro, inicio de sesión)
- ✅ **Gestión de proyectos** con formularios guiados
- ✅ **Selección de plantillas** personalizadas según tipo de documentación
- ✅ **Generación automática de documentación** con soporte Markdown y PDF
- ✅ **Generación de diagramas UML** (Clases, Secuencia, Componentes) mediante PlantUML/Mermaid
- ✅ **Interfaz de edición y vista previa de documentos**
- ✅ **Exportación y descarga en formato PDF**
- ✅ **Almacenamiento de proyectos y documentos** en servidor FTP
- ✅ **Soporte multilingüe** (español, inglés, portugués)
- ✅ **Sistema de notificaciones internas**
- ✅ **Sistema de feedback para mejora continua**

### Beneficios Clave

- Documentación técnica rápida, estructurada y profesional
- Reducción de errores humanos y tiempo invertido
- Facilita el trabajo colaborativo y mejora la trazabilidad
- Adaptado a distintos niveles técnicos y sectores de TI
- Compatibilidad con múltiples tipos de proyectos (web, móvil, escritorio, etc.)

---

## Versiones Finales

### 📌 Versión 3.5 – Refinamiento Final (Agosto 2025)
- Soporte completo para múltiples idiomas  
- Experiencia de usuario optimizada  
- Motor de prompts mejorado para IA  
- Ampliación de tipos de plantillas disponibles  
- Mejoras en accesibilidad y performance  

### 🔁 Versiones anteriores:
- **3.0 (Julio 2025)**: Sistema completo funcional (exportación PDF, notificaciones, almacenamiento en FTP)  
- **2.5 (Julio 2025)**: Diagramas avanzados con PlantUML/Mermaid  
- **2.0 (Junio 2025)**: Integración con APIs de IA y generación inicial de documentación  
- **1.5 (Mayo 2025)**: Creación y gestión de proyectos, plantillas iniciales  
- **1.0 (Abril 2025)**: Sistema base con autenticación, estructura inicial  

---

## Arquitectura del Sistema

### Frontend

- HTML5, CSS3 (diseño y estructura)
- JavaScript (dinamismo e interactividad)
- Diseño responsivo adaptable a móviles/tablets
- Vista previa de documentos con Markdown renderizado

### Backend

- PHP (lógica de servidor)
- Integración con APIs de IA (ChatGPT, Gemini, DeepSeek)
- Generación y almacenamiento automático de documentos
- Módulo de exportación PDF (con FPDF)
- Gestión de archivos y servidor FTP para backup

### Base de Datos

- MySQL (estructura relacional para usuarios, proyectos y documentos)
- Control de versiones de documentos y trazabilidad

---

## Tecnologías Utilizadas

| Componente              | Tecnología                                |
|------------------------|--------------------------------------------|
| Lenguaje Backend       | PHP                                        |
| Lenguaje Frontend      | JavaScript, HTML5, CSS3                    |
| Base de Datos          | MySQL                                      |
| Generación IA          | ChatGPT (OpenAI), Gemini, DeepSeek        |
| Diagramas UML          | PlantUML, Mermaid                          |
| Exportación de PDF     | FPDF (PHP library)                         |
| Almacenamiento         | Servidor FTP                               |
| Render Markdown        | Marked.js / PHP Markdown parser           |

---

## Modelo de Datos

| Tabla             | Descripción                                                                            |
|------------------|----------------------------------------------------------------------------------------|
| **Usuarios**      | Datos de acceso, roles, preferencias de idioma                                         |
| **Proyectos**     | Información técnica de los proyectos creados                                           |
| **Plantillas**    | Estructura y tipo de documentación (Requisitos, Manual Técnico, API Docs, etc.)       |
| **Documentos**    | Documentos generados con vínculo a proyectos, formato, y fecha                        |
| **PreguntasIA**   | Preguntas dinámicas generadas por la IA para completar documentación                  |
| **RespuestasUsuario** | Respuestas que complementan la generación IA con detalles personalizados         |
| **FeedbackUsuarios** | Calificaciones y comentarios de usuarios sobre la calidad del documento generado  |

---

## Notas Finales

- La plataforma se encuentra en etapa estable y lista para despliegue en entornos productivos.
- Las actualizaciones futuras incluirán una API pública para integración con otras plataformas de gestión de proyectos.
- Esta wiki se actualizará conforme se implementen nuevas características o mejoras sustanciales.
