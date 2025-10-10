# Módulo Odoo — Especificación del modelo support.ticket

Resumen

Esta guía define el modelo support.ticket, sus estados operativos, vistas y acciones mínimas para cumplir el reto. Incluye buenas prácticas de estructura del módulo en Odoo, sin incluir código, y criterios de aceptación verificables.

Contenido

- Modelo support.ticket
- Estados y flujo de trabajo
- Vistas: lista y formulario
- Acción o botón de cambio de estado
- Filtros recomendados
- Buenas prácticas de estructura del módulo
- Validaciones y consideraciones de seguridad
- Pruebas mínimas
- Criterios de aceptación
- Navegación

Modelo support.ticket

Definición conceptual:

- Nombre del modelo: support.ticket.
- Propósito: registrar y gestionar solicitudes internas (tickets, ideas o tareas).
- Campos obligatorios:
  - título: texto corto, obligatorio.
  - descripción: texto largo, obligatorio.
  - estado: selección operativa, obligatorio.
  - prioridad: selección con valores alta, media, baja; obligatorio.
- Campos sugeridos (opcionales, no obligatorios para el mínimo):
  - asignatario: usuario responsable de atender el ticket.
  - fecha_creación: marca temporal de creación.
  - etiquetas: lista de palabras clave para filtrado.

Estados y flujo de trabajo

Estados mínimos recomendados:

- nuevo: ticket creado y pendiente de revisión.
- en_progreso: en tratamiento por el equipo.
- resuelto: completado y pendiente de cierre o verificación.
- cancelado: no proceder, duplicado o fuera de alcance.

Reglas de transición sugeridas:

- nuevo → en_progreso: al iniciar el tratamiento.
- en_progreso → resuelto: al completar la tarea.
- resuelto → cancelado: si se invalida o descarta.
- nuevo → cancelado: si se detecta duplicado o fuera de alcance.

Vistas: lista y formulario

Requisitos de la vista de lista:

- Mostrar columnas: título, prioridad, estado y, si existe, asignatario.
- Ordenación inicial sugerida: prioridad descendente y fecha de creación descendente.
- Acciones rápidas: acceso al formulario, cambio de estado mediante acción o botón.

Requisitos de la vista de formulario:

- Secciones claras para información principal (título y descripción) y metadatos (estado, prioridad, asignatario).
- Controles visibles para cambiar estado mediante acción o botón.
- Validaciones básicas: título y descripción no vacíos; prioridad y estado seleccionados.

Acción o botón de cambio de estado

- Debe existir al menos una acción automatizada o un botón que permita pasar de nuevo a en_progreso o de en_progreso a resuelto.
- La acción debe registrar el cambio de estado de forma consistente y reflejarlo en las vistas.
- En caso de usarse reglas, definir condiciones textuales para cuándo aplicar la acción (por ejemplo, al confirmar revisión).

Filtros recomendados

- Por estado: nuevo, en_progreso, resuelto, cancelado.
- Por prioridad: alta, media, baja.
- Por asignatario: tickets asignados al usuario actual u otro usuario.
- Búsqueda por texto en título y descripción.

Buenas prácticas de estructura del módulo

Descripción de carpetas y archivos típicos:

- manifest del módulo: metadatos y dependencias conceptuales.
- models: definición conceptual del modelo support.ticket.
- views: descripciones de vistas de lista y formulario.
- security: reglas de acceso y grupos descritos a nivel conceptual.
- data: datos de inicialización mínimos, si se requieren.
- static: recursos estáticos como descripciones o imágenes ilustrativas.
- tests: casos de prueba conceptuales para validar reglas y vistas.

Recomendaciones:

- Mantener nombres y etiquetas consistentes entre modelo, vistas y filtros.
- Documentar estados y transiciones en este wiki y en comentarios breves del módulo.
- Evitar lógica compleja en acciones; priorizar claridad y trazabilidad.

Validaciones y consideraciones de seguridad

- Validar que título, descripción, estado y prioridad sean coherentes y obligatorios.
- Definir, a nivel conceptual, permisos mínimos para lectura y escritura por rol.
- Manejar errores de validación con mensajes claros para el usuario.

Pruebas mínimas

- Creación de ticket con datos obligatorios y verificación en vistas.
- Cambio de estado mediante acción o botón y reflejo en lista/formulario.
- Aplicación de filtros por estado y prioridad.
- Si corresponde, prueba de asignación y ordenación.

Criterios de aceptación

- [ ] Modelo support.ticket con campos obligatorios visibles y operativos.
- [ ] Vistas de lista y formulario funcionales con filtros básicos.
- [ ] Acción o botón que cambie estados y registre el cambio.
- [ ] Documentación alineada con [requisitos.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/requisitos) y [evaluacion.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/evaluacion).
- [ ] Estructura del módulo descrita conforme a buenas prácticas.

Navegación

- Inicio: [Home.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/Home)
- Reto: [reto.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/reto)
- Requisitos: [requisitos.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/requisitos)
- Módulo Odoo: [modulo-odoo.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/modulo-odoo)
- Componente IA: [componente-ia.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/componente-ia)
- API: [api.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/api)
- Cronograma: [cronograma.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/cronograma)
- Evaluación: [evaluacion.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/evaluacion)
- Criterios de evaluación: [criterios-evaluacion.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/criterios-evaluacion)
- Guía de demo: [guia-demo.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/guia-demo)
- Guía de instalación: [guia-instalacion.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/guia-instalacion)
- Dataset: [dataset.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/dataset)
- Estructura de repositorio: [estructura-repositorio.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/estructura-repositorio)
- Entrega: [entrega.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/entrega)
- Preguntas frecuentes: [faq.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/faq)
- Recursos: [recursos.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/recursos)