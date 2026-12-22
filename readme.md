# CAROL - Comprehensive Assessment & Reporting for Operational Learning 🛠️


[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)

CAROL (Comprehensive Assessment & Reporting for Operational Learning) es una plataforma avanzada de evaluación técnica diseñada específicamente para la industria del moldeo por inyección. Permite a las empresas diagnosticar con precisión el nivel de competencia de su personal operativo e ingeniería a través de assessments técnicos divididos por sectores de conocimiento.

## 🎯 ¿Qué significa CAROL?

El nombre representa los pilares fundamentales del proyecto:

- **Comprehensive (Integral)**: Evaluación total de 360°.
- **Assessment (Evaluación)**: Medición técnica rigurosa.
- **Reporting (Reporteo)**: Análisis de datos para la toma de decisiones.
- **Operational (Operativo)**: Enfocado en la realidad de la planta.
- **Learning (Aprendizaje)**: Orientado al crecimiento y capacitación constante.

## 🚀 Características Principales

- **Evaluación Multinivel**: Tres niveles de complejidad (Básico, Intermedio, Avanzado) adaptados a diferentes perfiles de puesto.
- **Análisis Sectorial**: Evaluación detallada en sectores clave del proceso de inyección.
- **Experiencia Personalizada**: Flujo de encuesta basado en el ID del empleado y la empresa (Multi-tenant).
- **Dashboards Interactivos**: Visualización de resultados en tiempo real mediante Square UI.
- **Seguimiento a Largo Plazo**: Monitoreo del crecimiento técnico en periodos de 6 a 12 meses.

## 📚 Módulos de Evaluación

Los assessments están disponibles en los siguientes niveles:

### Nivel Básico
- **Público Objetivo**: Operadores de piso y personal de nuevo ingreso.
- **Duración**: Aproximadamente 42 minutos.
- **Preguntas**: 58 preguntas prácticas y teóricas.
- **Enfoque**: Conocimientos fundamentales de seguridad, operación de máquinas, identificación de defectos y procedimientos básicos.
- **Encuesta de Prueba**: [Acceder a la evaluación](https://feedback.soul23.cloud/s/cmkmsz9z8000dp201ozdoprxq)
- **Documento Detallado**: [Ver preguntas completas](questions/markdown/Basic_assesment.md)

### Nivel Intermedio
- **Público Objetivo**: Técnicos de procesos y ajustadores con experiencia.
- **Duración**: Aproximadamente 45 minutos.
- **Preguntas**: 61 preguntas avanzadas.
- **Enfoque**: Diagnóstico de fallas, ajuste de parámetros de proceso, eficiencia operativa y resolución de problemas técnicos.
- **Encuesta de Prueba**: [Acceder a la evaluación](https://feedback.soul23.cloud/s/cmkmszaz1000ep20178nzwcyd)
- **Documento Detallado**: [Ver preguntas completas](questions/markdown/Medium_assesment.md)

### Nivel Avanzado
- **Público Objetivo**: Ingenieros de procesos y gerentes técnicos.
- **Duración**: Aproximadamente 32 minutos.
- **Preguntas**: 44 preguntas especializadas.
- **Enfoque**: Optimización de procesos, reología avanzada, defectos complejos, diseño de moldes y análisis estadístico de calidad.
- **Encuesta de Prueba**: [Acceder a la evaluación](https://feedback.soul23.cloud/s/cmkmszbs1000fp2014xg03qbe)
- **Documento Detallado**: [Ver preguntas completas](questions/markdown/Advanced_assesment.md)

### Nivel Funnel (Registro)
- **Propósito**: Captura de datos iniciales del empleado para personalización.
- **Duración**: 2-3 minutos.
- **Preguntas**: Información básica (nombre, ID, departamento, puesto, experiencia).
- **Encuesta de Prueba**: [Acceder al registro](https://feedback.soul23.cloud/s/cmkmsz982000cp201l0boo1ek)

## 🧠 Áreas Técnicas a Evaluar

El assessment analiza el desempeño en los siguientes sectores críticos del moldeo:

- **Seguridad y Operación**: Normativas de seguridad en máquina y procedimientos de arranque/paro.
- **Materiales Poliméricos**: Clasificación, secado, reología y comportamiento de los plásticos.
- **Moldes y Mecánica**: Anatomía del molde, sistemas de enfriamiento y mecanismos de expulsión.
- **Parámetros de Proceso**: Presiones, tiempos, temperaturas y perfiles de velocidad.
- **Hidráulica y Eléctrica**: Funcionamiento interno de la unidad de inyección y cierre.
- **Sistemas Periféricos**: Operación de robots, secadores, thermoladores y molinos.
- **Calidad y Defectología**: Identificación de defectos comunes y sus causas.
- **Eficiencia y Productividad**: OEE, SMED, tiempos de ciclo y métricas operativas.

## 🔧 Sistema Evaluador (n8n Workflow)

CAROL utiliza un sistema automatizado de evaluación construido con workflows de n8n que procesa las respuestas de las encuestas en tiempo real. El evaluador funciona de la siguiente manera:

- **Recepción de Datos**: Recibe respuestas de encuestas vía webhooks desde Formbricks inmediatamente después de que un empleado completa la evaluación.
- **Enrutamiento Automático**: Identifica el nivel de la encuesta (L0/L1/L2/L3) basado en el título y dirige los datos al flujo correspondiente.
- **Extracción de Información**: Procesa los datos incluyendo tiempos de respuesta, respuestas a preguntas y metadatos del empleado.
- **Almacenamiento Inmediato**: Guarda automáticamente los resultados en hojas de cálculo de Google Sheets, generando reportes en tiempo real sin intervención manual.
- **Seguridad Multi-tenant**: Soporta múltiples empresas con aislamiento de datos y encriptación.

Los resultados se generan y almacenan de forma inmediata, permitiendo análisis instantáneos del desempeño técnico.

## 🗺️ Roadmap

- **Corto Plazo**: Mejora del evaluador con análisis avanzados y reportes personalizados.
- **Mediano Plazo**: Desarrollo de un servidor dedicado para el despliegue de encuestas y generación automática de reportes usando los datos almacenados en Google Sheets. El servidor permitirá desplegar encuestas vía API/interfaz web, integrarse con Formbricks, y generar reportes dinámicos (PDFs, dashboards interactivos).