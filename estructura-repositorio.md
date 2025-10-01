# Estructura de repositorio — Organización propuesta del módulo y áreas relacionadas

Resumen

Esta guía describe, a nivel textual y sin código, una estructura recomendada de carpetas y archivos para el módulo de Odoo del hackathon, así como las áreas relacionadas con IA, pruebas, dataset y documentación. El objetivo es facilitar orden, trazabilidad y ejecución rápida durante el evento.

Contenido

- Estructura general del repositorio
- Módulo Odoo: componentes y organización interna
- Carpeta de IA: reglas o modelos y su documentación
- Carpeta de pruebas (tests)
- Carpeta de datos (dataset mínimo)
- Documentación y trazabilidad
- Convenciones de nombres y versionado
- Flujo de trabajo recomendado
- Checklist de verificación de estructura
- Navegación

Estructura general del repositorio

- Raíz del repositorio del proyecto (código de implementación):
  - Carpeta del módulo Odoo principal para tickets (por ejemplo, una carpeta con nombre claro y conciso del módulo).
  - Carpeta para IA (lógica, reglas y documentación específica).
  - Carpeta para pruebas (tests) con casos unitarios y funcionales descritos a nivel conceptual.
  - Carpeta para datos del evento (dataset mínimo y ejemplos).
  - Carpeta de documentación adicional del proyecto, cuando aplique.
- Wiki del proyecto (este repositorio): contiene páginas de guía para el equipo y el jurado, enlazadas desde [Home.md](Home.md) y el resto de documentos.

Módulo Odoo: componentes y organización interna

Dentro de la carpeta del módulo:

- Archivo de metadatos (manifest) del módulo: describe nombre, descripción conceptual, dependencias y datos a cargar.
- Carpeta de modelos (models): definición conceptual del modelo support.ticket (campos, restricciones y reglas a alto nivel).
- Carpeta de vistas (views): descripciones de vistas de lista y formulario, menús y acciones.
- Carpeta de seguridad (security): reglas de acceso, grupos y permisos descritos a nivel conceptual.
- Carpeta de datos (data): datos iniciales necesarios para probar el flujo (si corresponde).
- Carpeta para wizards (opcional): si se definen asistentes conceptuales de interacción.
- Carpeta estática (static) con descripción e imágenes informativas (opcional).
- Carpeta de internacionalización (i18n) si se definen traducciones.
- Carpeta de pruebas del módulo (tests) o referencia a la carpeta global de tests.

Pautas:

- Mantener consistencia entre nombres de campos y estados definidos en [modulo-odoo.md](modulo-odoo.md) y su uso en vistas y filtros.
- Documentar, en comentarios y en este wiki, las transiciones de estado y criterios de validación clave.
- Evitar complejidad innecesaria; priorizar claridad y facilidad de demo.

Carpeta de IA: reglas o modelos y su documentación

Estructura conceptual sugerida:

- Subcarpeta de reglas: diccionarios de palabras clave para prioridad o asignación, con notas de mantenimiento.
- Subcarpeta de modelos (si aplica): recursos y descripciones de modelos preentrenados utilizados.
- Subcarpeta de explicabilidad: criterios para generar explicaciones breves y registrarlas.
- Documento de decisiones: criterios de diseño, umbrales y mapeos entre texto y resultados.
- Registro conceptual: lineamientos para anotar resultados relevantes (fecha, fuente de la decisión y explicación), alineado con [componente-ia.md](componente-ia.md).

Carpeta de pruebas (tests)

Contenido conceptual:

- Pruebas mínimas del módulo Odoo: creación de tickets, cambio de estado, aplicación de filtros.
- Pruebas de IA: verificación de salida frente a textos de ejemplo del dataset mínimo.
- Pruebas de integración conceptual con API (si corresponde) alineadas con [api.md](api.md).
- Documentación breve de cómo verificar manualmente cada caso crítico.

Carpeta de datos (dataset mínimo)

- Subcarpeta con ejemplos del dataset descrito en [dataset.md](dataset.md).
- Organización por casos: incidentes, solicitudes, ideas y consultas.
- Referencias a etiquetas y palabras clave que activan reglas de IA.
- Instrucciones de uso durante la demo, según [guia-demo.md](guia-demo.md).

Documentación y trazabilidad

- Este wiki centraliza la información de alto nivel: reto, requisitos, criterios, cronograma y guías.
- En el repositorio de código, incluir descripciones breves por carpeta y archivo (sin bloques de código).
- Mantener enlaces cruzados hacia páginas clave: [requisitos.md](requisitos.md), [modulo-odoo.md](modulo-odoo.md), [componente-ia.md](componente-ia.md) y [evaluacion.md](evaluacion.md).

Convenciones de nombres y versionado

- Nombres en minúsculas y con guiones bajos para identificadores conceptuales.
- Estados y prioridades coherentes entre documentación y vistas.
- Versionado simple:
  - Rama principal para la demo.
  - Rama de trabajo para ajustes previos al pitch.
  - Etiqueta (tag) conceptual para la versión presentada en el evento.
- Mensajes de cambios orientados a objetivo y alcance del commit, evitando tecnicismos innecesarios.

Flujo de trabajo recomendado

- Inicio: definir alcance según [reto.md](reto.md) y [requisitos.md](requisitos.md).
- Modelado y vistas: establecer modelo support.ticket y vistas básicas, ver [modulo-odoo.md](modulo-odoo.md).
- IA: implementar reglas o integrar modelo preentrenado conforme a [componente-ia.md](componente-ia.md).
- API (opcional): alinear contratos con [api.md](api.md) si se expone backend.
- Datos y pruebas: cargar ejemplos del [dataset.md](dataset.md) y validar flujos.
- Demo: preparar guion y recorrido con [guia-demo.md](guia-demo.md).
- Entrega: seguir lineamientos de [entrega.md](entrega.md).

Checklist de verificación de estructura

- [ ] La carpeta del módulo Odoo contiene modelos, vistas, seguridad y datos según lo descrito.
- [ ] Existen descripciones textuales de reglas y transiciones de estado.
- [ ] La carpeta de IA documenta reglas o modelos y su explicabilidad básica.
- [ ] La carpeta de tests cubre flujos críticos y referencia al dataset.
- [ ] La carpeta de datos incluye ejemplos claros y consistentes con la IA.
- [ ] Las páginas del wiki están enlazadas desde [Home.md](Home.md) y entre sí.
- [ ] La estructura permite localizar rápidamente cada pieza para la demo.

Navegación

- Inicio: [Home.md](Home.md)
- Reto: [reto.md](reto.md)
- Requisitos: [requisitos.md](requisitos.md)
- Módulo Odoo: [modulo-odoo.md](modulo-odoo.md)
- Componente IA: [componente-ia.md](componente-ia.md)
- API: [api.md](api.md)
- Cronograma: [cronograma.md](cronograma.md)
- Evaluación: [evaluacion.md](evaluacion.md)
- Criterios de evaluación: [criterios-evaluacion.md](criterios-evaluacion.md)
- Guía de demo: [guia-demo.md](guia-demo.md)
- Guía de instalación: [guia-instalacion.md](guia-instalacion.md)
- Dataset: [dataset.md](dataset.md)
- Estructura de repositorio: [estructura-repositorio.md](estructura-repositorio.md)
- Entrega: [entrega.md](entrega.md)
- Preguntas frecuentes: [faq.md](faq.md)
- Recursos: [recursos.md](recursos.md)