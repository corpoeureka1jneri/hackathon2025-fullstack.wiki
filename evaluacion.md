# Evaluación — Rúbrica y objetivos por rubro (100 pts)

Resumen

Este documento define cómo se evaluarán las soluciones del hackathon Odoo + IA. La rúbrica pondera funcionalidad, integración de IA, calidad técnica, presentación y creatividad, con un total de 100 puntos. Describe objetivos por rubro y evidencias esperadas durante la demo.

Contenido

- Rúbrica general y ponderaciones
- Objetivos por rubro
- Evidencias esperadas en la demo
- Metodología de evaluación
- Reglas de desempate
- Navegación

Rúbrica general y ponderaciones

- Funcionalidad básica — 30 pts
  - Módulo instalable y operativo para registrar y listar tickets.
  - Vistas de lista y formulario con filtros funcionales.
- Integración IA — 20 pts
  - Algoritmo funcionando (clasificador de prioridad o recomendador) integrado al flujo.
  - Claridad de cuándo y cómo se aplica, y explicación breve del resultado.
- Calidad técnica — 20 pts
  - Estructura del módulo ordenada, legible y documentada de forma esencial.
  - Reglas y validaciones coherentes; presencia de pruebas mínimas.
- Presentación y demo — 20 pts
  - Historia clara de problema-solución, demo fluida y control del tiempo.
  - Capacidad para responder preguntas y mostrar decisiones de diseño.
- Creatividad extra — 10 pts
  - Mejoras de UX/UI, métricas, API opcional, u otras extensiones relevantes.

Objetivos por rubro

Funcionalidad básica (30 pts)

- Módulo Odoo instalable y sin errores.
- Modelo support.ticket con campos obligatorios (título, descripción, estado, prioridad).
- Vistas de lista y formulario que permitan operar con filtros por estado y prioridad.
- Acción o botón para cambio de estado en el flujo básico.

Integración IA (20 pts)

- Componente de IA implementado (clasificador de prioridad o recomendador de asignatario).
- Activación clara: al crear/editar ticket o mediante un control explícito.
- Persistencia del resultado en el ticket y visibilidad en las vistas.
- Explicación breve del resultado (por ejemplo, palabra clave o criterio utilizado).

Calidad técnica (20 pts)

- Estructura del módulo alineada con buenas prácticas descritas en [modulo-odoo.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/modulo-odoo).
- Código conceptual organizado y documentado a nivel esencial (comentarios y descripciones).
- Validaciones coherentes para campos obligatorios y transiciones de estado.
- Pruebas mínimas planificadas o ejecutadas para flujos críticos.

Presentación y demo (20 pts)

- Narrativa concisa: qué problema se abordó, cómo y por qué así.
- Recorrido de extremo a extremo sin interrupciones innecesarias.
- Manejo del tiempo (5 a 7 minutos) y soporte visual mínimo.
- Respuestas claras a preguntas del jurado.

Creatividad extra (10 pts)

- Mejoras de UX/UI que simplifiquen triage o edición rápida.
- Métricas o panel resumido de estado/prioridad.
- API opcional alineada con [api.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/api) y visible en la demo.
- Internacionalización básica o explicabilidad adicional de la IA.

Evidencias esperadas en la demo

- Creación de un ticket y visualización en la lista con filtros aplicados.
- Ejecución del componente de IA y muestra del resultado con explicación breve.
- Cambio de estado mediante acción o botón y reflejo en las vistas.
- Si aplica, presentación de API y respuesta conceptual alineada a contratos.
- Uso del dataset mínimo indicado en [dataset.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/dataset) para validar casos.

Metodología de evaluación

- Observación directa de la demo siguiendo los rubros y pesos definidos.
- Verificación contra el checklist de [requisitos.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/requisitos) y criterios de [criterios-evaluacion.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/criterios-evaluacion).
- Asignación de puntajes por rubro en base a objetivos cumplidos y calidad percibida.
- Se privilegia claridad, coherencia y funcionalidad demostrable sobre complejidad.

Reglas de desempate

- Prioridad al mayor puntaje en Funcionalidad básica y en Integración IA, en ese orden.
- Si persiste el empate, se considerará la calidad técnica y la solidez de la demo.
- En última instancia, el jurado podrá considerar creatividad y valor potencial.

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