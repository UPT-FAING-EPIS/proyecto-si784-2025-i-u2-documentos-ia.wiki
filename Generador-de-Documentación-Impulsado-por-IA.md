# Wiki del Proyecto GDI-IA: Generador de Documentación Impulsado por IA
## Índice
1. Descripción General
2. Características del Producto
3. Versiones Planificadas
4. Arquitectura del Sistema
5. Tecnologías Utilizadas
6. Modelo de Datos
## Descripción General
GDI-IA es una herramienta web diseñada para facilitar la creación de documentación técnica para proyectos de software mediante el uso de inteligencia artificial. El sistema permite a los usuarios de diferentes roles en la industria tecnológica generar documentación de alta calidad sin necesidad de conocimientos avanzados, ahorrando tiempo y esfuerzo en el proceso.

La plataforma utiliza formularios intuitivos para recopilar información sobre los proyectos y, a través de modelos de IA, genera documentación personalizada que incluye diagramas UML y otros elementos visuales necesarios para una documentación completa.

## Características del Producto
### Funcionalidades Principales
- Sistema de autenticación de usuarios : Registro e inicio de sesión seguros
- Formularios interactivos : Captura de información detallada sobre los proyectos
- Selección de plantillas : Diferentes tipos de documentación predefinidos
- Generación de documentación asistida por IA : Creación automática de documentos basados en la información proporcionada
- Generación de diagramas UML : Creación de representaciones visuales del proyecto
- Almacenamiento de documentos : Sistema de guardado y recuperación de documentación generada
- Exportación a PDF : Conversión de documentos a formato descargable
### Beneficios Clave
- Ahorro significativo de tiempo en la creación de documentación
- Documentación consistente y de alta calidad
- Accesible para usuarios con diferentes niveles de conocimiento técnico
- Adaptable a diversos tipos de proyectos y tecnologías
- Interfaz intuitiva y fácil de usar
## Versiones Planificadas
### Versión 1.0 - Sistema Base (Abril 2025)
- Características principales :
  - Sistema de registro e inicio de sesión de usuarios
  - Interfaz básica de usuario
  - Estructura de base de datos fundamental
  - Configuración de seguridad básica
- Fecha de liberación : 26 de abril de 2025
### Versión 1.5 - Creación de Proyectos (Mayo 2025)
- Características principales :
  - Formularios para la creación y gestión de proyectos
  - Almacenamiento de información básica de proyectos
  - Panel de control de usuario
  - Primeras plantillas de documentación
- Fecha de liberación : 20 de Mayo de 2025
### Versión 2.0 - Integración con IA (Junio 2025)
- Características principales :
  - Integración con APIs de IA (ChatGPT, Gemini, DeepSeek)
  - Sistema de preguntas y respuestas para obtener información detallada
  - Generación de documentación en formato Markdown
  - Primeras capacidades de generación de diagramas UML
- Fecha de liberación : 30 de Junio de 2025
### Versión 2.5 - Mejoras en Diagramas (Julio 2025)
- Características principales :
  - Integración completa con PlantUML y Mermaid
  - Generación avanzada de diagramas UML (clases, secuencia, componentes)
  - Mejoras en la interfaz de usuario
  - Sistema de feedback para documentos generados
- Fecha de liberación : 15 de Julio de 2025
### Versión 3.0 - Sistema Completo (Julio 2025)
- Características principales :
  - Exportación a PDF
  - Implementación del servidor FTP para almacenamiento
  - Sistema de notificaciones para documentos generados
  - Mejoras en la calidad de la documentación generada
  - Optimización de prompts para la IA
- Fecha de liberación : 28 de Julio de 2025
### Versión 3.5 - Refinamiento (Agosto 2025)
- Características principales :
  - Soporte para múltiples idiomas
  - Mejoras en la experiencia de usuario
  - Optimización de rendimiento
  - Ampliación de tipos de documentación disponibles
- Fecha de liberación : 30 de Agosto de 2026
## Arquitectura del Sistema
### Frontend
- HTML5, CSS3 para la estructura y diseño de la interfaz
- JavaScript para interactividad en el lado del cliente
- Diseño responsivo para adaptarse a diferentes dispositivos
### Backend
- PHP para la lógica del servidor
- Integración con APIs externas para IA y generación de diagramas
- Sistema de gestión de archivos para documentación generada
### Almacenamiento
- Base de datos MySQL para información de usuarios y proyectos
- Servidor FTP para almacenamiento de documentos generados
## Tecnologías Utilizadas
- Lenguajes de programación : PHP, JavaScript, HTML, CSS
- Base de datos : MySQL
- APIs de IA : ChatGPT, Gemini, DeepSeek
- Generación de diagramas : PlantUML, Mermaid
- Exportación de documentos : FPDF (librería PHP para generación de PDFs)
- Almacenamiento : Servidor FTP
## Modelo de Datos
El sistema utiliza una base de datos relacional con las siguientes tablas principales:

### Usuarios
Almacena información de los usuarios registrados en el sistema.

### Plantillas
Contiene las diferentes plantillas de documentación disponibles.

### Proyectos
Almacena la información de los proyectos creados por los usuarios, incluyendo detalles técnicos.

### Documentos
Registra los documentos generados, su formato y ubicación.

### PreguntasIA
Almacena las preguntas generadas por la IA para obtener más información sobre los proyectos.

### RespuestasUsuario
Guarda las respuestas proporcionadas por los usuarios a las preguntas de la IA.

### FeedbackUsuarios
Registra los comentarios y calificaciones de los usuarios sobre los documentos generados.

Esta wiki se actualizará periódicamente a medida que el proyecto avance y se implementen nuevas características.